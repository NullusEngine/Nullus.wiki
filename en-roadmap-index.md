# Feature Status Matrix

> [中文](zh-CN-roadmap-index) | **English** | [Docs](Home) | [Repository](https://github.com/NullusEngine/Nullus)

This page summarizes status across all areas and acts as a cross-chapter index. Status values:

| Status | Meaning |
| --- | --- |
| Implemented | There is a working implementation and this handbook documents how to use it |
| Partial | A usable subset or a defined foundation exists, but a key capability is missing |
| Planned | Goals and dependencies are analyzed; nothing is implemented |
| Long-term | The direction is defined but the dependency chain has not been opened up yet |

Status describes **capability**, not validation scope. An "implemented" capability is not necessarily validated on every platform; each chapter states its own platform and evidence boundaries.

## Status overview

| Area | Status | Notes | Details |
| --- | --- | --- | --- |
| Scene and object model | Implemented | GameObjects, components, Transform, hierarchy | [Scenes, GameObjects, and Components](en-scene-objects) |
| Component lifecycle | Implemented | Awake / Enable / Start / Update / FixedUpdate / LateUpdate / Destroy | [Lifecycle and Activation](en-scene-lifecycle) |
| Prefab | Partial | Creation/instantiation, Stage saving, and overrides are integrated; Variant/Unpack native workflows lack complete panel entry points | [Prefab Workflow](en-prefab-workflow) |
| Asset pipeline | Implemented | Asset database, artifact manifests, dependency tracking, thumbnails | [Asset Browser and Import](en-assets-pipeline) |
| Model import | Implemented | glTF / FBX / OBJ producing meshes, materials, textures, and Prefabs | [Models, Meshes, and Textures](en-assets-models-textures) |
| Texture mips and compression | Partial | RGBA8/16F and BC1/3/5/7; BC6H, ASTC, and ETC2 are extension points only | Same page |
| Static mesh LOD | Implemented | Built at import, selected at runtime | [LOD and HLOD](en-large-scenes-lod-hlod) |
| HLOD | Partial | Proxy mechanism exists; compatibility range is limited | Same page |
| Visibility pipeline | Implemented | Spatial index, comparison modes, sparse handle output | [Visibility and Occlusion](en-large-scenes-visibility-occlusion) |
| HZB occlusion | Partial | Conservatively enabled on DX12 by capability; other backends unvalidated | Same page |
| Resource residency | Partial | Budgets and deduplication exist; streaming world loading does not | [Residency and Budgets](en-large-scenes-streaming) |
| Render paths | Implemented | Forward and deferred, FrameGraph driven | [Rendering Overview](en-rendering-overview) |
| Material authoring | Partial | Material Editor, ShaderGraph, Working/Saved/Applied, and compilation snapshots; device and interactive acceptance are separate | [Materials and ShaderLab](en-rendering-materials) |
| Distance fields | Partial | Static Mesh/Global Distance Fields, paging, and diagnostics; currently DX12 only | [Distance Fields](en-rendering-distance-fields) |
| Shader workflow | Implemented | HLSL single source, ShaderLab properties and variants | [Materials and ShaderLab](en-rendering-materials) |
| Graphics backends | Partial | DX12 and Vulkan primary; native Metal; DX11 and OpenGL gated | [Graphics Backends and Large-Scene Features](en-rendering-backends) |
| Threaded rendering | Implemented | Game / Render / RHI lanes, three RHI thread modes | [Jobs and Threading](en-architecture-jobs-threading) |
| JobSystem | Implemented | Dependencies, batching, parallel-for, background work and main-thread continuations | Same page |
| Reflection | Implemented | MetaParser generates registration, Inspector, serialization, and script manifest | [Reflection and Serialization](en-architecture-reflection-serialization) |
| Object graph serialization | Implemented | One format shared by scenes and Prefabs | Same page |
| C# scripting | Implemented | CoreCLR, hot reload, debugger attach | [Scripting Overview](en-scripting-overview) |
| Lua scripting | Implemented | Lua 5.4, optional LuaPanda debugging | Same page |
| Scripting API coverage | Partial | Objects, components, camera, light, UI, animation/particle controls, collider settings; general physics queries, audio, and asset loading remain incomplete | [Scripting API Reference](en-scripting-api) |
| UI runtime | Implemented | UIDocument, layout, input routing, data binding, signals, localization | [UI Overview](en-ui-overview) |
| UI animation | Partial | Opacity tracks only | Same page |
| UI Designer | Implemented | Open and edit UI documents in the editor | [UI Designer and Editor Extensions](en-ui-designer) |
| Editor script extensions | Partial | Inspectors, tool windows, menu items; no custom property drawers | [Editor Script Extensions](en-architecture-editor-extensions) |
| Profiling | Implemented | Shared markers, Tracy, Timeline Profiler | [Profiling and Graphics Debugging](en-quality-profiling) |
| RenderDoc integration | Implemented | In-app capture, runner, capture analysis | Same page |
| Test system | Implemented | Behavior tests, performance tests, reflection smoke | [Debugging and Testing](en-quality-debugging) |
| Skeletal animation | Partial | Animator, GPU skinning, states, BlendSpace, Workbench, and cooking; advanced character features and full acceptance remain incomplete | [Animation Authoring Workflow](en-animation-workflow) |
| Physics | Partial | PhysX static colliders and native scene queries; no dynamic rigid bodies or character controller | [Physics Status and Plans](en-physics-roadmap) |
| Audio | Planned | `Audio` artifact type exists; no playback implementation | [Audio and VFX Status and Plans](en-audio-vfx-roadmap) |
| Particles | Partial | CPU/GPU emitters, module stacks, whole-system preview, Sprite/Mesh, and cooking; full features and platform acceptance remain incomplete | [Particle Authoring Workflow](en-audio-vfx-particles) |
| Post-processing | Planned | No general post-processing stack | [Audio and VFX Status and Plans](en-audio-vfx-roadmap) |
| Video and timeline | Planned | No implementation | Same page |
| Gameplay AI foundation | Partial | Native state machine and pushdown automaton, not exposed to scripts | [AI and Networking Status and Plans](en-ai-networking-roadmap) |
| Navigation and behavior trees | Planned | No implementation | Same page |
| Networking | Planned | No transport, sessions, or replication | Same page |
| Packaging and distribution | Partial | Build Profiles, dependencies, cooking, `.npak`, and desktop Players; installers and automatic updates remain incomplete | [Player Packaging and Distribution](en-platform-build-packaging) |
| Terrain and world partitioning | Long-term | Depends on residency and geometry query infrastructure | [Residency and Budgets](en-large-scenes-streaming) |
| 2D tooling | Long-term | No sprites, 2D physics, or 2D animation | This page |
| Visual scripting | Long-term | Specialized material, animation, and particle graphs; no gameplay visual scripting | This page |
| Plugin ecosystem | Long-term | Editor script extensions exist; no third-party distribution model | [Editor Script Extensions](en-architecture-editor-extensions) |
| Mobile and XR | Long-term | Outside the current build and backend targets | [Platform Support](en-platform-build-platforms) |

## Shared dependencies behind the directions

Most planned work converges on a small set of foundations:

1. **Geometric queries** serve physics, AI navigation, and editor picking.
2. **Scalable pose evaluation and character budgets** determine how animation expands to multi-character scenes.
3. **Platform backend abstraction** decides whether audio, video, and mobile can integrate consistently.
4. **Residency and budgets** decide whether terrain, world partitioning, and streaming are feasible.
5. **Asset types and serialization** are the common entry point for every new editor-side feature.

That is why implementation order tends to follow the dependency chain rather than how attractive an individual feature is.

## How to read this

- To use an existing capability, read the operational part of the matching chapter.
- To judge whether a feature can ship, check the status here and then the dependency section of its chapter.
- To plan implementation, start from the shared dependencies rather than a single feature.

## Next steps

- [Engine Overview](en-start-overview) for the capability boundaries.
- [Module Structure](en-architecture-modules) for how the code is organized.
