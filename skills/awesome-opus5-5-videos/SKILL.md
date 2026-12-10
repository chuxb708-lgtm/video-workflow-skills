---
name: awesome-opus5-5-videos
description: 基于内置的 703 条全网爆款程序化视频 Prompt 与技术标签库（data/videos.json 与 prompts/*.md），按“题材与技术栈选型→检索同类爆款 Prompt 范式→时间轴与动效曲线编排→单文件 60fps HTML/Canvas/SVG/Three.js 动画代码生成→播放与导出自检”工作流，用代码直接生成可播放、可录屏的动态图形（MG）、产品功能解说（Explainer）、3D 场景与音画交互视频。
---

# Opus 5.5 爆款代码视频工作流（703 Prompts 范式库驱动）

**来源归属：自有原创整理项目（`chuxb708-lgtm`）**

本 Skill 将 **703 条真实高传播的程序化动画视频 Prompt 语料库**（存放于同级目录 `data/videos.json` 与 `prompts/*.md`）转化为一套可直接执行的 **Code-to-Video（代码生成视频）** 智能体工作流。

---

## 1. 什么时候启用本 Skill

当用户提出以下任一需求时使用本 Skill：
- 想用代码（HTML / Canvas / SVG / Three.js / GLSL Shader / GSAP / CSS）直接制作产品宣发 MG 动画、概念解说视频（Explainer）、数据叙事短片、3D 镜头巡游或像素/粒子视觉大片；
- 想参考或复刻 Claude Opus 5.5 风格的爆款代码视频；
- 想从 703 条经过验证的高传播视频 Prompt 中检索某一视觉风格或技术实现的最佳提示词写法；
- 需要生成零外部构建依赖、在浏览器打开即可 60fps 流畅播放录制的高质量动态画面。

---

## 2. 内置资产结构（检索唯一权威来源）

执行任务时，优先按需检索本 Skill 目录下的真实语料，不要凭空闭门造车：

1. **`data/videos.json`**（结构化全量索引，共 **703** 条）：
   - 每条记录字段：`slug`、`category`（`motion` 369 条 / `3d` 117 条 / `explainer` 116 条 / `interactive` 101 条）、`tech_tags`（`canvas`、`svg`、`threejs`、`shader`、`gsap`、`css`、`audio`、`particles`、`pixel`、`physics` 等）、`prompt`（完整原始生成指令）。
2. **`prompts/<slug>.md`**（703 份独立 Markdown 详情页）：
   - 按 `slug` 单文件存放完整 Prompt 原文与技术栈标注，方便按需精准读取参考，避免一次性塞满上下文。
3. **`CATALOG.md`**：
   - 精选 100 条高代表性视频分类图文总览。

---

## 3. 标准五步执行流程

```text
STEP 1  识别视频品类与画幅时长（Motion / Explainer / 3D / Interactive）
   ↓
STEP 2  从 data/videos.json 检索 2~3 条同品类爆款 Prompt 提取设计范式
   ↓
STEP 3  规划分幕时间轴（Act/Scene Timeline）、配色字号系统与缓动物理法则
   ↓
STEP 4  编写零构建依赖、60fps 时间确定性的单文件 HTML 动画代码（含播放/重播控制）
   ↓
STEP 5  渲染与视觉质量门禁自检（防文字裁切、防跳帧、防空白停顿）
```

### STEP 1｜明确目标参数
快速确认（若用户未指定则采用高审美默认值）：
- **品类**：`motion`（品牌/排版/科技感 MG）、`explainer`（流程/配方/原理拆解）、`3d`（Three.js 空间运镜/着色器）、`interactive`（粒子/物理/音画同步）
- **画幅与总时长**：默认 `16:9`（`1920×1080` 等比自适应画布），默认时长 `15s–30s`。

### STEP 2｜检索内置 703 条爆款范式
在编写复杂动画前，先用脚本或搜索工具从 `data/videos.json` 按 `category` 和 `tech_tags` 过滤出 2~3 条最贴近用户主题的 `prompt`：
- 学习爆款 Prompt 是如何约束**分幕节奏（0–3s Hook、3–12s 核心展开、12–20s 高潮转场、结尾收束）**、**镜头推拉（Camera Dolly/Zoom/Pan）**以及**微动效细节（粒子尾迹、光晕、弹性过冲、字体排印层级）**的。

### STEP 3｜设计分幕时间轴与视觉系统
在写代码前先列出精炼的分幕表：
- **色彩规范**：严禁使用刺眼纯原色（如 `#ff0000`、`#00ff00`）；建立统一的深色电影感或清爽编辑感主副色板（背景色、表面色、主强调色、次级辅助色、高对比文字色）。
- **运动曲线**：禁止生硬线性匀速（`linear`）统治全片；入场使用 `cubic-bezier(0.16, 1, 0.3, 1)`（指数减速），转场使用平滑 `easeInOutCubic` 或弹簧物理阻尼。

### STEP 4｜高质量代码实现铁律
生成的视频代码必须满足以下工程质量底线：
1. **单文件开箱即运行**：优先输出单个完整的 `.html` 文件（如需 Three.js 或 GSAP，使用稳定 CDN 如 `cdnjs` / `unpkg`，其余图形、SVG、Web Audio 合成音效全部内联自包含，绝不依赖不存在的外部本地图片）。
2. **基于真实时间戳 `t`（秒）驱动**：所有动画状态应由归一化时间轴 `t`（配合 `requestAnimationFrame` 的 `deltaTime`）精确计算，支持**暂停 / 播放 / 进度条拖拽 / 一键重播（Replay）**，方便录屏或无头浏览器按帧精确导出 MP4/WebM。
3. **高清 Retina 适配**：Canvas 必须乘以 `window.devicePixelRatio`（上限 2），保证在 2K/4K 屏幕上字体与矢量边缘刀锋般锐利。
4. **控制栏自动隐藏**：底部极简播放控制条在鼠标静止 2 秒后自动淡出，绝不遮挡录屏画面。

### STEP 5｜视觉门禁自检
交付前逐项核查：
- 首帧（`t = 0s`）是否有构图完整的吸睛视觉锚点，而非纯黑/纯白空屏？
- 所有文字在 `16:9` 视口内是否零重叠、零越界截断？
- 转场衔接是否有连续的运动动量（Match Cut / 缩放衔接 / 遮罩擦除），而非生硬闪烁切换？
