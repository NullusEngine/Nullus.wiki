# Nullus Engine

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/NullusEngine/Nullus/Images/NullusLogo.png" width="280" alt="Nullus Engine">
</p>

<p align="center">
  <strong>面向实时 3D 创作的 C++20 原生引擎</strong><br>
  场景、资产、脚本、Editor、运行时和多后端渲染使用同一条引擎主链路。
</p>

Nullus 是一个持续演进的 C++ 3D 引擎。它提供项目启动器和可视化 Editor，也保留了面向引擎研发的模块边界、反射代码生成和显式 RHI 架构。本 Wiki 面向使用者与贡献者，介绍当前可用的工作流和工程约束。

> 本 Wiki 只描述已经接入主线的能力。设计稿、性能实验、RenderDoc 捕获记录和版本绑定的验证证据仍以源码仓库中的 Docs 目录为准。

## 从这里开始

- [[快速开始]]：获取源码、准备依赖、构建并启动 Editor。
- [[编辑器与资产工作流]]：项目、场景、资源导入、Prefab 和日常编辑闭环。
- [[渲染架构]]：RHI、FrameGraph、着色器与大场景渲染能力。
- [[材质与ShaderLab]]：StandardPBR、参数、关键字、预览与重载。
- [[脚本系统]]：C# / Lua、生命周期、热重载与调试。

## 当前能力概览

| 模块 | 当前能力 |
| --- | --- |
| Editor 与项目 | Launcher、Hierarchy、Scene View、Game View、Inspector、Gizmo、命中代理选取、播放控制、Asset Browser。 |
| 场景与数据 | Scene、GameObject、Component、反射元数据、对象图序列化和 Prefab 工作流。 |
| 渲染 | 显式 RHI、FrameGraph、前向与延迟场景路径、GBuffer、clustered lighting、decal、天空盒、透明物体与 Editor 输出。 |
| 材质 | StandardPBR、ShaderLab、材质参数/关键字/渲染队列、Material Editor 和材质球预览。 |
| 资产 | glTF / FBX 导入、网格 LOD、纹理颜色空间与 Mip/压缩构建、材质/ShaderLab 工件、缩略图和异步预览。 |
| 脚本 | CoreCLR C# 与 Lua 共用原生 ABI；组件生命周期、输入、时间、场景和对象 API。 |
| 原生基础设施 | MetaParser 反射生成、JobSystem、线程化 Render/RHI 生命周期、Profiling facade。 |

## 平台与图形后端

| 平台 | 默认图形后端 | 当前说明 |
| --- | --- | --- |
| Windows | DX12 | 当前已验证的显式 RHI 运行时主线。 |
| Linux / WSL | Vulkan 1.1 | 当前已验证的显式 RHI 运行时主线；WSLg 是维护中的验证基线。 |
| macOS | Metal | 工程包含原生 Metal 后端和默认构建目标；Apple 运行时验证按平台单独维护。 |
| DX11 / OpenGL | 非主线 | 代码仍在迁移，当前会被显式限制，不应作为项目交付目标。 |

更多背景和限制见 [[渲染架构]]。

## 文档范围

本 Wiki 是导航和操作手册层。以下内容继续保留在主仓库，便于与代码、提交和测试结果一起审阅：

- Docs/superpowers/plans 与 Docs/superpowers/specs 下的计划和设计稿；
- RenderDoc、HZB 等依赖特定提交/后端的验证记录；
- CI、性能测试和构建细节的完整证据。

源码主页、许可和贡献要求请见：

- [Nullus GitHub 仓库](https://github.com/NullusEngine/Nullus)
- [README](https://github.com/NullusEngine/Nullus/blob/main/README.md)
- [CONTRIBUTING](https://github.com/NullusEngine/Nullus/blob/main/CONTRIBUTING.md)
- [LICENSE](https://github.com/NullusEngine/Nullus/blob/main/LICENSE)
