# API Reference: LowLevelMesh, LowLevelTexture & Related Types

**Platform:** iOS 18.0+ | macOS 15.0+ | visionOS 2.0+
**Framework:** RealityKit

---

## Table of Contents

1. [LowLevelMesh](#1-lowlevelmesh)
2. [LowLevelMesh.Descriptor](#2-lowlevelmeshdescriptor)
3. [LowLevelMesh.Part](#3-lowlevelmeshpart)
4. [LowLevelMesh.Layout](#4-lowlevelmeshlayout)
5. [LowLevelMesh.Attribute](#5-lowlevelmeshattribute)
6. [LowLevelMesh.VertexSemantic](#6-lowlevelmeshvertexsemantic)
7. [LowLevelBuffer](#7-lowlevelbuffer)
8. [LowLevelInstanceData](#8-lowlevelinstancedata)
9. [MeshInstancesComponent](#9-meshinstancescomponent)
10. [LowLevelTexture](#10-lowleveltexture)
11. [LowLevelTexture.Descriptor](#11-lowleveltexturedescriptor)
12. [TextureResource](#12-textureresource)
13. [TextureResource.DrawableQueue](#13-textureresourcedrawablequeue)
14. [TextureResource.Drawable](#14-textureresourcedrawable)
15. [ShapeExtrusionOptions](#15-shapeextrusionoptions)
16. [GenerateTextOptions](#16-generatetextoptions)
17. [MeshDescriptor](#17-meshdescriptor)
18. [MeshBuffer](#18-meshbuffer)
19. [MeshResource](#19-meshresource)
20. [MeshResource.Contents](#20-meshresourcecontents)
21. [MeshResource.Part](#21-meshresourcepart)
22. [MeshResource.Model](#22-meshresourcemodel)
23. [MeshResource.Instance](#23-meshresourceinstance)

---

## 1. LowLevelMesh

A container for vertex data that provides direct GPU buffer access for custom vertex formats.

```swift
@MainActor
class LowLevelMesh : @unchecked Sendable
```

### Initializers

| Signature | Description |
|-----------|-------------|
| `init(descriptor: LowLevelMesh.Descriptor) throws` | Creates a mesh from a descriptor specifying capacity, attributes, and layouts. |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `descriptor` | `LowLevelMesh.Descriptor` | The descriptor used to create this mesh (read-only). |
| `parts` | `LowLevelMesh.PartCollection` | The collection of mesh parts. Use `replaceAll(_:)` to set. |

### Methods -- CPU Access

| Method | Description |
|--------|-------------|
| `withUnsafeMutableBytes(bufferIndex: Int, _ body: (UnsafeMutableRawBufferPointer) -> Void)` | Provides mutable access to the raw vertex buffer at the given index. Loop over vertices WITHIN this closure. |
| `withUnsafeMutableIndices(_ body: (UnsafeMutableRawBufferPointer) -> Void)` | Provides mutable access to the raw index buffer. Loop over indices WITHIN this closure. |

### Methods -- GPU Access

| Method | Returns | Description |
|--------|---------|-------------|
| `replace(bufferIndex: Int, using commandBuffer: MTLCommandBuffer) -> MTLBuffer` | `MTLBuffer` | Returns a GPU-writable Metal buffer for the given vertex buffer index. Use for compute shader writes. |
| `read(bufferIndex: Int) -> MTLBuffer` | `MTLBuffer` | Returns a GPU-readable Metal buffer for the given vertex buffer index. |
| `replaceIndices(using commandBuffer: MTLCommandBuffer) -> MTLBuffer` | `MTLBuffer` | Returns a GPU-writable Metal buffer for the index buffer. |
| `readIndices() -> MTLBuffer` | `MTLBuffer` | Returns a GPU-readable Metal buffer for the index buffer. |

### PartCollection

| Method | Description |
|--------|-------------|
| `parts.replaceAll(_ newParts: [LowLevelMesh.Part])` | Replaces all mesh parts. |

---

## 2. LowLevelMesh.Descriptor

Describes the structure and capacity of a `LowLevelMesh`.

```swift
struct LowLevelMesh.Descriptor
```

### Initializer

```swift
init(vertexCapacity: Int,
     vertexAttributes: [LowLevelMesh.Attribute],
     vertexLayouts: [LowLevelMesh.Layout],
     indexCapacity: Int,
     indexType: LowLevelMesh.IndexType = .uint32)
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `vertexCapacity` | `Int` | Maximum number of vertices. |
| `vertexAttributes` | `[LowLevelMesh.Attribute]` | Array of vertex attributes (position, normal, UV, etc.). |
| `vertexLayouts` | `[LowLevelMesh.Layout]` | Array of vertex buffer layouts. |
| `indexCapacity` | `Int` | Maximum number of indices. |
| `indexType` | `LowLevelMesh.IndexType` | Index element type (`.uint16` or `.uint32`, default `.uint32`). |

---

## 3. LowLevelMesh.Part

Defines a submesh with topology, index range, and bounding box.

```swift
struct LowLevelMesh.Part
```

### Initializer

```swift
init(indexCount: Int,
     topology: LowLevelMesh.Topology,
     bounds: BoundingBox,
     materialIndex: Int = 0,
     indexOffset: Int = 0)
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `indexCount` | `Int` | Number of indices in this part. |
| `topology` | `LowLevelMesh.Topology` | Primitive topology (`.triangle`, `.triangleStrip`, `.line`, `.lineStrip`, `.point`). |
| `bounds` | `BoundingBox` | Axis-aligned bounding box. **Must encompass all vertices** or RealityKit may incorrectly cull the mesh. |
| `materialIndex` | `Int` | Index into the entity's material array. Default `0`. |
| `indexOffset` | `Int` | Starting offset in the index buffer. Default `0`. |

### Topology Enum

| Case | Description |
|------|-------------|
| `.triangle` | Every 3 indices form a triangle. |
| `.triangleStrip` | Connected strip of triangles. |
| `.line` | Every 2 indices form a line segment. |
| `.lineStrip` | Connected strip of line segments. |
| `.point` | Each index is a point. |

---

## 4. LowLevelMesh.Layout

Describes how vertex data is laid out in a buffer.

```swift
struct LowLevelMesh.Layout
```

### Initializer

```swift
init(bufferIndex: Int, bufferStride: Int)
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `bufferIndex` | `Int` | Which vertex buffer this layout refers to. |
| `bufferStride` | `Int` | Stride in bytes between consecutive vertices. Use `MemoryLayout<YourVertex>.stride`. |

---

## 5. LowLevelMesh.Attribute

Describes a single vertex attribute within a vertex buffer.

```swift
struct LowLevelMesh.Attribute
```

### Initializer

```swift
init(semantic: LowLevelMesh.VertexSemantic,
     format: LowLevelMesh.AttributeFormat,
     offset: Int,
     layoutIndex: Int = 0)
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `semantic` | `LowLevelMesh.VertexSemantic` | What this attribute represents (position, normal, etc.). |
| `format` | `LowLevelMesh.AttributeFormat` | Data format of the attribute. |
| `offset` | `Int` | Byte offset within the vertex structure. Use `MemoryLayout.offset(of:)`. |
| `layoutIndex` | `Int` | Index into the `vertexLayouts` array. Default `0`. |

### AttributeFormat (common values)

| Case | Description |
|------|-------------|
| `.float2` | 2-component float (e.g., UV coordinates). |
| `.float3` | 3-component float (e.g., position, normal). |
| `.float4` | 4-component float (e.g., tangent, color). |
| `.half2` | 2-component half-precision float. |
| `.half4` | 4-component half-precision float. |
| `.uchar4Normalized` | 4-component unsigned byte, normalized to [0, 1]. |
| `.short2Normalized` | 2-component signed short, normalized to [-1, 1]. |

---

## 6. LowLevelMesh.VertexSemantic

Indicates the intended use of a vertex attribute.

```swift
struct LowLevelMesh.VertexSemantic
```

| Static Property | Description |
|-----------------|-------------|
| `.position` | Vertex position in model space. |
| `.normal` | Surface normal vector. |
| `.tangent` | Surface tangent vector. |
| `.bitangent` | Surface bitangent vector. |
| `.color` | Vertex color. |
| `.uv0` | Primary texture coordinate. |
| `.uv1` | Secondary texture coordinate. |
| `.uv2` / `.uv3` / `.uv4` / `.uv5` / `.uv6` / `.uv7` | Additional texture coordinate channels. |
| `.jointIndices` | Skeleton joint indices for skinning. |
| `.jointWeights` | Skeleton joint weights for skinning. |

---

## 7. LowLevelBuffer

A GPU-accessible buffer for arbitrary per-instance or custom data, usable with Metal compute shaders.

```swift
@MainActor
class LowLevelBuffer : @unchecked Sendable
```

### Initializers

| Signature | Description |
|-----------|-------------|
| `init(capacity: Int) throws` | Creates a buffer with the given byte capacity. |

### Methods -- CPU Access

| Method | Description |
|--------|-------------|
| `withUnsafeMutableBytes(_ body: (UnsafeMutableRawBufferPointer) -> Void)` | Provides mutable access to buffer contents from CPU. |

### Methods -- GPU Access

| Method | Returns | Description |
|--------|---------|-------------|
| `replace(using commandBuffer: MTLCommandBuffer) -> MTLBuffer` | `MTLBuffer` | Returns a GPU-writable Metal buffer. |
| `read() -> MTLBuffer` | `MTLBuffer` | Returns a GPU-readable Metal buffer. |

---

## 8. LowLevelInstanceData

Pairs a `LowLevelBuffer` with layout information for use in instanced rendering.

```swift
struct LowLevelInstanceData
```

### Initializer

```swift
init(buffer: LowLevelBuffer, layout: [LowLevelMesh.Attribute])
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `buffer` | `LowLevelBuffer` | The underlying GPU buffer containing per-instance data. |
| `layout` | `[LowLevelMesh.Attribute]` | Attribute layout describing the instance data format. |

---

## 9. MeshInstancesComponent

An ECS component that provides GPU-instanced rendering using instance transforms and optional custom per-instance data.

```swift
struct MeshInstancesComponent : Component
```

### Initializers

| Signature | Description |
|-----------|-------------|
| `init(instances: [MeshInstancesComponent.Instance])` | Creates the component with an array of instance transforms. |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `instances` | `[MeshInstancesComponent.Instance]` | Array of per-instance transforms. |
| `instanceData` | `LowLevelInstanceData?` | Optional custom per-instance data for use in custom materials. |

### MeshInstancesComponent.Instance

| Property | Type | Description |
|----------|------|-------------|
| `transform` | `float4x4` | The model transform for this instance. |

---

## 10. LowLevelTexture

A texture with direct GPU access for real-time updates via Metal compute shaders.

```swift
@MainActor
class LowLevelTexture : @unchecked Sendable
```

### Initializers

| Signature | Description |
|-----------|-------------|
| `init(descriptor: LowLevelTexture.Descriptor) throws` | Creates a texture from a descriptor. |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `descriptor` | `LowLevelTexture.Descriptor` | The descriptor used to create this texture (read-only). |

### Methods -- GPU Access

| Method | Returns | Description |
|--------|---------|-------------|
| `read() -> MTLTexture` | `MTLTexture` | Returns a GPU-readable Metal texture. Pass to compute shaders for reading. |
| `replace(using commandBuffer: MTLCommandBuffer) -> MTLTexture` | `MTLTexture` | Returns a GPU-writable Metal texture. Pass to compute shaders for writing. |

### Methods -- Integration

| Method | Returns | Description |
|--------|---------|-------------|
| `textureResource() -> TextureResource` | `TextureResource` | Creates a `TextureResource` backed by this low-level texture, for use in materials. |

### Usage Pattern

```swift
// Reading (bind as input to compute shader):
computeEncoder.setTexture(lowLevelTexture.read(), index: 0)

// Writing (bind as output to compute shader):
computeEncoder.setTexture(lowLevelTexture.replace(using: commandBuffer), index: 1)
```

---

## 11. LowLevelTexture.Descriptor

Describes the format and dimensions of a `LowLevelTexture`.

```swift
struct LowLevelTexture.Descriptor
```

### Initializer

```swift
init(pixelFormat: MTLPixelFormat,
     width: Int,
     height: Int,
     depth: Int = 1,
     mipmapLevelCount: Int = 1,
     textureUsage: MTLTextureUsage = [.shaderRead, .shaderWrite])
```

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `pixelFormat` | `MTLPixelFormat` | -- | Pixel format (e.g., `.rgba32Float`, `.rgba16Float`, `.rgba8Unorm`). |
| `width` | `Int` | -- | Texture width in pixels. |
| `height` | `Int` | -- | Texture height in pixels. |
| `depth` | `Int` | `1` | Texture depth (for 3D textures). |
| `mipmapLevelCount` | `Int` | `1` | Number of mipmap levels. |
| `textureUsage` | `MTLTextureUsage` | `[.shaderRead, .shaderWrite]` | How the texture will be used by the GPU. |

### Common Pixel Formats

| Format | Description |
|--------|-------------|
| `.rgba32Float` | 128-bit RGBA float. Good for height maps (RGB = normals, A = height). |
| `.rgba16Float` | 64-bit RGBA half-float. Balance of precision and memory. |
| `.rgba8Unorm` | 32-bit RGBA normalized unsigned byte. Standard color textures. |
| `.r32Float` | 32-bit single-channel float. Scalar data like height only. |

---

## 12. TextureResource

A RealityKit texture resource for use in materials and shader graphs.

```swift
@MainActor
class TextureResource : Resource, @unchecked Sendable
```

### Static Creation Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `TextureResource(named: String) async throws` | `TextureResource` | Loads a texture from the app bundle by name. |
| `TextureResource(named: String, in: Bundle?) async throws` | `TextureResource` | Loads a texture from a specific bundle. |
| `TextureResource(contentsOf: URL) async throws` | `TextureResource` | Loads a texture from a file URL. |
| `TextureResource(dimensions: .dimensions(width:height:), format: .raw(pixelFormat:), contents: .init(mipmapLevels:))` | `TextureResource` | Creates a texture from raw pixel data. |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `width` | `Int` | Texture width in pixels. |
| `height` | `Int` | Texture height in pixels. |

### Creation Options

#### TextureResource.CreateOptions

```swift
struct TextureResource.CreateOptions
```

| Property | Type | Description |
|----------|------|-------------|
| `semantic` | `TextureResource.Semantic?` | How RealityKit interprets the texture data. |

#### TextureResource.Semantic

| Case | Description |
|------|-------------|
| `.color` | Interpreted as color data (sRGB). |
| `.raw` | Interpreted as raw data (linear, no color space conversion). |
| `.normal` | Interpreted as a normal map. |
| `.hdrColor` | Interpreted as HDR color data. |

---

## 13. TextureResource.DrawableQueue

A queue that provides drawable textures for streaming dynamic content into RealityKit materials.

```swift
class TextureResource.DrawableQueue
```

### Initializer

```swift
init(_ descriptor: TextureResource.DrawableQueue.Descriptor) throws
```

### Descriptor

```swift
struct TextureResource.DrawableQueue.Descriptor
```

| Property | Type | Description |
|----------|------|-------------|
| `pixelFormat` | `MTLPixelFormat` | Pixel format of the drawable textures. |
| `width` | `Int` | Width of the drawable textures. |
| `height` | `Int` | Height of the drawable textures. |
| `usage` | `MTLTextureUsage` | Texture usage flags. |
| `mipmapped` | `Bool` | Whether to generate mipmaps. |

### Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `nextDrawable() throws` | `TextureResource.Drawable` | Dequeues the next available drawable texture. |

### Integration

```swift
// Attach to a TextureResource for use in materials:
try textureResource.replace(withDrawables: drawableQueue)
```

---

## 14. TextureResource.Drawable

A single drawable texture obtained from a `DrawableQueue`.

```swift
class TextureResource.Drawable
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `texture` | `MTLTexture` | The underlying Metal texture to render into. |

### Methods

| Method | Description |
|--------|-------------|
| `commit()` | Commits the drawable, making its contents available to RealityKit for rendering. |

### Usage Pattern

```swift
let drawable = try drawableQueue.nextDrawable()
// Render into drawable.texture using Metal...
drawable.commit()
```

---

## 15. ShapeExtrusionOptions

Options for extruding a 2D shape into a 3D mesh.

```swift
struct ShapeExtrusionOptions
```

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `extrusionMethod` | `ShapeExtrusionOptions.ExtrusionMethod` | `.linear` | How to extrude the shape. |
| `depth` | `Float` | `0.01` | The extrusion depth in meters. |
| `chamferRadius` | `Float` | `0` | Radius for chamfering edges. |
| `materialAssignment` | `ShapeExtrusionOptions.MaterialAssignment` | `.init()` | Controls material assignment to front, back, extrusion faces. |
| `boundaryResolution` | `MeshResource.BoundaryResolution` | `.automatic` | Resolution of curved boundaries. |

### ExtrusionMethod

| Case | Description |
|------|-------------|
| `.linear` | Extrudes linearly along the Z axis. |

### MaterialAssignment

| Property | Type | Description |
|----------|------|-------------|
| `front` | `Int` | Material index for the front face. |
| `back` | `Int` | Material index for the back face. |
| `extrusion` | `Int` | Material index for the extruded side faces. |

---

## 16. GenerateTextOptions

Options for generating a 3D mesh from text.

```swift
struct GenerateTextOptions
```

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `font` | `CTFont` | System font | The font to use for text rendering. |
| `containerFrame` | `CGRect?` | `nil` | Optional frame for text layout. |
| `alignment` | `CTTextAlignment` | `.natural` | Text alignment within the container frame. |
| `lineBreakMode` | `CTLineBreakMode` | `.byWordWrapping` | How to break lines of text. |
| `extrusionOptions` | `ShapeExtrusionOptions` | `.init()` | Options for extruding the text into 3D. |

---

## 17. MeshDescriptor

A high-level description of mesh geometry used to create a `MeshResource`.

```swift
struct MeshDescriptor
```

### Initializers

| Signature | Description |
|-----------|-------------|
| `init()` | Creates an empty mesh descriptor. |
| `init(name: String)` | Creates a named empty mesh descriptor. |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `name` | `String` | Name identifier for the mesh. |
| `positions` | `MeshBuffer<SIMD3<Float>>` | Vertex positions. |
| `normals` | `MeshBuffer<SIMD3<Float>>` | Vertex normals. |
| `tangents` | `MeshBuffer<SIMD3<Float>>` | Vertex tangents. |
| `bitangents` | `MeshBuffer<SIMD3<Float>>` | Vertex bitangents. |
| `textureCoordinates` | `MeshBuffer<SIMD2<Float>>` | Primary UV coordinates. |
| `primitives` | `MeshDescriptor.Primitives` | Primitive topology and indices. |
| `materials` | `MeshDescriptor.Materials` | Material assignment for the mesh. |

### Primitives

| Case | Description |
|------|-------------|
| `.triangles(_ indices: [UInt32])` | Triangle list with explicit indices. |
| `.trianglesAndQuads(triangles: [UInt32], quads: [UInt32])` | Mixed triangles and quads. |
| `.polygons(_ counts: [UInt8], _ indices: [UInt32])` | General polygons with per-face vertex counts. |

---

## 18. MeshBuffer

A typed buffer for mesh data such as positions, normals, and UVs.

```swift
struct MeshBuffer<Element>
```

### Initializers

| Signature | Description |
|-----------|-------------|
| `init(_ array: [Element])` | Creates a buffer from an array. |

### Common Element Types

| Type | Usage |
|------|-------|
| `SIMD3<Float>` | Positions, normals, tangents, bitangents. |
| `SIMD2<Float>` | Texture coordinates. |
| `UInt32` | Indices. |
| `UInt16` | Compact indices. |

---

## 19. MeshResource

A 3D mesh resource used to render geometry in RealityKit.

```swift
@MainActor
class MeshResource : Resource, @unchecked Sendable
```

### Static Factory Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `MeshResource(from: LowLevelMesh) throws` | `MeshResource` | Creates from a `LowLevelMesh`. |
| `MeshResource.generate(from: [MeshDescriptor]) throws` | `MeshResource` | Creates from an array of mesh descriptors. |
| `MeshResource.generateBox(size: Float) -> MeshResource` | `MeshResource` | Generates a cube. |
| `MeshResource.generateBox(size: SIMD3<Float>) -> MeshResource` | `MeshResource` | Generates a box with per-axis sizes. |
| `MeshResource.generateBox(width: Float, height: Float, depth: Float, cornerRadius: Float) -> MeshResource` | `MeshResource` | Generates a rounded box. |
| `MeshResource.generateSphere(radius: Float) -> MeshResource` | `MeshResource` | Generates a sphere. |
| `MeshResource.generatePlane(width: Float, depth: Float) -> MeshResource` | `MeshResource` | Generates a flat plane. |
| `MeshResource.generatePlane(width: Float, height: Float, cornerRadius: Float) -> MeshResource` | `MeshResource` | Generates a rounded flat plane. |
| `MeshResource.generateCylinder(height: Float, radius: Float) -> MeshResource` | `MeshResource` | Generates a cylinder. |
| `MeshResource.generateCone(height: Float, radius: Float) -> MeshResource` | `MeshResource` | Generates a cone. |
| `MeshResource.generateText(_ text: String, ...) -> MeshResource` | `MeshResource` | Generates 3D text geometry. |

### Methods

| Method | Description |
|--------|-------------|
| `replace(with: MeshResource.Contents) throws` | Replaces the mesh contents at runtime. |
| `contents` | `MeshResource.Contents` -- The current mesh contents (read-only). |
| `bounds` | `BoundingBox` -- The axis-aligned bounding box of the mesh. |

---

## 20. MeshResource.Contents

A container holding the complete mesh data: models, instances, and skeleton.

```swift
struct MeshResource.Contents
```

### Initializers

| Signature | Description |
|-----------|-------------|
| `init()` | Creates empty contents. |
| `init(_ descriptors: [MeshDescriptor])` | Creates contents from mesh descriptors. |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `models` | `MeshModelCollection` | Collection of mesh models. |
| `instances` | `MeshInstanceCollection` | Collection of mesh instances (transforms applied to models). |
| `skeletons` | `MeshSkeletonCollection` | Collection of mesh skeletons for animation. |

---

## 21. MeshResource.Part

A submesh within a model, associated with a single material.

```swift
struct MeshResource.Part
```

### Initializers

| Signature | Description |
|-----------|-------------|
| `init(id: String, materialIndex: Int)` | Creates a part with a given ID and material index. |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `id` | `String` | Unique identifier for this part. |
| `materialIndex` | `Int` | Index into the entity's materials array. |
| `positions` | `MeshBuffer<SIMD3<Float>>` | Vertex positions. |
| `normals` | `MeshBuffer<SIMD3<Float>>?` | Vertex normals. |
| `tangents` | `MeshBuffer<SIMD3<Float>>?` | Vertex tangents. |
| `bitangents` | `MeshBuffer<SIMD3<Float>>?` | Vertex bitangents. |
| `textureCoordinates` | `MeshBuffer<SIMD2<Float>>?` | UV coordinates. |
| `triangleIndices` | `MeshBuffer<UInt32>?` | Triangle index buffer. |

---

## 22. MeshResource.Model

A named model containing one or more parts that share a common coordinate space.

```swift
struct MeshResource.Model
```

### Initializers

| Signature | Description |
|-----------|-------------|
| `init(id: String, parts: [MeshResource.Part])` | Creates a model with the given parts. |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `id` | `String` | Unique identifier for this model. |
| `parts` | `MeshPartCollection` | The parts (submeshes) belonging to this model. |

---

## 23. MeshResource.Instance

A placed instance of a model with a transform, enabling mesh reuse.

```swift
struct MeshResource.Instance
```

### Initializers

| Signature | Description |
|-----------|-------------|
| `init(id: String, model: String, at: float4x4)` | Creates an instance of a model with a transform. |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `id` | `String` | Unique identifier for this instance. |
| `model` | `String` | ID of the `MeshResource.Model` this instance refers to. |
| `transform` | `float4x4` | The 4x4 transformation matrix applied to the model. |

---

## Quick Reference: Common Workflows

### LowLevelMesh Creation Pipeline

```
Attribute + Layout -> Descriptor -> LowLevelMesh -> MeshResource -> ModelComponent
```

### LowLevelTexture Update Pipeline

```
LowLevelTexture.read()     -> bind to compute shader input
LowLevelTexture.replace()  -> bind to compute shader output
LowLevelTexture.textureResource() -> use in ShaderGraphMaterial
```

### High-Level Mesh Pipeline

```
MeshDescriptor -> MeshResource.generate(from:) -> ModelComponent
```

or

```
MeshResource.Part -> MeshResource.Model -> MeshResource.Contents -> MeshResource.replace(with:)
```
