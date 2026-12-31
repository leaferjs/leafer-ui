<div align="right">

English | [中文](./README-CN.md)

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

[![X](https://img.shields.io/badge/LeaferJS--white?logo=x&style=social)](https://x.com/LeaferJS)
[![YouTube](https://img.shields.io/badge/YouTube--white?logo=youtube&style=social)](https://www.youtube.com/@leaferjs)
[![Discord](https://img.shields.io/badge/Discord--white?logo=discord&style=social)](https://discord.gg/Tb6kjH5Eng)
[![Reddit](https://img.shields.io/badge/Reddit--white?logo=reddit&style=social)](https://www.reddit.com/user/leaferjs/)
[![DEV Community](https://img.shields.io/badge/DEV--white?logo=devdotto&style=social)](https://dev.to/leaferjs)

</div>

<div align="center">

[LeaferJS Website](https://www.leaferjs.com) | [Leafer Forest](https://www.leafer.pro) | [Docs](https://www.leaferjs.com/ui/guide/) | [Examples](https://www.leaferjs.com/examples/) | [Blog](https://www.leaferjs.com/#blog) | [Skills](https://github.com/leaferjs/leafer-ai) | [MCP](https://context7.com/leaferjs/ai-docs?tab=skills) | [Ask AI](https://context7.com/leaferjs/ai-docs?tab=chat)

</div>

<div align="center">

<b>An easy-to-use Canvas engine for building interactive and editable graphics applications</b>

</div>

<div align="center">

Free & Open Source · 5+ Years of R&D · Hundreds of Thousands of Developers · 1M Interactive Objects

</div>

<br/>

# LeaferJS

LeaferJS (Leafer for short) is a free, open-source, high-performance, easy-to-use Canvas engine that creates millions of graphical objects in seconds, making it easy to build interactive, editable graphics applications. It is designed for AI infinite canvases, AI design tools, AI video creation (short-form dramas and animated comics), graphics editing, casual games, interactive applications, industrial visualization, and more.

[With AI Skills, anyone can create](https://www.leaferjs.com/ai/)

[After five years of development and refinement, LeaferJS is now mature and stable.](https://www.leaferjs.com/ui/blog/2026-12-04.html) Our next focus is on growing adoption and expanding use cases. We welcome everyone to be part of this journey.

## 📽️ Million-Object Interaction and Editing (Video)

👉 A Canvas engine that can handle **1 million graphical objects** in the browser  
👉 A Canvas foundation for building **Figma-class editors**

▶ [YouTube (English)](https://www.youtube.com/watch?v=bJ6fHMQdATs) · [Bilibili (Chinese)](https://www.bilibili.com/video/BV1E56vBwEiB)

<p align="center">
  <a href="https://www.bilibili.com/video/BV1E56vBwEiB" target="_blank">
    <img src="https://www.leaferjs.com/image/video/leaferjs-en.jpg" alt="LeaferJS video introduction" />
  </a>
</p>
<p align="center">
<b>Exceptional performance · Ultra-low memory usage · DOM-like API · Graphics editing · Cross-platform · Zero dependencies · Lightweight core (70 KB min+gzip)</b>
</p>

## 🪄 The Infinite Canvas Engine for the AI Era

Easily build creative infinite canvas products like Lovart, LibTV, and TapNow.

<p align="center">
  <a href="https://www.bilibili.com/video/BV1E56vBwEiB" target="_blank">
    <img src="https://www.leaferjs.com/svg/leaferjs-en.svg?d=1223" alt="LeaferJS roadmap" />
  </a>
</p>

Leafer is dedicated to advancing 2D engine technology and building toward a 3D future. Our vision is to create a simple, open, modern standard for UI graphics, enabling developers to rapidly build visual tools for the AI era, from websites and applications to design tools, canvases, games, and animations. We hope to inspire new technologies and applications, empowering everyone to use AI to create professional software tailored to their own needs.

## 🛠️ Quick Start

```sh
npm install leafer-ui
```

```ts
import { Leafer, Rect } from 'leafer-ui'

// Create an interactive application that adapts to the window size
const leafer = new Leafer({ view: window })

// Create a draggable rectangle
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

[Run the example online](https://www.leaferjs.com/examples/#official%2Fstart%2Fcreate.ts) | [Graphics editing example](https://www.leaferjs.com/examples/#official%2Fplugin%2Feditor%2Fframe%2Ftransparent.ts) | [Documentation](https://www.leaferjs.com/ui/guide/)

## 🎨 Use Cases

LeaferJS provides high-performance, extensible graphics interaction and editing capabilities for a wide range of applications:

- 🤖 **AI applications:** AI video creation canvases (short-form dramas and animated comics), AI infinite canvases, AI design tools, and interactive generative UIs.
- 🛠️ **Productivity tools:** Graphics editors, online design platforms (like Figma and Canva), whiteboards, and low-code engines.
- 📊 **Industrial visualization:** Power system visualization with tens of thousands of nodes, flowcharts, asset monitoring, and large-scale topology diagrams.
- 🎬 **Digital content generation:** Batch image and poster generation, video frame rendering in Node.js, and interactive HTML5 experiences.
- 🎮 **Interactive applications:** Casual games, interactive brand experiences, and highly interactive large-screen data dashboards.

[More product application scenarios](https://www.leaferjs.com/use-cases/)

## 🔥 Performance (Graphics Interaction and Editing)

LeaferJS raises the performance ceiling for million-object graphics interaction and editing on the web by roughly an order of magnitude.

<p align="center">
  <a href="https://www.leaferjs.com/#performance" target="_blank">
    <img src="https://www.leaferjs.com/image/performance.jpg?d=1222" alt="LeaferJS performance comparison" />
  </a>
</p>

Create **1 million interactive rectangles** in just **1.28 seconds**, using only **320 MB** of memory, while maintaining **60 FPS** when dragging an individual object.

### Benchmark: 1 Million Interactive Rectangles

| Framework / Technology | Creation Time ↓ | Memory Usage ↓ | Single-Object Drag FPS ↑ |
| :--------------------- | --------------: | -------------: | -----------------------: |
| **🌿 LeaferJS**        |      **1.28 s** |    **0.32 GB** |               **60 FPS** |
| SVG                    |          5.83 s |        2.67 GB |                    4 FPS |
| HTML                   |          9.45 s |        2.24 GB |                    1 FPS |
| PixiJS                 |          9.91 s |        3.17 GB |                    1 FPS |
| Konva.js               |         15.93 s |        4.46 GB |                    0 FPS |
| Fabric.js              |         41.33 s |        8.17 GB |                    0 FPS |

Test environment: laptop with a 2K display / Chrome 143.0. Results are for reference only; actual performance depends on hardware.

[Full performance comparison](https://www.leaferjs.com/#performance) | [Run the benchmark](https://benchmark.leaferjs.com/leafer/) | [LeaferJS WebGPU Proposal: Toward Real-Time Rendering and Editing of 10 Million Objects!](https://www.leaferjs.com/ui/blog/2026-12-02.html)

## ⚡ Core Features

With its core engine and rich plugin ecosystem, LeaferJS provides a complete set of graphics rendering, interaction, and editing capabilities. It simplifies complex graphics development, giving you more time to focus on your product and creative ideas.

- **🌿 Easy to use:** DOM-like APIs, CSS-style properties, and comprehensive TypeScript support make graphics development feel as natural as web development.
- **🚀 High-performance rendering:** Incremental layout and rendering, layered rendering, and a low-memory architecture support million-object interaction and editing.
- **🖼️ Infinite canvas:** Viewport panning and zooming, view focusing, scrollbars, fixed-size objects and stroke widths, and connectors for building infinite canvases and node-based workflows.
- **🛠️ Graphics editing:** Multi-selection, marquee selection, moving, scaling, rotating, skewing, grouping, locking, layer management, text editing, and custom editing tools.
- **🎨 Graphics drawing:** Vector shapes, SVG paths, freehand drawing, multiple fills and strokes, gradients, inner and outer shadows, filters, masking, clipping, and erasing.
- **🧠 Unified interaction system:** Event capturing, bubbling and pass-through, pixel-perfect hit testing, drag and drop, cursors, and pan, zoom, and rotation gestures.
- **📐 Modern UI layout:** Flexbox-like automatic layout, edge-based layout, anchor-based layout, nested containers, and text layout.
- **🎬 Animation and states:** CSS-style interaction states, transitions, keyframe animations, path animations, sprite animations, and custom states.
- **📄 Data and format conversion:** Structured JSON data, JSON and SVG import/export, and high-resolution image export at multiple pixel ratios.
- **🌍 Cross-platform:** A unified core API for the Web, Web Workers, Node.js, and WeChat Mini Programs.
- **🧩 Flexible extensibility:** Modular architecture, pluggable rendering backends, custom elements, plugins, editing tools, and a rich ecosystem of official and community plugins.

[Full feature list](https://www.leaferjs.com/#different) | [Try the live examples](https://www.leaferjs.com/examples/)

## 🤖 With AI, Anyone Can Create

LeaferJS combines an intuitive API, structured graphics data, and comprehensive editing capabilities, making it easy for AI to create, understand, and edit graphics applications.

- **🚀 High-performance canvas:** Efficiently handles large amounts of AI-generated graphical content.
- **🧩 Structured graphics:** Enables AI to create and edit graphics just as it would manipulate the DOM.
- **🛠️ Professional editing:** AI-generated content remains interactive, editable, and ready for further refinement.
- **✨ AI development support:** Skills, MCP, and AI-powered documentation Q&A help AI understand and use LeaferJS more accurately.

Whether you're a professional developer or a creator with no coding experience, AI and LeaferJS can help you turn your ideas into real, usable products.

[AI development guide](https://www.leaferjs.com/ai/) | [Skills](https://github.com/leaferjs/leafer-ai) | [MCP](https://context7.com/leaferjs/ai-docs?tab=skills) | [Ask AI](https://context7.com/leaferjs/ai-docs?tab=chat)

## 🌈 Showcase

Here are some projects shared by creators in [Leafer Forest](https://www.leafer.pro), many of which were built with the help of AI:

<p align="center">
  <a href="https://www.leafer.pro" target="_blank">
    <img src="https://www.leaferjs.com/ui/image/blog/20261204/3.jpg?d=122216" alt="Leafer Forest community projects" />
  </a>

  <a href="https://www.leafer.pro" target="_blank">
    <img src="https://www.leaferjs.com/ui/image/blog/20261204/4.jpg?d=1222" alt="Leafer Forest community projects" />
  </a>
</p>

Leafer is not just for bringing fun creative ideas to life. It also powers more complex, professional [software products](https://www.leaferjs.com/#excellent-product):

<p align="center">
  <a href="https://www.leaferjs.com/#excellent-product" target="_blank">
    <img src="https://www.leaferjs.com/ui/image/blog/20261204/2.jpg?d=1222" alt="Professional software built with LeaferJS" />
  </a>
</p>

We want every project built with LeaferJS to have a chance to be seen by more people. Share your work and help our open-source forest grow.

[Explore Leafer Forest](https://www.leafer.pro) | [Submit your project](https://www.leafer.pro/author/apply/)

## 📦 Project Architecture

LeaferJS uses a modular, cross-platform architecture designed for multiple use cases. It decouples the core engine, UI layer, application-specific capabilities, and platform implementations, allowing flexible composition and extension as needed.

### Application-Specific Packages

Built on a unified core engine, LeaferJS offers different combinations of capabilities for different use cases. Developers can easily build a wide range of graphics applications or assemble their own solutions using plugins.

| Package                                                        | Focus                                         | Typical Use Cases                                              |
| :------------------------------------------------------------- | :-------------------------------------------- | :------------------------------------------------------------- |
| **[leafer-draw](https://github.com/leaferjs/leafer-draw)**     | Lightweight graphics rendering                | Posters, illustrations, charts, animation playback             |
| **[leafer-ui](https://github.com/leaferjs/leafer-ui)**         | Graphics rendering and interaction            | Interactive applications, industrial visualization, visual UIs |
| **[leafer-editor](https://github.com/leaferjs/leafer-editor)** | Professional graphics interaction and editing | AI infinite canvases, design tools, whiteboards, flowcharts    |
| **[leafer-game](https://github.com/leaferjs/leafer-game)**     | Game and animation interaction                | Casual games, interactive entertainment, creative animations   |

### Multi-Repository Architecture

LeaferJS is developed across multiple repositories, each with clearly defined responsibilities for independent development, testing, maintenance, and extension.

| Repository                                             | Description                                                                            |
| :----------------------------------------------------- | :------------------------------------------------------------------------------------- |
| **[LeaferJS](https://github.com/leaferjs/LeaferJS)**   | Main integration repository for local development, running examples, and custom builds |
| **[leafer](https://github.com/leaferjs/leafer)**       | Core engine providing low-level graphics capabilities                                  |
| **[leafer-ui](https://github.com/leaferjs/leafer-ui)** | UI layer providing graphics rendering and interaction                                  |
| **[leafer-in](https://github.com/leaferjs/leafer-in)** | Official plugins for extended capabilities                                             |
| **[leafer-x](https://github.com/leaferjs/leafer-x)**   | Community plugin submissions and showcase                                              |
| **[test](https://github.com/leaferjs/test)**           | Automated tests                                                                        |
| **[code](https://github.com/leaferjs/code)**           | Example code                                                                           |
| **[docs](https://github.com/leaferjs/docs)**           | Online documentation                                                                   |
| **[leafer-ai](https://github.com/leaferjs/leafer-ai)** | AI Skills                                                                              |

[Explore the LeaferJS architecture](https://www.leaferjs.com/ui/blog/2026-12-10.html)

## 🌟 Born from Passion, Still Growing

**LeaferJS was built with passion by someone who refused to give up in the face of adversity.**

[Started in 2021](https://www.leaferjs.com/ui/blog/2023-06-28.html), LeaferJS is an original open-source graphics engine shaped by more than five years of continuous development and refinement. We are committed to standardizing the foundations of graphics systems so developers can focus on their products and ideas rather than low-level implementation details.

**Stories from the journey:**

- [Conference Talk: Five Years as a Solo Founder, from Open Source to Serving Major Enterprises](https://www.leaferjs.com/ui/blog/2026-12-15.html)
- [Conference Talk: How I Found Paying Customers as a Solo Founder](https://www.leaferjs.com/ui/blog/2026-11-24.html)
- [Five Years of Open Source: Creating ¥20 Million in Value While Falling ¥800,000 into Debt](https://www.leaferjs.com/ui/blog/2026-03-26.html)
- [PxGrow: One Person, Five Years of Persistence, from Open Source to Profitability](https://www.leaferjs.com/ui/blog/2025-10-31.html)
- [♫ Blooming Against All Odds: The Story of an Independent Developer](https://www.leaferjs.com/ui/blog/2024-04-08.html)

Every bit of support, feedback, and participation helps LeaferJS keep growing.

- 🌟 **Star the repository:** Help more developers discover LeaferJS.
- 🐞 **Share feedback:** Every issue is an opportunity to improve.
- 🤝 **[Join the community](https://www.leaferjs.com/#contact):** Explore web graphics technology alongside fellow developers.

**If you like LeaferJS, give us a star on GitHub!**

<div>
<a target="_blank" href="https://github.com/leaferjs/leafer-ui" aria-label="github"  rel="noopener">
  <img width="120" title="github" src="https://img.shields.io/github/stars/leaferjs/leafer-ui?style=social" />
</a>
</div>

## 💼 Enterprise Support

We want every developer to have free access to excellent graphics technology, while helping businesses with more demanding requirements build professional graphics products faster.

- **LeaferJS will always be open source (MIT):** The core engine and open-source plugins will remain free, open source, and available for commercial use, with no restrictions on the scale of individual or enterprise use. They can be used independently to build complete graphics applications, giving developers a secure, controllable, and sustainable technology choice.
- **[PxGrow SDK](https://www.pxgrow.com/) offers optional commercial extensions:** Designed to solve complex challenges in enterprise graphics applications, including professional graphics editing toolkits and high-performance solutions for specialized use cases. PxGrow helps businesses reduce development costs and technical risks while accelerating product development.

**LeaferJS does not depend on any commercial plugins. Developers are free to choose extensions based on their actual needs.**

Every bit of support for PxGrow helps sustain the growth of the LeaferJS open-source ecosystem, bringing excellent graphics technology to more people.

## 📬 Get in Touch

We welcome technical discussions, creative ideas, and opportunities to explore what's possible with graphics technology together.

- **Technical discussions:** [Join the community](https://www.leaferjs.com/#contact)
- **Bug reports and feedback:** [GitHub Issues](https://github.com/leaferjs/leafer-ui/issues)
- **Share your work:** [Leafer Forest](https://www.leafer.pro)
- **Email:** [leaferjs@163.com](mailto:leaferjs@163.com)

## 📝 Latest Blog Posts

- [Inside LeaferJS: How a Professional Graphics Engine Is Designed](https://www.leaferjs.com/ui/blog/2026-12-10.html)
- [LeaferJS: Five Years of Refinement, Mature and Stable — Start Creating with WorkBuddy](https://www.leaferjs.com/ui/blog/2026-12-04.html)
- [LeaferJS WebGPU Proposal: Toward Real-Time Rendering and Editing of 10 Million Objects!](https://www.leaferjs.com/ui/blog/2026-12-02.html)
- [More blog posts](https://www.leaferjs.com/#blog)

## 🤝 Contributing

The moment you start using LeaferJS, you become part of this open-source forest.

Whether you share a project, report an issue, or contribute code, every contribution makes LeaferJS better. We look forward to growing this open-source forest together.

- [Submit your project](https://www.leafer.pro/author/apply/)
- [Commit conventions](https://github.com/leaferjs/leafer-ui/blob/main/contributor/COMMIT_CONVENTION.md)
- [Code of conduct](https://github.com/leaferjs/leafer-ui/blob/main/contributor/CODE_OF_CONDUCT.md)

## ❤️ Acknowledgments

Thank you to everyone who has helped build the LeaferJS open-source ecosystem. You are the reason this forest keeps growing.

- [Every creator in Leafer Forest](https://www.leafer.pro/#creator)
- [Every sponsor who has supported us](https://www.leaferjs.com/#footer-sponsor)
- [Every community member who has contributed code](https://github.com/leaferjs/leafer-ui/graphs/contributors)
- [Early contributors to the ecosystem](https://www.leaferjs.com/ui/contribute/)

## 📄 License

Released under the MIT License. Free to use, including for commercial purposes.

Copyright © 2023-present Chao (Leafer) Wan
