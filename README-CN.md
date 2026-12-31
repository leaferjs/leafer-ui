<div align="right">

[English](./README.md) | 中文

</div>

<br/>

<p align="center">
  <a href="https://www.leaferjs.com" target="_blank">
    <img src="https://www.leaferjs.com/image/watercolor-logo.jpg?d=122810" width=700 alt="LeaferJS" />
  </a>
</p>

<div align="center">

[![GitHub Stars](https://img.shields.io/github/stars/leaferjs/leafer-ui?style=flat-square&label=Stars&color=ffd700)](https://github.com/leaferjs/leafer-ui/stargazers)
[![NPM Downloads](https://img.shields.io/npm/dm/@leafer-ui/draw?style=flat-square&color=32cd79)](https://www.npmjs.com/package/@leafer-ui/draw)
[![GitHub Release](https://img.shields.io/github/v/release/leaferjs/leafer-ui)](https://github.com/leaferjs/leafer-ui/releases)
[![GitHub License](https://img.shields.io/github/license/leaferjs/leafer-ui)](https://github.com/leaferjs/leafer-ui/blob/main/LICENSE)

[![公众号](https://img.shields.io/badge/公众号--white?logo=wechat&style=social)](https://www.leaferjs.com/image/qrcode/px-gz.jpg)
[![掘金](https://img.shields.io/badge/掘金--white?logo=juejin&style=social)](https://juejin.cn/user/3855343934245437)
[![知乎](https://img.shields.io/badge/知乎--white?logo=zhihu&style=social)](https://www.zhihu.com/people/leafer.js)
[![Bilibili](https://img.shields.io/badge/Bilibili--white?logo=bilibili&style=social)](https://space.bilibili.com/1505449608)
[![小红书](https://img.shields.io/badge/小红书--white?logo=xiaohongshu&style=social)](https://www.xiaohongshu.com/user/profile/6328f757000000002303de4b)
[![视频号](https://img.shields.io/badge/视频号--white?logo=wechat&logoColor=FA9D3B&style=social)](https://www.leaferjs.com/image/qrcode/video.jpg)
[![抖音](https://img.shields.io/badge/抖音--white?logo=tiktok&style=social)](https://www.douyin.com/user/MS4wLjABAAAAN70tOiy98sD-q3tcfeaElbPTHnbgw42g8U6JuNXzMQA)

</div>

<div align="center">

[LeaferJS 官网](https://www.leaferjs.com) | [Leafer 森林](https://www.leafer.pro) | [文档](https://www.leaferjs.com/ui/guide/) | [示例](https://www.leaferjs.com/examples/) | [博客](https://www.leaferjs.com/#blog) | [Skills](https://github.com/leaferjs/leafer-ai) | [MCP](https://context7.com/leaferjs/ai-docs?tab=skills) | [Ask AI](https://context7.com/leaferjs/ai-docs?tab=chat)

</div>

<div align="center">

<b>好用的 Canvas 引擎 - 轻松构建可交互、可编辑的图形应用</b>

</div>

<div align="center">

免费开源可商用 · 5 年+ 持续研发 · 数十万开发者使用 · 百万级图形交互

</div>

<br/>

# LeaferJS

LeaferJS（简称 Leafer）是一款免费开源、高性能、好用的 Canvas 引擎，可瞬间创建百万级图形，轻松构建可交互、可编辑的图形应用。适用于 AI 无限画布、AI 设计工具、AI 视频创作（短剧、漫剧）、图形编辑、小游戏、互动应用、工业可视化等场景。

[借助 AI Skills，人人皆可创造](https://www.leaferjs.com/ai/)

[LeaferJS 五年打磨，已成熟稳定，](https://www.leaferjs.com/ui/blog/2026-12-04.html) 下一阶段将重点发力推广与应用场景拓展，欢迎大家一起参与。

## 📽️ 百万级图形交互与编辑（视频）

👉 在浏览器里 “跑得动 100 万个图形” 的 Canvas 引擎  
👉 可以做 “Figma 级编辑器” 的 Canvas 内核

<p align="center">
  <a href="https://www.bilibili.com/video/BV1E56vBwEiB" target="_blank">
    <img src="https://www.leaferjs.com/image/video/leaferjs.jpg?d=1126" alt="LeaferJS 视频介绍" />
  </a>
</p>
<p align="center">
<b>极致性能 · 极低内存 · 类 DOM API · 图形编辑 · 跨平台 · 零依赖 · 轻量核心 (70KB min+gzip)</b>
</p>

## 🪄 AI 时代的无限画布引擎

轻松开发类似 Lovart、LibTV、TapNow 等无限画布创意产品。

<p align="center">
  <a href="https://www.bilibili.com/video/BV1E56vBwEiB" target="_blank">
    <img src="https://www.leaferjs.com/svg/leaferjs.svg?d=1212" alt="LeaferJS 发展路线" />
  </a>
</p>

Leafer 致力于打造前沿的 2D 和未来的 3D 引擎技术，希望创造一套简洁、开放、现代化的 UI 绘图标准，让开发者能够快速地构建 AI 时代的网页、应用、设计、画布、游戏和动画等可视化工具。我们希望激发更多创新技术与应用的诞生，让每个人都能借助 AI，创造出符合自身需求的专业软件。

## 🛠️ 快速上手

```sh
npm install leafer-ui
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

[在线运行示例](https://www.leaferjs.com/examples/#official%2Fstart%2Fcreate.ts) | [图形编辑示例](https://www.leaferjs.com/examples/#official%2Fplugin%2Feditor%2Fframe%2Ftransparent.ts) | [开发文档](https://www.leaferjs.com/ui/guide/)

## 🎨 应用场景

LeaferJS 提供高性能、易扩展的图形交互与编辑能力，适用于多种应用场景：

- 🤖 **AI 场景：** AI 视频创作画布（短剧、漫剧）、AI 无限画布、AI 设计工具、生成式 UI 交互。
- 🛠️ **生产力工具：** 图形编辑器、在线设计平台（Figma/Canva 类）、电子白板、低代码引擎。
- 📊 **工业可视化：** 万级节点电力组态、流程图、资产监控、大规模拓扑图。
- 🎬 **数字内容生成：** 批量生成图片/海报、短视频帧渲染（Node.js 端）、互动 H5。
- 🎮 **互动应用：** 轻量小游戏、品牌互动应用、高频交互数据大屏。

[更多产品应用场景](https://www.leaferjs.com/use-cases/)

## 🔥 性能表现（图形交互与编辑）

LeaferJS 将 Web 百万级图形交互与编辑的性能上限提升了约一个数量级。

<p align="center">
  <a href="https://www.leaferjs.com/#performance" target="_blank">
    <img src="https://www.leaferjs.com/image/performance.jpg?d=1222" alt="LeaferJS 性能对比" />
  </a>
</p>

仅需 **1.28 秒** 即可创建 **100 万个可交互矩形**，内存占用仅 **320 MB**，并保持 **60 FPS** 的单元素拖拽体验。

### 100 万个可交互矩形性能对比数据

| 框架 / 技术     | 创建耗时 ↓ |  内存占用 ↓ | 单元素拖拽帧率 ↑ |
| :-------------- | ---------: | ----------: | ---------------: |
| **🌿 LeaferJS** | **1.28 s** | **0.32 GB** |       **60 FPS** |
| SVG             |     5.83 s |     2.67 GB |            4 FPS |
| HTML            |     9.45 s |     2.24 GB |            1 FPS |
| PixiJS          |     9.91 s |     3.17 GB |            1 FPS |
| Konva.js        |    15.93 s |     4.46 GB |            0 FPS |
| Fabric.js       |    41.33 s |     8.17 GB |            0 FPS |

测试环境: 2K 屏笔记本 / Chrome 143.0，数据仅供参考，实际表现取决于硬件性能。

[完整性能对比](https://www.leaferjs.com/#performance) | [性能基准测试](https://benchmark.leaferjs.com/leafer/) | [LeaferJS WebGPU 提案：挑战千万级图形实时渲染与编辑！](https://www.leaferjs.com/ui/blog/2026-12-02.html)

## ⚡ 核心能力

LeaferJS 通过核心引擎与丰富的插件生态，提供完整的图形绘制、交互与编辑能力，让复杂的图形开发变得简单，把更多时间留给产品与创意。

- **🌿 简单易用：** 类 DOM API、CSS 风格的属性设计、完善的 TypeScript 类型支持，像 Web 开发一样自然。
- **🚀 高性能渲染：** 局部布局、局部渲染、分层渲染、低内存设计，支持百万级图形交互与编辑。
- **🖼️ 无限画布：** 视口平移与缩放、视图聚焦、滚动条、固定大小与线宽、连线，快速构建无限画布与节点工作流。
- **🛠️ 图形编辑：** 多选、框选、移动、缩放、旋转、倾斜、编组、锁定、层级管理、文字编辑及自定义编辑工具。
- **🎨 图形绘制：** 矢量图形、SVG 路径、自由绘画、多重填充与描边、渐变、内外阴影、滤镜、遮罩、裁剪及擦除。
- **🧠 统一交互系统：** 事件捕获、冒泡与穿透、像素级命中检测、拖拽、光标、平移、缩放及旋转手势。
- **📐 现代 UI 布局：** 类 Flex 自动布局、边缘布局、锚点布局、容器嵌套及文本排版。
- **🎬 动画与状态：** CSS 风格的交互状态、过渡动画、关键帧动画、路径动画、精灵动画及自定义状态。
- **📄 数据与格式转换：** 结构化 JSON 数据、JSON 与 SVG 导入导出、多倍高清图片导出。
- **🌍 跨平台运行：** 统一核心 API，支持 Web、Web Worker、Node.js、微信小程序。
- **🧩 灵活扩展：** 模块化架构、可插拔的底层渲染设计、自定义元素、插件及编辑工具，丰富的官方与社区插件。

[完整功能列表](https://www.leaferjs.com/#different) | [在线体验示例](https://www.leaferjs.com/examples/)

## 🤖 借助 AI，人人皆可创造

LeaferJS 简洁易用的 API、结构化的图形数据与完善的图形编辑能力，让 AI 能够轻松创建、理解和编辑图形应用。

- **🚀 高性能画布：** 高效承载 AI 生成的大量图形内容。
- **🧩 结构化图形：** 让 AI 像操作 DOM 一样创建和编辑图形。
- **🛠️ 专业编辑能力：** 让 AI 生成的内容能够继续交互、编辑与精修。
- **✨ AI 开发支持：** 提供 Skills、MCP 及 AI 文档问答，帮助 AI 更准确地理解和使用 LeaferJS。

无论你是专业开发者，还是不懂编程的创作者，都可以借助 AI 与 LeaferJS，将自己的创意变成真正可用的产品。

[AI 开发指南](https://www.leaferjs.com/ai/) | [Skills](https://github.com/leaferjs/leafer-ai) | [MCP](https://context7.com/leaferjs/ai-docs?tab=skills) | [Ask AI](https://context7.com/leaferjs/ai-docs?tab=chat)

## 🌈 产品案例

下面是 [Leafer 森林](https://www.leafer.pro) 中社区创作者分享的部分作品，其中不少是借助 AI 开发出来的：

<p align="center">
  <a href="https://www.leafer.pro" target="_blank">
    <img src="https://www.leaferjs.com/ui/image/blog/20261204/3.jpg?d=122216" alt="Leafer 森林 · 社区作品" />
  </a>

  <a href="https://www.leafer.pro" target="_blank">
    <img src="https://www.leaferjs.com/ui/image/blog/20261204/4.jpg?d=1222" alt="Leafer 森林 · 社区作品" />
  </a>
</p>

Leafer 不仅能用来实现一些有趣的创意，也能支撑更复杂、更专业的 [软件产品](https://www.leaferjs.com/#excellent-product)：

<p align="center">
  <a href="https://www.leaferjs.com/#excellent-product" target="_blank">
    <img src="https://www.leaferjs.com/ui/image/blog/20261204/2.jpg?d=1222" alt="LeaferJS · 专业软件产品案例" />
  </a>
</p>

我们希望让每一个基于 LeaferJS 创造的作品都有机会被更多人看见，欢迎提交你的作品，一起丰富这片开源森林。

[探索 Leafer 森林](https://www.leafer.pro) | [提交作品](https://www.leafer.pro/author/apply/)

## 📦 项目架构

LeaferJS 采用多场景、跨平台、模块化的架构设计，将核心引擎、UI 表现、场景能力与平台实现相互解耦，支持按需组合与灵活扩展。

### 多场景架构

基于统一的核心引擎，针对不同应用场景提供不同的能力组合，让开发者能够轻松构建各类图形应用，也可以通过插件组合构建自己的场景。

| 场景包                                                         | 功能定位           | 典型应用场景                        |
| :------------------------------------------------------------- | :----------------- | :---------------------------------- |
| **[leafer-draw](https://github.com/leaferjs/leafer-draw)**     | 轻量级图形绘制     | 海报、插图、图表、动画播放          |
| **[leafer-ui](https://github.com/leaferjs/leafer-ui)**         | 图形绘制与交互     | 互动应用、工业可视化、可视化 UI     |
| **[leafer-editor](https://github.com/leaferjs/leafer-editor)** | 专业图形交互与编辑 | AI 无限画布、设计工具、白板、流程图 |
| **[leafer-game](https://github.com/leaferjs/leafer-game)**     | 游戏与动画交互     | 小游戏、互动娱乐、创意动画          |

### 多仓库架构

LeaferJS 采用多仓库协同开发模式，各模块职责清晰，便于独立研发、测试、维护与扩展。

| 仓库名称                                               | 功能描述                                       |
| :----------------------------------------------------- | :--------------------------------------------- |
| **[LeaferJS](https://github.com/leaferjs/LeaferJS)**   | 主集成仓库，支持本地开发、运行示例与自定义打包 |
| **[leafer](https://github.com/leaferjs/leafer)**       | 引擎核心仓库，提供底层图形引擎能力             |
| **[leafer-ui](https://github.com/leaferjs/leafer-ui)** | UI 表现层仓库，提供图形绘制与交互能力          |
| **[leafer-in](https://github.com/leaferjs/leafer-in)** | 官方插件仓库，提供丰富的扩展能力               |
| **[leafer-x](https://github.com/leaferjs/leafer-x)**   | 社区插件提交与展示仓库                         |
| **[test](https://github.com/leaferjs/test)**           | 自动化测试仓库                                 |
| **[code](https://github.com/leaferjs/code)**           | 示例代码仓库                                   |
| **[docs](https://github.com/leaferjs/docs)**           | 在线文档仓库                                   |
| **[leafer-ai](https://github.com/leaferjs/leafer-ai)** | AI Skills 仓库                                 |

[了解 LeaferJS 的技术架构](https://www.leaferjs.com/ui/blog/2026-12-10.html)

## 🌟 始于热爱，持续生长

**一个没有向困境低头的人，用热爱创造了 LeaferJS。**

LeaferJS [始于 2021 年](https://www.leaferjs.com/ui/blog/2023-06-28.html)，是一款历经五年多持续研发与打磨的原创开源图形引擎。我们致力于推动图形系统底座的标准化，让开发者专注于产品与创意，而非底层实现。

**一路走来的故事：**

- [【线下分享】一个人创业五年，从开源到服务大厂](https://www.leaferjs.com/ui/blog/2026-12-15.html)
- [【线下分享】一个人创业，我的付费客户是怎么来的？](https://www.leaferjs.com/ui/blog/2026-11-24.html)
- [5 年开源，创造 2000 万价值，我却负债 80 万](https://www.leaferjs.com/ui/blog/2026-03-26.html)
- [【像素生长】一个人，五年坚持，从开源到盈利](https://www.leaferjs.com/ui/blog/2025-10-31.html)
- [♫ 绝境中盛开，一位独立开发者的故事](https://www.leaferjs.com/ui/blog/2024-04-08.html)

每一份认可、反馈与参与，都是 LeaferJS 持续生长的力量。

- 🌟 **Star 仓库：** 让更多开发者发现 LeaferJS。
- 🐞 **提交反馈：** 每一个 Issue 都是我们进步的机会。
- 🤝 **[加入社区](https://www.leaferjs.com/#contact)：** 与社区开发者共同探索 Web 图形技术。

**如果你喜欢 LeaferJS，请为我们点亮一颗 Star！**

<div>
<a target="_blank" href="https://github.com/leaferjs/leafer-ui" aria-label="github"  rel="noopener">
  <img width="120" title="github" src="https://img.shields.io/github/stars/leaferjs/leafer-ui?style=social" />
</a>
</div>

## 💼 企业级支持

我们希望让每一位开发者都能自由地使用优秀的图形技术，同时帮助有更高需求的企业快速构建专业级图形产品。

- **LeaferJS 永久开源（MIT）：** 核心引擎与开源插件始终保持免费开源、可商用，不限制个人或企业的使用规模，可独立用于构建完整的图形应用，让开发者拥有安全、可控、可持续的技术选择。
- **[PxGrow SDK](https://www.pxgrow.com/) 提供可选商业扩展：** 专注于解决企业级图形应用中的复杂业务难题，包括专业图形编辑套件与特殊场景下的高性能解决方案，帮助企业降低研发成本与技术风险，加速产品研发。

**LeaferJS 的使用不依赖任何商业插件，开发者可以根据实际业务需求自由选择。**

每一份对 PxGrow 的支持，都在推动 LeaferJS 开源生态的持续发展，让更多人受益于优秀的图形技术。

## 📬 联系我们

欢迎与我们交流技术、分享创意，一起探索图形技术的更多可能。

- **技术交流：** [加入社区](https://www.leaferjs.com/#contact)
- **问题反馈：** [GitHub Issues](https://github.com/leaferjs/leafer-ui/issues)
- **作品分享：** [Leafer 森林](https://www.leafer.pro)
- **联系邮箱：** [leaferjs@163.com](mailto:leaferjs@163.com)

## 📝 最新博客

- [LeaferJS 架构揭秘：一款专业图形引擎是如何设计出来的？](https://www.leaferjs.com/ui/blog/2026-12-10.html)
- [LeaferJS 五年打磨，已成熟稳定，有 WorkBuddy 即可创作](https://www.leaferjs.com/ui/blog/2026-12-04.html)
- [LeaferJS WebGPU 提案：挑战千万级图形实时渲染与编辑！](https://www.leaferjs.com/ui/blog/2026-12-02.html)
- [更多博客](https://www.leaferjs.com/#blog)

## 🤝 参与贡献

从你开始使用 LeaferJS 的那一刻起，你就已经是这片开源森林的一员。

无论是分享作品、反馈问题，还是贡献代码，每一份参与都在让 LeaferJS 变得更好。期待我们一起建设这片开源森林，让它不断生长。

- [提交你的作品](https://www.leafer.pro/author/apply/)
- [代码提交规范](https://github.com/leaferjs/leafer-ui/blob/main/contributor/COMMIT_CONVENTION.md)
- [社区行为准则](https://github.com/leaferjs/leafer-ui/blob/main/contributor/CODE_OF_CONDUCT.md)

## ❤️ 致谢

感谢每一位参与 LeaferJS 开源生态建设的朋友，是你们让这片开源森林不断生长。

- [每一位参与开源森林的创作者](https://www.leafer.pro/#creator)
- [每一位支持过我们的赞助者](https://www.leaferjs.com/#footer-sponsor)
- [每一位贡献代码的社区成员](https://github.com/leaferjs/leafer-ui/graphs/contributors)
- [早期参与生态的社区成员](https://www.leaferjs.com/ui/contribute/)

## 📄 License

MIT 开源许可协议，可以免费使用，且能用于商业场景。

Copyright © 2023-present Chao (Leafer) Wan
