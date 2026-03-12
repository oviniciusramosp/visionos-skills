---
name: visionos-mesh-textures-ref
description: >
  Reference for RealityKit LowLevelMesh and LowLevelTexture APIs on visionOS/iOS/macOS.
  Covers creating custom GPU-accessible meshes with vertex/index buffers, dynamic height maps
  with compute shaders, interactive geometry (water simulation, terrain editing), and real-time
  texture streaming. Activate when user works with LowLevelMesh, LowLevelTexture, custom vertex
  formats, Metal compute shaders for RealityKit, height maps, plane meshes, or dynamic geometry
  in RealityKit/visionOS projects.
user-invocable: true
---

# visionOS LowLevelMesh & LowLevelTexture Reference

## Overview

This skill contains comprehensive API reference and code examples for RealityKit's low-level GPU-accessible mesh and texture APIs, extracted from Apple's official documentation.

**Platform availability:** iOS 18.0+, macOS 15.0+, visionOS 2.0+

## Key Concepts

### LowLevelMesh
A container for vertex data that allows you to create and update meshes using your own custom vertex format. Unlike `MeshResource`, it gives direct access to the underlying GPU buffers, enabling real-time updates via Metal compute shaders.

**Critical rules:**
- Define custom vertex structures in a Metal Shading Language header file (`.h`) and bridge to Swift
- Always loop over vertices/indices WITHIN `withUnsafeMutableBytes`/`withUnsafeMutableIndices` callbacks (calling these methods repeatedly is costly)
- RealityKit considers counterclockwise winding order to be front-facing
- Bounds in `LowLevelMesh.Part` MUST encompass all vertices or RealityKit may cull the mesh incorrectly
- Use `replace(bufferIndex:using:)` for GPU writes, `withUnsafeMutableBytes` for CPU writes

### LowLevelTexture
A texture with direct GPU access for real-time updates via Metal compute shaders. Used for dynamic height maps, normal maps, and procedural textures.

**Critical rules:**
- Use `read()` for GPU reading, `replace(using:)` for GPU writing
- When using double-buffered read/write, pass readable texture at one index and writable at another
- Common pattern: RGBA32Float format where RGB = normals, A = height

### Workflow Pattern
1. Define custom vertex struct in Metal header
2. Create `LowLevelMesh` with `Descriptor` (attributes, layouts, capacity)
3. Fill vertex/index buffers (CPU or GPU)
4. Set mesh parts with topology and bounds
5. Create `MeshResource(from:)` and attach to entity via `ModelComponent`
6. For dynamic updates: dispatch Metal compute shaders each frame using `replace()` methods

## Files in This Skill

- `examples.md` - Complete Swift and Metal code examples organized by topic
- `api-reference.md` - Full API signatures for all related types

## Source Documentation

- [Creating a plane with low-level mesh](https://developer.apple.com/documentation/realitykit/creating-a-plane-with-low-level-mesh)
- [Generating interactive geometry with RealityKit](https://developer.apple.com/documentation/realitykit/generating-interactive-geometry-with-realitykit)
- [Creating a dynamic height map with low-level texture](https://developer.apple.com/documentation/realitykit/creating-a-dynamic-height-map-with-low-level-texture)
