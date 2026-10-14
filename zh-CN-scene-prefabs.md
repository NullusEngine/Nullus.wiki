# Prefab 工作流

> **中文** | [English](en-scene-prefabs) | [Docs](Home) | [Repository](https://github.com/NullusEngine/Nullus)

Prefab 把一段对象层级变成可复用资产：源 Prefab 定义结构，场景里的实例引用它，实例上的修改以 Override 形式记录。编辑 Prefab 时会在独立的 Prefab Stage 中打开，而不是直接改场景。

## 基本概念

| 概念 | 说明 |
| --- | --- |
| Prefab 资产 | 由对象层级序列化而来的 `.prefab` 资产，带资产 ID 与子资源键 |
| Prefab 实例 | 场景中引用某个 Prefab 的对象根，记录到源对象的映射 |
| Override | 实例相对源 Prefab 的字段或结构差异，以补丁操作记录 |
| Prefab Stage | 单独打开某个 Prefab 进行编辑的模式 |
| Prefab Variant | 以另一个 Prefab 为基底派生的 Prefab |
| 解除关联（Unpack） | 把实例展开为场景自有对象，断开与源 Prefab 的连接 |
| 生成只读 | 由导入器生成的 Prefab 子资产，标记为不可直接编辑 |

## 从场景创建 Prefab

1. 在 Hierarchy 中组织好对象层级。
2. 通过编辑器创建 Prefab，指定目标路径。
3. 编辑器把层级序列化为对象图文档，写入 Prefab 资产。
4. 原对象转换为 Prefab 实例，后续改动按 Override 记录。

导入模型时也会生成 Prefab 子资产，这类 Prefab 标记为生成只读，需要修改时先创建可编辑 Variant。

## Prefab Stage

打开 Prefab 会进入 Prefab Stage：一个只包含该 Prefab 层级的独立编辑上下文，场景与 Stage 各自持有自己的对象图。

Stage 状态包含：

- 关联的 Prefab 资产 ID、路径与子资源键；
- 是否已加载、是否有未保存修改；
- 是否可编辑、是否为生成只读；
- Stage 根对象与打开时的对象图快照。

保存 Stage 会把改动写回 Prefab 资产；关闭 Stage 时若存在未保存修改，编辑器会提示。

## Override

Override 以补丁操作记录，而不是为每种对象写专用载荷：

- 补丁记录源对象、实例对象、属性路径与操作内容；
- 结构变化（新增对象、删除对象）记录为对象记录数组；
- 记录所属的 Prefab 层级名，用于嵌套场景。

Hierarchy 会用不同颜色区分状态：普通、连接根、连接子对象、含 Override、缺失引用、生成只读、待处理、已解除关联。选中实例时，Inspector 会显示可回退的 Override。

## Prefab Variant

Variant 以另一个 Prefab 为基底创建，自身只记录差异。创建时需要给出：

- 基底 Prefab 的资产 ID 与子资源键；
- 目标路径与新 Variant 的资产 ID；
- 基底是否为生成只读、目标路径是否已存在。

基底是生成只读时，创建流程会先把它转换为可编辑形态，再生成 Variant。

## 嵌套与保留数据

实例记录会保留：

- 源到实例的对象 ID 映射，以及实例对象到源对象 ID 的反向查找；
- 局部补丁列表；
- 实例根对象 ID；
- 新增对象的保留记录与对象对应关系；
- 保留的资产引用与已解析资产；
- 嵌套子实例列表。

这些数据让实例在保存、重载与重新导入后仍能准确回表到源 Prefab。

## 解除关联

解除关联会把实例展开成场景自有对象：

- 返回展开后的根对象；
- 记录转为场景所有的对象 ID 列表；
- 保留仍然指向外部资产的引用。

解除后该层级不再随源 Prefab 更新。

## 资源生命周期

Prefab 实例共享源 Prefab 的只读数据。实例创建、保存与销毁由专门的资源生命周期管理器跟踪，避免同一 Prefab 被重复解码，也避免销毁过程中留下悬空引用。

## 相关格式

Prefab 与场景共用同一套对象图格式：`$owned` 表达生命周期归属，`fileID` / `guid` / `type` 表达引用。写入与读取规则见[反射与序列化](zh-CN-architecture-reflection-serialization)。

## 下一步

- [反射与序列化](zh-CN-architecture-reflection-serialization)：理解 Prefab 与场景的文件结构。
- [Asset Browser 与导入](zh-CN-assets-pipeline)：管理 Prefab 资产的导入与依赖。
