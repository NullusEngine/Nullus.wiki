# Prefab Workflow

> [中文](zh-CN-scene-prefabs) | **English** | [Docs](Home) | [Repository](https://github.com/NullusEngine/Nullus)

A Prefab turns an object hierarchy into a reusable asset: the source Prefab defines the structure, instances in a scene reference it, and per-instance edits are recorded as overrides. Editing a Prefab happens in a dedicated Prefab Stage rather than directly in the scene.

## Core concepts

| Concept | Description |
| --- | --- |
| Prefab asset | A `.prefab` asset serialized from an object hierarchy, with an asset ID and sub-asset key |
| Prefab instance | The instance root in a scene that references a Prefab and records the mapping back to source objects |
| Override | The difference between an instance and its source Prefab, recorded as patch operations |
| Prefab Stage | A mode that opens one Prefab for editing |
| Prefab Variant | A Prefab derived from another Prefab |
| Unpack | Expanding an instance into scene-owned objects and severing the link to the source Prefab |
| Generated read-only | A Prefab sub-asset produced by an importer and marked as not directly editable |

## Creating a Prefab from a scene

1. Arrange the object hierarchy in the Hierarchy.
2. Create a Prefab through the editor and choose a destination path.
3. The editor serializes the hierarchy into an object graph document and writes the Prefab asset.
4. The original objects become a Prefab instance, and later edits are recorded as overrides.

Importing a model also produces Prefab sub-assets. Those are marked generated read-only; create an editable Variant before modifying them.

## Prefab Stage

Opening a Prefab enters the Prefab Stage: an isolated editing context containing only that hierarchy, in which the scene and the stage each own their own object graph.

Stage state includes:

- The associated Prefab asset ID, path, and sub-asset key
- Whether it is loaded and whether it has unsaved changes
- Whether it is editable and whether it is generated read-only
- The stage root object and the object graph captured when it opened

Saving the stage writes changes back to the Prefab asset. Closing a stage with unsaved changes prompts for confirmation.

## Overrides

Overrides are recorded as patch operations instead of per-object payloads:

- A patch records the source object, instance object, property path, and operation content.
- Structural changes such as added or removed objects are recorded as object record arrays.
- Each record carries the owning Prefab layer name, which is what makes nesting work.

The Hierarchy colors instances by state: normal, connected root, connected child, containing overrides, missing reference, generated read-only, pending, and unpacked. Selecting an instance makes the revertible overrides visible in the Inspector.

## Prefab Variants

A Variant is created from another Prefab and stores only the differences. Creation needs:

- The base Prefab's asset ID and sub-asset key
- The destination path and the new Variant's asset ID
- Whether the base is generated read-only and whether the destination already exists

When the base is generated read-only, the creation flow first converts it into an editable form before producing the Variant.

## Nesting and preserved data

An instance record preserves:

- The source-to-instance object ID mapping and the reverse lookup from instance objects to source IDs
- The local patch list
- The preserved instance root object ID
- Preserved records for added objects and the object correspondence table
- Preserved asset references and resolved assets
- The list of nested child instances

This is what lets an instance map back to its source correctly after saving, reloading, and reimporting.

## Unpacking

Unpacking expands an instance into scene-owned objects:

- It returns the expanded root object.
- It reports the object IDs that became scene-owned.
- It preserves references that still point at external assets.

The hierarchy stops following the source Prefab afterwards.

## Resource lifetime

Prefab instances share the read-only data of their source Prefab. Creation, saving, and destruction are tracked by a dedicated resource lifetime manager, which avoids decoding the same Prefab repeatedly and avoids leaving dangling references during teardown.

## Related formats

Prefabs and scenes share one object graph format: `$owned` expresses lifecycle ownership, while `fileID` / `guid` / `type` expresses references. The read and write rules are in [Reflection and Serialization](en-architecture-reflection-serialization).

## Next steps

- [Reflection and Serialization](en-architecture-reflection-serialization) explains the file structure behind scenes and Prefabs.
- [Asset Browser and Import](en-assets-pipeline) manages Prefab assets and their dependencies.
