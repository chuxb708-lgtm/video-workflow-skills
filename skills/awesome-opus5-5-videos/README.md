<div align="center">
  <img src="./assets/opus-videos-hero.png" alt="Opus 5.5 爆款代码视频库（703 Prompts）" width="100%" />
</div>

<br />

# Awesome Opus 5.5 爆款代码视频工作流（`awesome-opus5-5-videos`）

> **来源 / 归属标注**：**自有原创整理项目**（`chuxb708-lgtm` 自有仓库归档）  
> **数据规模**：**703 条**全网高传播程序化生成视频 + 完整原始 Prompt（`prompts/*.md` & `data/videos.json`）  
> **完整图文精选目录**：[`CATALOG.md`](./CATALOG.md)（100 条精选分类视频卡片与在线重制对照索引）

---

## 核心定位

这是一套专为 **「用代码直接写爆款动态视频（Code-to-Video）」** 打造的双重资产包：
1. **703 条真实爆款视频 Prompt 语料库**：每一条视频均由创作者使用大模型直接编写代码（HTML、Canvas、SVG、Three.js、GLSL Shader、GSAP 等）渲染生成，完整收录原始提示词、技术标签与分类。
2. **标准 Agent 视频生成工作流（[`SKILL.md`](./SKILL.md)）**：挂载到 Caret / Claude Code / Codex 后，智能体可自动检索 `data/videos.json` 中同品类的高赞 Prompt 范式，按分幕时间轴直接输出 **60fps、Retina 高清、带播放/重播控制条的单文件程序化动画代码**。

---

## 视觉画廊与实时重制对照

<div align="center">
  <img src="./assets/opus-videos-mosaic.jpg" alt="703 条爆款程序化代码视频拼贴墙" width="100%" />
  <p><sub>涵盖动态图形 MG 宣发片、3D 空间镜头、产品概念解说动画（Explainer）、物理粒子模拟与像素音画短片</sub></p>
</div>

<div align="center">
  <img src="./assets/opus-videos-compare.jpg" alt="原片与实时代码重制对照" width="100%" />
  <p><sub>原片与实时代码重制（Live Remake）并排对照 · 详见 <a href="./CATALOG.md"><code>CATALOG.md</code></a></sub></p>
</div>

---

## 703 条视频语料分类与技术栈分布

| 视频大类（`category`） | 收录数量 | 代表技术栈（`tech_tags`） | 典型应用场景 |
| :--- | :--- | :--- | :--- |
| **动态图形（`motion`）** | **369 条** | `Canvas` · `SVG` · `GSAP` · `CSS` | 品牌宣传片、科技发布会动效排版、高节奏 UI 动效演示、数据增长海报视频 |
| **三维场景（`3d`）** | **117 条** | `Three.js` · `GLSL Shader` · `WebGL` | 3D 空间运镜巡游、赛博城市/宇宙天体模拟、流体/光线追踪着色器视觉秀 |
| **产品与概念解说（`explainer`）** | **116 条** | `Canvas` · `SVG` · `Audio` | 产品功能步进拆解、算法/架构可视化讲解、配方与工作流动态演示 |
| **交互与像素音画（`interactive`）** | **101 条** | `Physics` · `Particles` · `Pixel` · `Playable` | 像素风叙事短片、Web Audio 节奏同步MV、物理碰撞模拟与可交互微电影 |

---

## 目录文件结构

```text
skills/awesome-opus5-5-videos/
├── assets/                          # 黑金主视觉横幅、爆款视频马赛克拼贴墙与对照图
├── README.md                        # 中文总览、数据分布与工作流使用指南（当前页）
├── SKILL.md                         # Agent 核心工作流定义（五步法检索范式并生成 60fps 视频代码）
├── CATALOG.md                       # 100 条精选视频分类图文画廊与全量 Prompt 跳转表
├── agents/
│   └── openai.yaml                  # 多端智能体适配元数据
├── data/
│   └── videos.json                  # 703 条视频的结构化全量索引（含分类、技术标签与完整 Prompt）
├── prompts/                         # 703 份独立 Markdown Prompt 原文文件（<slug>.md）
└── LICENSE                          # 开源许可证
```

---

## 快速使用示例

挂载本 Skill 后，可直接向 Caret / Claude Code 发送类似指令：
- *“参考 `awesome-opus5-5-videos` 里的 `explainer` 爆款范式，用 Canvas + GSAP 为我的 AI 产品做一个 20 秒深色科技感功能解说视频 HTML，支持一键重播。”*
- *“从 `data/videos.json` 找 3 个最惊艳的 `threejs` + `shader` 粒子运镜 Prompt 思路，帮我写一段 16:9 的星云穿梭品牌片头动画代码。”*
