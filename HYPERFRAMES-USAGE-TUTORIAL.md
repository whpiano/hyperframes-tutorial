# HyperFrames 使用教程

**Write HTML. Render Video. Built for AI Agents.**

HyperFrames 是一个开源视频渲染框架，让你通过编写 HTML 来创建、预览和渲染视频，支持 AI 代理驱动开发。

## 快速开始

### 方式 1: 使用 AI 编码代理（推荐）

```bash
npx skills add heygen-com/hyperframes
```

然后用自然语言描述你想要的视频，代理会自动生成 composition。

### 方式 2: 手动创建项目

1. **Prerequisites**
   - Node.js 22+
   - FFmpeg

2. 初始化项目

```bash
npx hyperframes init my-video
cd my-video
```

3. 预览

```bash
npx hyperframes preview
```

4. 渲染视频

```bash
npx hyperframes render --output output.mp4
```

## 核心概念

- **Composition**: 一个 HTML 文件，使用特定的 data-* 属性定义时间线。
- **Clip**: 添加 `class="clip"` 和 `data-start`、`data-duration`、`data-track-index`。
- **动画**: 使用 GSAP（推荐），注册到 `window.__timelines`。

## 示例 Composition

```html
<div id="root" data-composition-id="demo"
     data-start="0" data-width="1920" data-height="1080">

  <h1 id="title" class="clip"
      data-start="0" data-duration="5" data-track-index="0"
      style="font-size: 72px; color: white; text-align: center;">
    Hello, HyperFrames!
  </h1>

  <script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/gsap.min.js"></script>
  <script>
    const tl = gsap.timeline({ paused: true });
    tl.from("#title", { opacity: 0, y: -50, duration: 1 });
    window.__timelines = window.__timelines || {};
    window.__timelines["demo"] = tl;
  </script>
</div>
```

## 常用 CLI 命令

- `npx hyperframes init <name>` — 创建新项目
- `npx hyperframes preview` — 浏览器实时预览
- `npx hyperframes render` — 渲染 MP4
- `npx hyperframes lint` — 检查 composition
- `npx hyperframes add <block>` — 添加目录组件

## 更多资源

- 官方文档: https://hyperframes.mintlify.app/
- GitHub: https://github.com/heygen-com/hyperframes
- Catalog: https://hyperframes.heygen.com/catalog

---

教程由 Grok 协助生成。