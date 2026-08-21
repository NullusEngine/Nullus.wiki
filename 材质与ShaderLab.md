# 材质与 ShaderLab

Nullus 将材质作为受资产数据库、资源生命周期和渲染绑定共同管理的资源。材质不是单纯的纹理集合：它同时表达 shader 关联、参数、纹理槽、关键词、渲染队列和部分渲染状态。

## StandardPBR

引擎内置 StandardPBR ShaderLab 资源。模型导入时，生成的材质、纹理和子资源会接入这条 PBR 内容路径；纹理颜色空间和材质槽位语义由导入与材质系统共同维护。

StandardPBR 是当前项目的默认 PBR 基线，而不是对所有外部材质语义的无损承诺。导入第三方资产后，应在 Asset Browser 和 Material Editor 中检查材质、纹理和透明/双面等实际结果。

## ShaderLab 材质模型

ShaderLab 材质从其关联 shader 的属性描述构建默认值，支持以下公开属性类型：

| 属性类型 | 用途 |
| --- | --- |
| Float | 标量参数。 |
| Int | 整数或离散数值参数。 |
| Color | 颜色值。 |
| Vector | 四分量向量值。 |
| Texture | 纹理资源引用。 |

材质还可维护：

- keyword 集合，用于选择请求的 shader variant；
- render queue 覆盖；
- shader 关联及在重载时保留的兼容属性值。

参数定义来自 shader，材质保存的是该定义下的具体取值。要增加长期可编辑的参数，应先修改 ShaderLab 属性定义，而不是只在 Editor 侧添加临时控件。

## Material Editor

Material Editor 是面向项目材质的可视化编辑入口。它支持选择或拖入材质与 shader，并按当前目标动态生成可编辑内容。

可在 Editor 中完成：

- 选择材质和关联 shader；
- 查看和编辑 shader 参数与纹理；
- 修改 blend、正反面剔除、深度测试、深度写入、颜色写入等材质状态；
- 保存到文件或从文件重新加载；
- 打开预览、重置到默认状态。

Asset Browser 会将材质请求为球体预览，并使用 GPU 预览路径或缓存结果显示缩略图。大型材质或依赖尚未就绪时，预览会异步完成。

## 资源加载与预热

材质工件由 MaterialManager 管理，可按需加载、异步请求、为预览请求并在场景启动阶段预热。预热材质与纹理时，系统会在网格资源任务充分排空后再推进纹理请求，以避免资源加载互相挤占。

这意味着：

- 第一次打开大场景时，材质和纹理可能先后进入 ready 状态；
- 预览和缩略图不应在主线程同步等待 GPU 读回；
- 资源生命周期和缓存由系统管理，项目代码不应随意持有已卸载资源的裸引用。

## ShaderLab 重载

ShaderLab 重载先验证候选 shader 与请求的变体。校验成功后，系统在重载屏障内替换 shader 快照，刷新仍绑定该 shader 的材质，并使受影响的 pipeline generation 失效；校验失败时保留原有有效状态并返回诊断。

这条机制保证“新的 shader 已经通过验证”才会影响关联材质。它不意味着任何未保存的 Editor 修改都能绕过资产导入、编译或 variant 约束。

## 使用建议

1. 将模型、纹理、材质和 ShaderLab 源保存在项目 Assets 路径下。
2. 先确认导入生成的 StandardPBR 材质和纹理槽位，再做项目级改动。
3. 用 Material Editor 修改参数和渲染状态，用 Asset Browser 的球体缩略图快速检查结果。
4. 对 shader 变更关注诊断和 variant 校验；在确认有效前不要假设运行时已接受新版本。
5. 通过 [[渲染架构]] 理解材质数据如何进入 pass 和 object 绘制。

脚本 API v1 目前不提供 Renderer、Material 或资源加载 API；C# / Lua 游戏脚本不能替代 Editor 与原生资源管线进行材质资产管理。相关脚本边界见 [[脚本系统]]。
