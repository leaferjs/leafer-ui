<div align="right">

[English](./README-EN.md) | 中文

</div>

<br/>

<p align="center">
  <a href="https://www.leaferjs.com" target="_blank">
    <img src="https://www.leaferjs.com/svg/logo/deer-logo.svg" title="LeaferJS" />
  </a>
</p>

<div align="center">

[![GitHub Stars](https://img.shields.io/github/stars/leaferjs/leafer-ui?style=flat-square&label=Stars&color=ffd700)](https://github.com/leaferjs/leafer-ui/stargazers)
[![NPM Downloads](https://img.shields.io/npm/dm/@leafer-ui/draw?style=flat-square&color=32cd79)](https://www.npmjs.com/package/@leafer-ui/draw)
[![GitHub Release](https://img.shields.io/github/v/release/leaferjs/leafer-ui)](https://github.com/leaferjs/leafer-ui/releases)
[![GitHub License](https://img.shields.io/github/license/leaferjs/leafer-ui)](https://github.com/leaferjs/leafer-ui/blob/main/LICENSE)

</div>

<div align="center">

[LeaferJS 官网](https://www.leaferjs.com) | [Leafer 森林](https://www.leafer.pro) | [文档](https://www.leaferjs.com/ui/guide/) | [示例](https://www.leaferjs.com/examples/) | [博客](https://www.leaferjs.com/#blog) | [Skills](https://www.leaferjs.com/ai/#start) | [MCP](https://context7.com/leaferjs/ai-docs?tab=skills) | [Ask AI](https://context7.com/leaferjs/ai-docs?tab=chat)

</div>

<div align="center">

<b>免费开源可商用 · 5 年+ 持续研发 · 数十万开发者使用 · 百万级图形交互</b>

</div>

<br/>

# 🌿 LeaferJS

**✨ 好用的 Canvas 引擎**

LeaferJS 是一款免费开源、高性能、好用的 Canvas 引擎，可瞬间创建百万级图形，**轻松构建可交互、可编辑的图形应用**。AI 时代的无限画布引擎，借助 AI，人人皆可创造。Leafer 适用于 AI 无限画布、AI 设计工具、AI 视频创作（短剧、漫剧）、图形编辑、小游戏、互动应用、工业可视化等场景。

[借助 AI Skills， 人人皆可创造 →](https://www.leaferjs.com/ai/)

**👉 在浏览器里 “跑得动 100 万个图形” 的 Canvas 引擎**  
**👉 可以做 “Figma 级编辑器” 的 Canvas 内核**

## 🪄 AI 时代的无限画布引擎

轻松开发类似 Lovart、LibTV、TapNow 等无限画布创意产品

<p align="center">
  <a href="https://www.bilibili.com/video/BV1E56vBwEiB" target="_blank">
    <img src="https://www.leaferjs.com/svg/leaferjs.svg?d=1212" />
  </a>
</p>

Leafer 致力于打造前沿的 2D 和未来的 3D 引擎技术，希望创造一套简洁、开放、现代化的 UI 绘图标准，让开发者能够快速地构建 AI 时代的网页、应用、设计、画布、游戏和动画等可视化工具。推动下一代更具个性化的 Figma、Miro、Notion、Unity、Adobe、Canva、Webflow 等创新产品诞生，激发更多创意技术与应用，让每个人都能借助 AI，创造出符合自身需求的工具。

<br/>

<p align="center">
  <a href="https://www.bilibili.com/video/BV1E56vBwEiB" target="_blank">
    <img src="https://www.leaferjs.com/image/video/leaferjs.jpg?d=1126" />
  </a>
</p>
<p align="center">
<b>极致性能 · 极低内存 · 类 DOM API · 图形编辑 · 跨平台 · 零依赖 · 轻量 (70KB min+gzip)</b>
</p>

## 🎨 应用场景

LeaferJS 提供高性能、易扩展的图形交互与编辑能力，适用于多种应用场景：

- 🤖 **AI 场景：** AI 视频创作画布(短剧、漫剧)、AI 无限画布、AI 设计工具、生成式 UI 交互。
- 🛠️ **生产力工具：** 图形编辑器、在线设计平台（Figma/Canva 类）、电子白板、低代码引擎。
- 📊 **工业可视化：** 万级节点电力组态、流程图、资产监控、大规模拓扑图。
- 🎬 **数字内容生成：** 批量生成图片/海报、短视频帧渲染（Node.js 端）、互动 H5。
- 🎮 **互动应用：** 轻量小游戏、品牌互动应用、高频交互数据大屏。

## 🔥 性能表现

LeaferJS 将 Web 百万级图形交互与编辑的性能上限提升了约一个数量级。可在 **1.28 秒内创建 100 万个可交互矩形**，仅占用 **320 MB** 内存，并保持 **60 FPS** 的单元素拖拽体验。

| 测试项 (100万个可交互矩形) | 传统 Canvas 库          | **LeaferJS** | 提升             |
| :------------------------- | :---------------------- | :----------- | :--------------- |
| **首屏创建速度**           | ~9-15 秒                | **1.28 秒**  | **约快 8 倍 🎉** |
| **内存占用**               | ~2-4GB (浏览器可能崩溃) | **320 MB**   | **约节省 8 倍**  |
| **单元素拖拽帧率**         | 0-4 FPS                 | **60 FPS**   | **约流畅 15 倍** |

测试环境: 2K屏笔记本 / Chrome V143.0，数据仅供参考，实际表现取决于硬件性能。

[性能对比详情](https://www.leaferjs.com/#performance) | [性能基准测试](https://benchmark.leaferjs.com/leafer/)

## ⚡️ 核心能力

让复杂的图形开发变得简单，把更多时间留给产品与创意。

- **🌿 简单易用：** 类 DOM API、CSS 风格的属性设计、完善的 TypeScript 类型支持，降低学习成本，让图形开发像 Web 开发一样自然。
- **🚀 高性能渲染：** 局部布局、局部渲染、分层渲染与低内存设计，轻松应对大规模图形交互与编辑场景。
- **🎨 专业图形绘制：** 支持矢量图形、SVG 路径、自由绘画、多重填充与描边、渐变、内外阴影、滤镜、遮罩、裁剪及擦除，轻松实现丰富的视觉效果。
- **🧠 统一交互系统：** 支持事件捕获、冒泡与穿透、像素级命中检测、拖拽、光标、平移、缩放及旋转手势，无需重复实现复杂的交互逻辑。
- **🛠️ 专业图形编辑：** 提供现成的图形编辑器，支持多选、框选、移动、缩放、旋转、倾斜、编组、锁定、层级管理、文字编辑及自定义编辑工具。
- **🖼️ 无限画布：** 支持视口平移与缩放、视图聚焦、滚动条、固定大小与线宽、元素连线，快速构建无限画布、流程图与节点工作流。
- **📐 现代 UI 布局：** 支持类似 Flex 的自动布局、边缘布局、锚点布局、容器嵌套及文本排版，轻松构建复杂的 Canvas UI。
- **🎬 动画与状态：** 支持 CSS 风格的交互状态与过渡效果、关键帧动画、路径动画、精灵动画及自定义状态，让动态交互更简单。
- **🌍 跨平台运行：** 统一核心 API，支持 Web、Web Worker、Node.js、微信小程序，覆盖前端交互、后台线程渲染及服务端内容生成。
- **🧩 灵活扩展：** 模块化架构、可插拔的底层渲染设计，支持自定义元素、插件及编辑工具，按需组合功能，持续扩展产品能力。

支持 JSON、SVG 导入导出、高清图片导出，并提供丰富的官方与社区插件。

[功能列表详情](https://www.leaferjs.com/#different) | [在线体验](https://www.leaferjs.com/examples/)

## 🛠️ 快速上手

```sh
npm install leafer-ui

# 需使用插件时，推荐同时安装跨平台核心包，防止出现更新版本不同步问题
npm install leafer-ui @leafer-ui/core @leafer-ui/draw
```

```ts
import { Leafer, Rect } from 'leafer-ui'

// 创建一个自适应窗口的交互应用
const leafer = new Leafer({ view: window })

// 创建一个可以被拖拽的矩形
const rect = new Rect({
  x: 100,
  y: 100,
  width: 200,
  height: 200,
  fill: '#32cd79',
  draggable: true,
})

leafer.add(rect)
```

[在线运行示例](https://www.leaferjs.com/examples/#official%2Fstart%2Fcreate.ts) | [图形编辑示例](https://www.leaferjs.com/examples/#official%2Fplugin%2Feditor%2Fframe%2Ftransparent.ts)

## 🧐 为什么选择LeaferJS？

在 Web 图形开发中，开发者常面临“性能与易用性”的选型困境。

**LeaferJS 致力于终结这种权衡。** 它从底层重构，不仅在性能上挑战 Web 渲染和交互的物理极限，更在开发体验上追求极致的简单。它是为了解决“大规模、高密度、海量图层”的生产力工具而诞生的标准化引擎。

## 🏗️ 为什么是 AI 时代的无限画布引擎？

在 AI 生成内容爆发的今天，图形引擎的挑战已从 **“如何画出来”** 转变为 **“如何编排与精修”**：

- **⚡ 极致承载力：** 突破极限，百万交互图层依然保持丝滑响应，完美承载 AI 生成的海量碎片。
- **🤖 语义化编辑：** 结构化场景树让 AI 能像操作 DOM 一样操控图形，构建真正的 AI 协同工作流。
- **🛠️ 原生编辑器：** 内置 Editor 插件，让AI 生成的内容一键获得精准旋转、缩放、多选等工业级编辑能力。

[Skills](https://www.leaferjs.com/ai/#start) | [MCP](https://context7.com/leaferjs/ai-docs?tab=skills) | [Ask AI](https://context7.com/leaferjs/ai-docs?tab=chat)

## 💼 企业级支持

从“一个引擎”到“一个成熟产品”之间存在巨大的研发鸿沟。为了支持开源引擎的长久维护，并协助企业跨越复杂场景的开发瓶颈，我们构建了透明且健康的生态：

- **LeaferJS 永久开源 (MIT)：** 核心功能和基础插件始终保持开源与自由，能够满足绝大多数项目需求，让开发者拥有安全、可控、可持续的技术选择，无需担心核心能力受到商业限制。
- **[PxGrow](https://www.pxgrow.com/) 提供可选商业插件：** 专注于解决**工业级应用**中的复杂业务难题，包括专业设计编辑器套件与特殊场景下的高性能解决方案，帮助企业节省数月甚至数年的研发投入。
- **良性循环与长期主义：** 开发者因开源受益，企业因商业能力提效，而商业支持又持续推动 LeaferJS 的发展与创新，形成开放、透明、可持续的发展循环。

## 📦 项目架构

LeaferJS 采用多仓库、模块化架构，核心逻辑、UI 表现及扩展能力相互解耦。

| 仓库名称      | 功能描述                     | 开源地址                                        |
| :------------ | :--------------------------- | :---------------------------------------------- |
| **LeaferJS**  | 主集成仓库，支持直接运行代码 | [GitHub](https://github.com/leaferjs/LeaferJS)  |
| **leafer**    | 引擎核心仓库                 | [GitHub](https://github.com/leaferjs/leafer)    |
| **leafer-ui** | UI 表现层仓库                | [GitHub](https://github.com/leaferjs/leafer-ui) |
| **leafer-in** | 官方插件仓库                 | [GitHub](https://github.com/leaferjs/leafer-in) |
| **leafer-x**  | 社区插件提交/展示仓库        | [GitHub](https://github.com/leaferjs/leafer-x)  |
| **test**      | 自动化测试仓库               | [GitHub](https://github.com/leaferjs/test)      |
| **code**      | 示例代码仓库                 | [GitHub](https://github.com/leaferjs/code)      |
| **docs**      | 在线文档仓库                 | [GitHub](https://github.com/leaferjs/docs)      |
| **leafer-ai** | Skills 仓库                  | [GitHub](https://github.com/leaferjs/leafer-ai) |

[了解 LeaferJS 的技术架构](https://www.leaferjs.com/ui/blog/2026-12-10.html)

## 🌟 五年打磨，初心不变

LeaferJS [始于 2021 年](https://www.leaferjs.com/ui/blog/2023-06-28.html)，是一款历经五年持续研发与打磨的原创开源图形引擎。我们致力于把“图形系统底座”这件事标准化，让开发者专注产品创意，而非底层实现。

**如果你支持原创，请为我们点亮一颗 Star！**

<div style="display:flex; gap: 12px">
<a target="_blank" href="https://github.com/leaferjs/leafer-ui" aria-label="github"  rel="noopener">
  <img width="120" title="github" src="https://img.shields.io/github/stars/leaferjs/leafer-ui?style=social" />
</a>
</div>

- 🌟 **Star 仓库：** 你的认可对我们至关重要。
- 🐞 **提交反馈：** 每一个 Issue 都是我们进步的机会。
- 🤝 **加入社区：** 与社区开发者共同探索 Web 图形技术的极限。

## 最新博客

- [【线下分享】一个人创业五年，从开源到服务大厂](https://www.leaferjs.com/ui/blog/2026-12-15.html)

- [LeaferJS 架构揭秘：一款专业图形引擎是如何设计出来的？](https://www.leaferjs.com/ui/blog/2026-12-10.html)

- [LeaferJS 五年打磨，已成熟稳定，有 WorkBuddy 即可创作](https://www.leaferjs.com/ui/blog/2026-12-04.html)

- [LeaferJS WebGPU 提案：挑战千万级图形实时渲染与编辑！](https://www.leaferjs.com/ui/blog/2026-12-02.html)

[更多博客](https://www.leaferjs.com/#blog)

## 参与贡献

当你使用 LeaferJS 时, 你就已成为了 这个充满活力的大家庭 的一员，踏入这座建设中的“技术城堡”。只有通过每位成员的热情参与与贡献，这座城堡才能逐步走向完善。

[社区行为准则](https://github.com/leaferjs/leafer-ui/blob/main/contributor/CODE_OF_CONDUCT.md)

[代码提交规范](https://github.com/leaferjs/leafer-ui/blob/main/contributor/COMMIT_CONVENTION.md)

[提问的智慧](https://github.com/ryanhanwu/How-To-Ask-Questions-The-Smart-Way/blob/main/README-zh_CN.md#%E6%8F%90%E9%97%AE%E7%9A%84%E6%99%BA%E6%85%A7)

## 致谢贡献者

[每一位参与开源森林的创作者](https://www.leafer.pro/#creator)

[每一位贡献代码的社区成员](https://github.com/leaferjs/leafer-ui/graphs/contributors)

[早期参与生态的社区成员](https://www.leaferjs.com/ui/contribute/)

## 致谢赞助商

[每一位参与赞助过我们的用户](https://www.leaferjs.com/#footer-sponsor)

## License

MIT 开源许可协议，可以免费使用，且能用于商业场景。

Copyright © 2023-present Chao (Leafer) Wan
