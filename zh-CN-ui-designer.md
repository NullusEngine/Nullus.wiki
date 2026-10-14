# UI Designer 与编辑器扩展

> **中文** | [English](en-ui-designer) | [Docs](Home) | [Repository](https://github.com/NullusEngine/Nullus)

编辑器既是 UI 系统的使用者，也是它的压力测试。本页说明 UI 文档的可视化编辑入口，以及项目脚本如何扩展编辑器界面。

## UI Document Designer

编辑器提供 `UIDocumentDesigner` 面板，用于打开与编辑 UI 文档：

- 打开文档后按 `UIDocument` 的定义构建元素树；
- 选中节点后在属性区编辑布局、样式、文本与控件属性；
- 文档模型与运行时实例分离，设计期修改不会直接改动运行中的 `UIDocumentInstance`；
- 保存写回文档 JSON，刷新后重新实例化并递增代次。

设计模型的校验逻辑与运行时共用同一套解析代码，因此文档在设计器里能解析、在运行时也能解析；解析失败会给出带路径的诊断，而不是静默丢弃节点。

编辑器自身的界面覆盖层也通过同一套 UI 运行时发布：编辑器把界面绘制到独立覆盖层，再由渲染侧合成，而不是在业务代码里直接操作渲染资源。

## 脚本扩展编辑器

项目内的编辑器脚本可以注册自定义 Inspector、工具窗口与菜单项。

### 目录约定

```text
<Project>/Assets/**/Editor/**/*.cs   ->   GameScriptsEditor.dll（只在编辑器加载）
<Project>/Assets/**/*.cs             ->   GameScripts.dll（进入玩家构建）
```

编辑器脚本可以引用 `Nullus.Editor`，并继承 `ComponentEditor` 或 `EditorWindow`。

### 自定义 Inspector

```csharp
using Nullus;
using Nullus.Editor;

namespace Nullus.GameScriptsEditor;

[CustomEditor(typeof(UICanvasComponent))]
[CanEditMultipleObjects]
public sealed class UiCanvasInspector : ComponentEditor
{
    public override void OnInspectorGUI()
    {
        EditorGUILayout.HelpBox("脚本绘制", MessageType.Info);
        EditorGUILayout.PropertyField(serializedObject.FindProperty("document"));

        if (EditorGUILayout.Button("重置像素比"))
        {
            var pixelsPerUnit = serializedObject.FindProperty("pixelsPerUnit");
            if (pixelsPerUnit is not null)
            {
                pixelsPerUnit.floatValue = 100.0f;
                ApplyModifiedProperties();
            }
        }
    }
}
```

### 自定义工具窗口

```csharp
using Nullus.Editor;

namespace Nullus.GameScriptsEditor;

public sealed class AssetAuditWindow : EditorWindow
{
    [EditorMenuItem("Window/Asset Audit")]
    public static void ShowWindow()
    {
        var window = GetWindow<AssetAuditWindow>() ?? new AssetAuditWindow();
        window.Open();
    }

    public override void OnGUI()
    {
        EditorGUILayout.Label("Hello from a project editor script");
    }
}
```

## 目标类型匹配规则

自定义编辑器可以针对两类目标：

| 目标 | 匹配方式 |
| --- | --- |
| 反射引擎组件 | 使用带 `NativeTypeName` 的生成类型，例如 `typeof(UICanvasComponent)` |
| 项目脚本组件 | 使用 `Nullus.Behaviour` 子类，按脚本自身类型名匹配 |

所有脚本组件在原生侧共享同一个 `ScriptComponent` 反射类型，因此脚本组件的编辑器按脚本自身的类型名匹配（C# 全名）。一个脚本的编辑器不会影响其他脚本组件。脚本组件之间暂不支持基类继承匹配。

## 数据访问约束

脚本不能直接写组件对象。所有读写都经过 `serializedObject` / `SerializedProperty`，提交时走 `ApplyModifiedProperties()`，从而共享同一套撤销、Prefab Override 与多对象编辑语义。

## 可用控件

`EditorGUILayout` 当前提供：

- `Label`、`Space`
- `Toggle`、`IntField`、`FloatField`、`Slider`
- `TextField`、`Button`、`HelpBox`
- `PropertyField`
- `BeginHorizontal` / `EndHorizontal`、`BeginVertical` / `EndVertical`

## 注册与优先级

- 同名目标的脚本编辑器默认优先级高于内置编辑器，因此可以覆盖内置实现；
- 重复的（目标类型、继承规则、优先级）组合会直接报错；
- 菜单项只能挂在 `Window` 与 `Tools` 两个顶层菜单下。

## 错误隔离

脚本或编辑器抛出的异常会被捕获：该 Inspector 回退为通用绘制并显示错误；连续失败超过阈值后停用该脚本编辑器，不影响其他面板。脚本重新编译后会自动重扫注册表并重建已打开的编辑器与窗口实例。

## 当前边界

- v1 不开放脚本 `CustomPropertyDrawer` 注册；
- 不提供任意 ImGui 直通，控件集合固定为上面列出的受控 API。

需要更强的扩展能力时，先扩展受控控件集合与注册模型，再更新本文档。

## 下一步

- [编辑器脚本扩展](zh-CN-architecture-editor-extensions)：与模块结构相关的说明。
- [UI 系统概览](zh-CN-ui-overview)：回到运行时语义。
