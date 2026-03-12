# LowLevelMesh & LowLevelTexture Code Examples

## Table of Contents
1. [Custom Vertex Structure (Metal)](#1-custom-vertex-structure-metal)
2. [PlaneMesh Structure](#2-planemesh-structure)
3. [Creating a LowLevelMesh](#3-creating-a-lowlevelmesh)
4. [Initializing Vertex Data (CPU)](#4-initializing-vertex-data-cpu)
5. [Initializing Index Data (CPU)](#5-initializing-index-data-cpu)
6. [Initializing Mesh Parts](#6-initializing-mesh-parts)
7. [Creating an Entity with LowLevelMesh](#7-creating-an-entity-with-lowlevelmesh)
8. [Creating a LowLevelTexture Height Map](#8-creating-a-lowleveltexture-height-map)
9. [Height Map Compute Shader (Metal)](#9-height-map-compute-shader-metal)
10. [Dispatching Compute Shaders](#10-dispatching-compute-shaders)
11. [Deriving Normals from Height Map (Metal)](#11-deriving-normals-from-height-map-metal)
12. [Updating Vertex Data via Compute Shader (Metal)](#12-updating-vertex-data-via-compute-shader-metal)
13. [Updating Vertices from Swift](#13-updating-vertices-from-swift)
14. [HeightMapMesh Entity Setup](#14-heightmapmesh-entity-setup)
15. [Drag Gesture Interaction](#15-drag-gesture-interaction)
16. [Water Surface Simulation](#16-water-surface-simulation)
17. [Metal Helper Utilities](#17-metal-helper-utilities)

---

## 1. Custom Vertex Structure (Metal)

Define in a Metal Shading Language header file (`.h`), bridged to Swift:

```cpp
struct PlaneVertex {
    simd_float3 position;
    simd_float3 normal;
};
```

Mesh parameters struct for compute shaders:

```cpp
struct MeshParams {
    simd_uint2 dimensions;
    simd_float2 size;
    float maxVertexDepth;
};
```

Water simulation parameters:

```cpp
struct WaterParams {
    float deltaTime;
    float waterSpeed;
    simd_float2 disturbancePosition;
    float disturbanceRadius;
    float disturbanceAmount;
    simd_uint2 dimensions;
    simd_float2 size;
    simd_float2 cellSize;
};
```

---

## 2. PlaneMesh Structure

```swift
struct PlaneMesh {
    /// The plane low-level mesh.
    var mesh: LowLevelMesh!
    /// The size of the plane mesh.
    let size: SIMD2<Float>
    /// The number of vertices in each dimension of the plane mesh.
    let dimensions: SIMD2<UInt32>
    /// The maximum offset depth for the vertices of the plane mesh.
    ///
    /// Use this to ensure the bounds of the plane encompass its vertices, even if they are offset.
    let maxVertexDepth: Float

    /// Initializes the plane mesh by creating a low-level mesh and filling its vertex and index buffers
    /// to form a plane with given size and dimensions.
    init(size: SIMD2<Float>, dimensions: SIMD2<UInt32>, maxVertexDepth: Float = 1) throws {
        self.size = size
        self.dimensions = dimensions
        self.maxVertexDepth = maxVertexDepth

        // Create the low-level mesh.
        self.mesh = try createMesh()

        // Fill the mesh's vertex buffer with data.
        initializeVertexData()

        // Fill the mesh's index buffer with data.
        initializeIndexData()

        // Initialize the mesh parts.
        initializeMeshParts()
    }
}
```

---

## 3. Creating a LowLevelMesh

```swift
/// Creates a low-level mesh with `PlaneVertex` vertices.
private func createMesh() throws -> LowLevelMesh {
    // Define the vertex attributes of `PlaneVertex`.
    let positionAttributeOffset = MemoryLayout.offset(of: \PlaneVertex.position) ?? 0
    let normalAttributeOffset = MemoryLayout.offset(of: \PlaneVertex.normal) ?? 16

    let positionAttribute = LowLevelMesh.Attribute(semantic: .position, format: .float3, offset: positionAttributeOffset)
    let normalAttribute = LowLevelMesh.Attribute(semantic: .normal, format: .float3, offset: normalAttributeOffset)

    let vertexAttributes = [positionAttribute, normalAttribute]

    // Define the vertex layouts of `PlaneVertex`.
    let vertexLayouts = [LowLevelMesh.Layout(bufferIndex: 0, bufferStride: MemoryLayout<PlaneVertex>.stride)]

    // Derive the vertex and index count from the dimensions.
    let vertexCount = Int(dimensions.x * dimensions.y)
    let indicesPerTriangle = 3
    let trianglesPerCell = 2
    let cellCount = Int((dimensions.x - 1) * (dimensions.y - 1))
    let indexCount = indicesPerTriangle * trianglesPerCell * cellCount

    // Create a low-level mesh with the necessary `PlaneVertex` capacity.
    let meshDescriptor = LowLevelMesh.Descriptor(vertexCapacity: vertexCount,
                                                 vertexAttributes: vertexAttributes,
                                                 vertexLayouts: vertexLayouts,
                                                 indexCapacity: indexCount)
    return try LowLevelMesh(descriptor: meshDescriptor)
}
```

---

## 4. Initializing Vertex Data (CPU)

```swift
/// Converts a 2D vertex coordinate to a 1D vertex buffer index.
private func vertexIndex(_ xCoord: UInt32, _ yCoord: UInt32) -> UInt32 {
    xCoord + dimensions.x * yCoord
}

/// Initialize the vertices of the mesh, positioning them to form an xy-plane with the given size.
private func initializeVertexData() {
    // Initialize mesh vertex positions and normals.
    mesh.withUnsafeMutableBytes(bufferIndex: 0) { rawBytes in
        // Convert `rawBytes` into a `PlaneVertex` buffer pointer.
        let vertices = rawBytes.bindMemory(to: PlaneVertex.self)

        // Define the normal direction for the vertices.
        let normalDirection: SIMD3<Float> = [0, 0, 1]

        // Iterate through each vertex.
        for xCoord in 0..<dimensions.x {
            for yCoord in 0..<dimensions.y {
                // Remap the x and y vertex coordinates to the range [0, 1].
                let xCoord01 = Float(xCoord) / Float(dimensions.x - 1)
                let yCoord01 = Float(yCoord) / Float(dimensions.y - 1)

                // Derive the vertex position from the remapped vertex coordinates and the size.
                let xPosition = size.x * xCoord01 - size.x / 2
                let yPosition = size.y * yCoord01 - size.y / 2
                let zPosition = Float(0)

                // Get the current vertex from the vertex coordinates and set its position and normal.
                let vertexIndex = Int(vertexIndex(xCoord, yCoord))
                vertices[vertexIndex].position = [xPosition, yPosition, zPosition]
                vertices[vertexIndex].normal = normalDirection
            }
        }
    }
}
```

> **Important:** Loop over vertices WITHIN the `withUnsafeMutableBytes(bufferIndex:_:)` callback. Calling this method repeatedly is costly.

---

## 5. Initializing Index Data (CPU)

```swift
/// Initializes the indices of the mesh two triangles at a time for each cell in the mesh.
private func initializeIndexData() {
    mesh.withUnsafeMutableIndices { rawIndices in
        // Convert `rawIndices` into a UInt32 pointer.
        guard var indices = rawIndices.baseAddress?.assumingMemoryBound(to: UInt32.self) else { return }

        // Iterate through each cell.
        for xCoord in 0..<dimensions.x - 1 {
            for yCoord in 0..<dimensions.y - 1 {
                /*
                   Each cell in the plane mesh consists of two triangles:

                              topLeft     topRight
                                     |\ --|
                     1st Triangle--> | \ | <-- 2nd Triangle
                                     |__\|
                  +y       bottomLeft     bottomRight
                   ^
                   |
                   *---> +x
                 */
                let bottomLeft = vertexIndex(xCoord, yCoord)
                let bottomRight = vertexIndex(xCoord + 1, yCoord)
                let topLeft = vertexIndex(xCoord, yCoord + 1)
                let topRight = vertexIndex(xCoord + 1, yCoord + 1)

                // Create the 1st triangle with a counterclockwise winding order.
                indices[0] = bottomLeft
                indices[1] = bottomRight
                indices[2] = topLeft

                // Create the 2nd triangle with a counterclockwise winding order.
                indices[3] = topLeft
                indices[4] = bottomRight
                indices[5] = topRight

                indices += 6
            }
        }
    }
}
```

> **Important:** RealityKit considers counterclockwise winding order to be front-facing.

---

## 6. Initializing Mesh Parts

```swift
/// Initializes mesh parts, indicating topology and bounds.
func initializeMeshParts() {
    // Create a bounding box that encompasses the plane's size and max vertex depth.
    let bounds = BoundingBox(min: [-size.x / 2, -size.y / 2, 0],
                             max: [size.x / 2, size.y / 2, maxVertexDepth])

    mesh.parts.replaceAll([LowLevelMesh.Part(indexCount: mesh.descriptor.indexCapacity,
                                             topology: .triangle,
                                             bounds: bounds)])
}
```

> **Critical:** RealityKit uses `bounds` to determine whether to cull an object during rendering. The bounds MUST be large enough to contain all vertices or the mesh may not render correctly.

---

## 7. Creating an Entity with LowLevelMesh

```swift
RealityView { content in
    // Create a plane mesh.
    if let planeMesh = try? PlaneMesh(size: [1, 1], dimensions: [16, 16]),
       let mesh = try? MeshResource(from: planeMesh.mesh) {
        // Create an entity with the plane mesh.
        let planeEntity = Entity()
        let planeModel = ModelComponent(mesh: mesh, materials: [SimpleMaterial()])
        planeEntity.components.set(planeModel)

        // Add the plane entity to the scene.
        content.add(planeEntity)
    }
}
```

---

## 8. Creating a LowLevelTexture Height Map

```swift
struct HeightMap {
    /// The generator that generates the height values of the height map.
    var heightMapGenerator: HeightMapGenerator = SineWaveHeightMapGenerator()

    /// The low-level texture that stores the height and normal information of the height map.
    var heightMapTexture: LowLevelTexture

    init(dimensions: SIMD2<UInt32>) throws {
        // Initialize the texture with an RGBA pixel format where the alpha channel stores height,
        // while the red, green, and blue channels store the surface normal direction.
        let textureDescriptor = LowLevelTexture.Descriptor(pixelFormat: .rgba32Float,
                                                           width: Int(dimensions.x),
                                                           height: Int(dimensions.y),
                                                           textureUsage: [.shaderRead, .shaderWrite])
        self.heightMapTexture = try LowLevelTexture(descriptor: textureDescriptor)
    }

    /// Generates the height values in the alpha channel of the height map using the current `heightMapGenerator`.
    func generateHeight(computeContext: ComputeUpdateContext, heightMapComputeParams: HeightMapComputeParams) {
        heightMapGenerator.generateHeightMap(computeContext: computeContext,
                                             heightMapTexture: heightMapTexture,
                                             heightMapComputeParams: heightMapComputeParams)
    }
}
```

HeightMapGenerator protocol:

```swift
protocol HeightMapGenerator {
    /// Resets the height map.
    func reset()

    /// Generates the height map.
    func generateHeightMap(computeContext: ComputeUpdateContext,
                           heightMapTexture: LowLevelTexture,
                           heightMapComputeParams: HeightMapComputeParams)
}
```

ComputeUpdateContext:

```swift
struct ComputeUpdateContext {
    /// The number of seconds elapsed since the last frame.
    let deltaTime: TimeInterval
    /// The command buffer for the current frame.
    let commandBuffer: MTLCommandBuffer
    /// The compute command encoder for the current frame.
    let computeEncoder: MTLComputeCommandEncoder
}
```

---

## 9. Height Map Compute Shader (Metal)

```cpp
/// Generates a height map in the shape of a sine wave moving outward from the center of the texture.
[[kernel]]
void generateSineWaveHeightMap(texture2d<float, access::read> heightMapIn [[texture(0)]],
                               texture2d<float, access::write> heightMapOut [[texture(1)]],
                               constant float &time [[buffer(2)]],
                               constant float &amplitude [[buffer(3)]],
                               uint2 pixelCoords [[thread_position_in_grid]]) {
    // Skip out-of-bounds threads.
    if (pixelCoords.x >= heightMapIn.get_width() || pixelCoords.y >= heightMapIn.get_height()) { return; }

    // Compute texture coordinates ranging from 0 to 1 along each axis.
    float2 uv = float2(pixelCoords.x / (heightMapIn.get_width() - 1.0),
                       pixelCoords.y / (heightMapIn.get_height() - 1.0));

    // Get the distance to the center of the texture in texture coordinate space.
    float distanceToCenter = length(uv - 0.5);
    // Normalize the distance to a range from 0 to 2pi along the horizontal and vertical axes.
    float normalizedDistanceToCenter = (distanceToCenter / 0.5) * (2 * M_PI_F);

    // Get sine as a function of the normalized distance to the center of the texture times the wave count,
    // subtracting time to animate it outward over time.
    float waveCount = 3;
    float sine = sin(normalizedDistanceToCenter * waveCount - time);
    // Convert sine to the range 0 to 1.
    float sine01 = (sine + 1) / 2;

    // Generate height from the sine function.
    float height = amplitude * sine01;

    // Read the current height map data.
    float4 heightMapData = heightMapIn.read(pixelCoords);
    // Update the alpha channel with the new height.
    heightMapData.a = height;
    // Write the updated height data to height map.
    heightMapOut.write(heightMapData, pixelCoords);
}
```

---

## 10. Dispatching Compute Shaders

```swift
class SineWaveHeightMapGenerator: HeightMapGenerator {
    /// Compute pipeline corresponding to the Metal compute shader function `generateSineWaveHeightMap`.
    private let sineWaveHeightPipeline: MTLComputePipelineState = makeComputePipeline(named: "generateSineWaveHeightMap")!

    /// The number of seconds elapsed since the person reset this generator.
    private var time: Float = 0

    /// The amplitude of the sine wave this generator generates.
    private var amplitude: Float = 0.05

    /// Dispatches a Metal compute shader to generate a height map in the shape of a sine wave.
    func generateHeightMap(computeContext: ComputeUpdateContext,
                           heightMapTexture: LowLevelTexture,
                           heightMapComputeParams: HeightMapComputeParams) {
        // Get deltaTime.
        let deltaTime = Float(computeContext.deltaTime)
        // Get the command buffer and compute encoder.
        let commandBuffer = computeContext.commandBuffer
        let computeEncoder = computeContext.computeEncoder
        // Get the threadgroups.
        let threadgroups = heightMapComputeParams.threadgroups
        let threadsPerThreadgroup = heightMapComputeParams.threadsPerThreadgroup

        // Increment time.
        time += deltaTime

        // Set the compute shader pipeline to `generateSineWaveHeightMap`.
        computeEncoder.setComputePipelineState(sineWaveHeightPipeline)

        // Pass a readable version of the height map texture to the compute shader.
        computeEncoder.setTexture(heightMapTexture.read(), index: 0)
        // Pass a writable version of the height map texture to the compute shader.
        computeEncoder.setTexture(heightMapTexture.replace(using: commandBuffer), index: 1)

        // Pass the time to the compute shader.
        computeEncoder.setBytes(&time, length: MemoryLayout<Float>.size, index: 2)
        // Pass the amplitude to the compute shader.
        computeEncoder.setBytes(&amplitude, length: MemoryLayout<Float>.size, index: 3)

        // Dispatch the compute shader.
        computeEncoder.dispatchThreadgroups(threadgroups, threadsPerThreadgroup: threadsPerThreadgroup)
    }
}
```

Calculating threadgroups:

```swift
let threadWidth = pipeline.threadExecutionWidth
let threadHeight = pipeline.maxTotalThreadsPerThreadgroup / threadWidth
let threadsPerThreadgroup = MTLSize(width: threadWidth, height: threadHeight, depth: 1)
let threadgroups = MTLSize(width: (Int(dimensions.x) + threadWidth - 1) / threadWidth,
                           height: (Int(dimensions.y) + threadHeight - 1) / threadHeight,
                           depth: 1)
```

---

## 11. Deriving Normals from Height Map (Metal)

```cpp
/// Derives normal directions from a height map, storing them in the texture's rgb channels.
[[kernel]]
void deriveNormalsFromHeightMap(texture2d<float, access::read> heightMapIn [[texture(0)]],
                                texture2d<float, access::write> heightMapOut [[texture(1)]],
                                constant float2 &cellSize [[buffer(2)]],
                                uint2 pixelCoords [[thread_position_in_grid]]) {
    // Get the dimensions of the height map.
    uint2 dimensions = uint2(heightMapIn.get_width(), heightMapIn.get_height());

    // Skip out-of-bounds threads.
    if (any(pixelCoords >= dimensions)) { return; }

    // The current pixel coordinate minus one in both dimensions, guaranteed to be in bounds.
    uint2 pixelCoordsMinusOne = max(pixelCoords, 1) - 1;
    // The current pixel coordinate plus one in both dimensions, guaranteed to be in bounds.
    uint2 pixelCoordsPlusOne = min(pixelCoords + 1, dimensions - 1);

    // Sample the current pixel along with its four neighbors.
    float height = heightMapIn.read(pixelCoords).a;
    float leftHeight = heightMapIn.read(uint2(pixelCoordsMinusOne.x, pixelCoords.y)).a;
    float rightHeight = heightMapIn.read(uint2(pixelCoordsPlusOne.x, pixelCoords.y)).a;
    float bottomHeight = heightMapIn.read(uint2(pixelCoords.x, pixelCoordsMinusOne.y)).a;
    float topHeight = heightMapIn.read(uint2(pixelCoords.x, pixelCoordsPlusOne.y)).a;

    // Compute the normal direction using central differences.
    float3 normal = normalize(float3((leftHeight - rightHeight) / (cellSize.x * 2),
                                     (bottomHeight - topHeight) / (cellSize.y * 2),
                                     1));

    // Write the normal direction to the height map.
    heightMapOut.write(float4(normal, height), pixelCoords);
}
```

Dispatching from Swift:

```swift
// Set the compute shader pipeline to `deriveNormalsFromHeightMap`.
computeEncoder.setComputePipelineState(deriveNormalsPipeline)

// Pass a readable version of the height map texture to the compute shader.
computeEncoder.setTexture(heightMapTexture.read(), index: 0)
// Pass a writable version of the height map texture to the compute shader.
computeEncoder.setTexture(heightMapTexture.replace(using: commandBuffer), index: 1)

// Pass the cell size to the compute shader.
computeEncoder.setBytes(&cellSize, length: MemoryLayout<SIMD2<Float>>.size, index: 2)

// Dispatch the compute shader.
computeEncoder.dispatchThreadgroups(threadgroups, threadsPerThreadgroup: threadsPerThreadgroup)
```

---

## 12. Updating Vertex Data via Compute Shader (Metal)

```cpp
[[kernel]]
void setVertexData(constant MeshParams &params [[buffer(0)]],
                   device PlaneVertex *vertices [[buffer(1)]],
                   texture2d<float, access::read> heightMap [[texture(2)]],
                   uint2 vertexCoords [[thread_position_in_grid]]) {
    // Skip out-of-bounds threads.
    if (any(vertexCoords >= params.dimensions)) { return; }

    // Calculate the 1D vertex buffer index given its 2D x, y coordinates.
    uint vertexIndex = vertexCoords.x + params.dimensions.x * vertexCoords.y;
    // Get the current vertex.
    device PlaneVertex &vert = vertices[vertexIndex];

    // Sample the height map pixel corresponding to this vertex.
    float4 heightMapData = heightMap.read(vertexCoords);
    // Extract the normal direction and the height.
    float3 normal = heightMapData.rgb;
    float height = heightMapData.a;

    // Convert the x and y vertex coordinates to the range [0, 1].
    float2 vertexCoords01 = float2(vertexCoords) / float2(params.dimensions - 1);

    // Get the x and y position from the size.
    float2 xyPosition = params.size * vertexCoords01 - params.size / 2;
    // Get the z position from the height, clamping it within
    // the bounds of the mesh that `maxVertexDepth` defines.
    float zPosition = clamp(height, 0., params.maxVertexDepth);

    // Update the vertex position and normal.
    vert.position = float3(xyPosition, zPosition);
    vert.normal = normal;
}
```

---

## 13. Updating Vertices from Swift

```swift
private func updateVertices(computeContext: ComputeUpdateContext) {
    // Set the compute shader pipeline to `setVertexData`.
    computeContext.computeEncoder.setComputePipelineState(setVerticesPipeline)

    // Pass the mesh parameters to the compute shader.
    computeContext.computeEncoder.setBytes(&meshParams, length: MemoryLayout<MeshParams>.size, index: 0)
    // Pass the vertex buffer to the compute shader.
    let vertexBuffer = planeMesh.mesh.replace(bufferIndex: 0, using: computeContext.commandBuffer)
    computeContext.computeEncoder.setBuffer(vertexBuffer, offset: 0, index: 1)
    // Pass the height map to the compute shader.
    computeContext.computeEncoder.setTexture(heightMap.heightMapTexture.read(), index: 2)

    // Dispatch the compute shader.
    computeContext.computeEncoder.dispatchThreadgroups(threadgroups, threadsPerThreadgroup: threadsPerThreadgroup)
}
```

---

## 14. HeightMapMesh Entity Setup

```swift
class HeightMapMeshEntity: Entity, HasModel {
    /// The height map mesh this entity renders.
    var heightMapMesh: HeightMapMesh?

    /// Sets up the entity by creating a `HeightMapMesh` and adding the necessary components.
    private func setup(size: SIMD2<Float>, dimensions: SIMD2<UInt32>, maxVertexDepth: Float) {
        // Try to create a `HeightMapMesh` and get its low-level mesh.
        guard let heightMapMesh = try? HeightMapMesh(size: size, dimensions: dimensions, maxVertexDepth: maxVertexDepth),
              let planeMesh = try? MeshResource(from: heightMapMesh.planeMesh.mesh) else {
            assertionFailure("Failed to create height map mesh and get its low-level mesh.")
            return
        }
        self.heightMapMesh = heightMapMesh

        // Add a compute system component with the height map mesh as its compute system.
        self.components.set(ComputeSystemComponent(computeSystem: heightMapMesh))

        // Add a model component with the plane mesh.
        self.components.set(ModelComponent(mesh: planeMesh, materials: [SimpleMaterial()]))

        // Make this entity capable of receiving gestures by giving it an input target component and a collider.
        self.components.set(InputTargetComponent())
        let collisionBoxDepth: Float = 0.025
        let collisionBox = ShapeResource.generateBox(width: size.x, height: size.y, depth: collisionBoxDepth)
            .offsetBy(translation: [0, 0, -collisionBoxDepth / 2])
        self.components.set(CollisionComponent(shapes: [collisionBox]))
    }

    /// The custom initializer.
    init(size: SIMD2<Float>, dimensions: SIMD2<UInt32>, maxVertexDepth: Float) {
        super.init()
        setup(size: size, dimensions: dimensions, maxVertexDepth: maxVertexDepth)
    }

    /// The default initializer.
    required init() {
        super.init()
        setup(size: [1, 1], dimensions: [512, 512], maxVertexDepth: 1)
    }
}
```

HeightMapMesh compute system update:

```swift
class HeightMapMesh: ComputeSystem {
    /// Updates the height map mesh by generating a height map, deriving normals from it,
    /// and then setting the vertex positions and normals.
    func update(computeContext: ComputeUpdateContext) {
        // Generate the height map height values.
        heightMap.generateHeight(computeContext: computeContext, heightMapComputeParams: heightMapComputeParams)
        // Update the height map normal directions.
        heightMap.updateNormals(computeContext: computeContext, heightMapComputeParams: heightMapComputeParams)

        // Update the vertex positions and normals.
        updateVertices(computeContext: computeContext)
    }
}
```

---

## 15. Drag Gesture Interaction

```swift
.gesture(
    DragGesture()
        .targetedToEntity(heightMapMeshEntity)
        .onChanged({ value in
            let interactionPosition = value.convert(value.location3D,
                                                    from: .local,
                                                    to: heightMapMeshEntity)
            heightMapMeshEntity.heightMapMesh?.interactionPosition = interactionPosition
            heightMapMeshEntity.heightMapMesh?.isInteractionHappening = true
        })
        .onEnded({ value in
            heightMapMeshEntity.heightMapMesh?.isInteractionHappening = false
        })
)
```

---

## 16. Water Surface Simulation

Water surface disturbance compute shader (Metal):

```cpp
[[kernel]]
void disturbWaterSurface(constant WaterParams &params [[buffer(0)]],
                         texture2d<float, access::read> heightMapIn [[texture(1)]],
                         texture2d<float, access::write> heightMapOut [[texture(2)]],
                         uint2 pixelCoords [[thread_position_in_grid]]) {
    // Skip out-of-bounds threads.
    if (any(pixelCoords >= params.dimensions)) { return; }

    // Get the current state of the height map.
    float4 heightMapData = heightMapIn.read(pixelCoords);

    // Convert the position of the current pixel to the same coordinate space as the disturbance position.
    float2 currentPosition = float2(remap(pixelCoords.x, float2(0, params.dimensions.x - 1), float2(-params.size.x / 2, params.size.x / 2)),
                                    remap(pixelCoords.y, float2(0, params.dimensions.y - 1), float2(-params.size.y / 2, params.size.y / 2)));
    // Disturb the height of the water closer to the disturbance position.
    float distance = length(currentPosition - params.disturbancePosition);
    if (distance <= params.disturbanceRadius) {
        heightMapData.a -= params.disturbanceAmount * pow((params.disturbanceRadius - distance) / (params.disturbanceRadius), 2);
    }

    // Write modified height map data back to the height map.
    heightMapOut.write(heightMapData, pixelCoords);
}
```

Water surface generator (Swift):

```swift
class WaterSurfaceHeightMapGenerator: HeightMapGenerator {
    // Disturbs the water surface by dispatching a compute shader that increases/decreases the height
    // of the water around the disturbance position.
    func disturbWaterSurface(computeContext: ComputeUpdateContext,
                             heightMapTexture: LowLevelTexture,
                             heightMapComputeParams: HeightMapComputeParams,
                             waterParams: inout WaterParams) {
        // Dispatch the disturbance compute function.
        computeContext.computeEncoder.setComputePipelineState(disturbWaterSurfacePipeline)
        computeContext.computeEncoder.setBytes(&waterParams, length: MemoryLayout<WaterParams>.size, index: 0)
        computeContext.computeEncoder.setTexture(heightMapTexture.read(), index: 1)
        computeContext.computeEncoder.setTexture(heightMapTexture.replace(using: computeContext.commandBuffer), index: 2)
        computeContext.computeEncoder.dispatchThreadgroups(heightMapComputeParams.threadgroups,
                                                           threadsPerThreadgroup: heightMapComputeParams.threadsPerThreadgroup)
    }

    func generateHeightMap(computeContext: ComputeUpdateContext,
                           heightMapTexture: LowLevelTexture,
                           heightMapComputeParams: HeightMapComputeParams) {
        // Disturb the water surface downward at the position the person is interacting with it,
        // if an interaction is happening.
        if heightMapComputeParams.isInteractionHappening {
            waterParams.disturbancePosition = simd_make_float2(heightMapComputeParams.interactionPosition)
            waterParams.disturbanceRadius = 7 * waterParams.cellSize.x
            waterParams.disturbanceAmount = 250 * waterParams.cellSize.x * waterParams.deltaTime
            disturbWaterSurface(computeContext: computeContext,
                                heightMapTexture: heightMapTexture,
                                heightMapComputeParams: heightMapComputeParams,
                                waterParams: &waterParams)
        }
    }
}
```

---

## 17. Metal Helper Utilities

```swift
/// The device Metal selects as the default.
let metalDevice: MTLDevice? = MTLCreateSystemDefaultDevice()

/// Makes a compute pipeline for the compute function with the given name.
func makeComputePipeline(named name: String) -> MTLComputePipelineState? {
    guard let function = metalDevice?.makeDefaultLibrary()?.makeFunction(name: name) else {
        return nil
    }
    return try? metalDevice?.makeComputePipelineState(function: function)
}
```

---

## Source Documentation

- [Creating a plane with low-level mesh](https://developer.apple.com/documentation/realitykit/creating-a-plane-with-low-level-mesh)
- [Generating interactive geometry with RealityKit](https://developer.apple.com/documentation/realitykit/generating-interactive-geometry-with-realitykit)
- [Creating a dynamic height map with low-level texture](https://developer.apple.com/documentation/realitykit/creating-a-dynamic-height-map-with-low-level-texture)
