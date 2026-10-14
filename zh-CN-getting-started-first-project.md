# 第一个项目

> **中文** | [English](en-getting-started-first-project) | [Docs](Home) | [Repository](https://github.com/NullusEngine/Nullus)

本页用最短路径得到一个可运行结果：创建项目、搭一个场景、加一个光源、挂上第一个脚本并进入 Play。全程不需要离开编辑器。

## 前置条件

已经按[环境准备与构建](zh-CN-getting-started-build)构建出 `Editor` 与 `Launcher`。

## 1. 创建项目

启动 Launcher，选择新建项目，给出项目名、磁盘路径与模板。创建向导会：

1. 建立项目目录，并创建 `Assets/`、`ProjectSettings/` 与 `UserSettings/`；
2. 把所选模板 `content/` 下的内容复制进项目。内置的 Empty Project 模板位于 `App/Assets/Templates/EmptyProject`，随附 `Assets/Scripts/ExampleBehaviour.cs` 与 `ExampleBehaviour.lua`；
3. 写入 `<Project>.nullus` 项目文件。

`Library/` 由编辑器首次打开项目时生成。

`<Project>.nullus` 记录分辨率、图形后端、启动场景、是否启用线程化渲染等启动期选项。这些值在编辑器与游戏启动时读取，运行中不可更改。完整键位说明见[项目设置参考](zh-CN-reference-layout-cli#项目文件)。

## 2. 打开编辑器

在 Launcher 中打开刚创建的项目，编辑器会打开上次使用的场景，首次进入时为空场景。

进入后先确认右下角状态栏与编辑器标题栏显示的是目标项目，避免把改动写进别的工程。

## 3. 搭一个场景

1. 在 Hierarchy 中创建一个 GameObject。
2. 在 Inspector 中确认它已经自带 `TransformComponent`。
3. 通过组件选择器添加 `CameraComponent`，把相机放在物体附近。
4. 再添加 `LightComponent`，把类型设为方向光以外时记得设置 `Range` 与 `OuterCutoff`。
5. 用 Scene View 的 Gizmo 调整 Transform，直到画面可见。

需要网格时导入一个模型，或用 `GameObject.CreatePrimitive` 在脚本里生成图元。模型与纹理的导入流程见[模型、网格与纹理](zh-CN-assets-models-textures)。

保存场景。场景与 Prefab 都以反射驱动的对象图保存，关系与组件字段一并落盘，具体格式见[反射与序列化](zh-CN-architecture-reflection-serialization)。

## 4. 写第一个 C# 脚本

在项目的 `Assets` 目录下新建 `.cs` 文件，派生 `Nullus.Behaviour`：

```csharp
using Nullus;

public sealed class Rotator : Behaviour
{
    private void Awake()
    {
        Debug.Log("Rotator awake");
    }

    private void Update()
    {
        transform.Rotate(Vector3.up * (30.0f * Time.deltaTime));
    }
}
```

保存后资产监听器会增量构建程序集，构建成功后编辑器在帧边界热重载并保留字段；构建失败会继续运行上一份有效程序集，错误进入 Console。

把脚本挂到 GameObject 上，按 Play 进入运行态。停止后回到编辑态。

## 5. 写第一个 Lua 脚本

Lua 脚本返回一个 module 表，生命周期函数是表上的成员，通过 `self` 访问所在对象：

```lua
local Module = {}

function Module:Update()
    local position = self.transform.localPosition
    position.x = position.x + Nullus.Time.deltaTime
    self.transform.localPosition = position
end

return Module
```

`Nullus` 是引擎暴露的全局 API 表（例如 `Nullus.Time`）。保存 `.lua` 文件不需要编译步骤，编辑器下次运行或重载时直接生效。两种语言的差异见[C# 与 Lua](zh-CN-scripting-overview#c-与-lua-的分工)。

## 6. 运行与观察

- 按 Play 进入运行态；Game View 显示最终画面，Scene View 保留编辑视角。
- Console 收集脚本日志与错误。
- 打开 Profiler 面板观察 Timeline 或 Tracy 数据（需要相应构建开关，见[性能分析与图形调试](zh-CN-quality-profiling)）。

## 目录里多了什么

| 路径 | 内容 |
| --- | --- |
| `Assets/` | 源资产与脚本 |
| `ProjectSettings/` | 项目级设置 |
| `UserSettings/` | 本机用户设置，例如 `editor-settings.json` |
| `Library/` | 导入结果、工件、缩略图缓存与 IDE 工作区 |
| `Library/ScriptApi/ScriptApi.json` | 合并后的脚本 API 清单 |

`Library/` 是可重建的中间产物，不应纳入版本控制。

## 下一步

- [编辑器工作区](zh-CN-editor-workspace)：把界面用顺手。
- [场景与对象](zh-CN-scene-objects)：理解 GameObject 与组件的关系。
- [脚本 API 参考](zh-CN-scripting-api)：查看可用的类型与成员。
