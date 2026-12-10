<div align="center">
  <img src="./assets/video-workflow-hero.png" alt="视频工作流 Skill 集合库" width="100%" />
</div>

<br />

# 视频工作流 Skill 集合仓库（Video Workflow Skills）

专门用于整理、归档与沉淀高质量 **AI 视频工作流 Agent Skills** 的集合仓库。同时覆盖 **「实拍级电影导演分镜与多模态视频 Prompt 调度」** 与 **「程序化代码直接渲染 60fps 爆款动态视频（Code-to-Video）」** 两大技术路线。

> 姊妹仓库（图片方向）：[**`chuxb708-lgtm/image-workflow-skills`**](https://github.com/chuxb708-lgtm/image-workflow-skills)（图片工作流 Skill 集合仓库）

所有收录的 Skill 均遵循标准 `SKILL.md` 规范结构（放置在 `skills/<skill-name>/` 下），可直接挂载至 **Caret / Claude Code / Codex / Cursor / OpenAI Agents** 等主流智能体环境开箱使用。

---

## 已收录视频工作流 Skill 清单

| 序号 | Skill 名称 | 目录路径 | 版本 / 规模 | 来源 / 原作者标注 | 核心适用场景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | **阿宇电影感汽车视觉** | [`skills/ayu-cinematic-auto-visual`](./skills/ayu-cinematic-auto-visual) | `CV1.0`（含 20 页手册） | **抖音阿宇骑车摄影博主 / 汽车摄影博主**（抖音 `@普通拍车佬阿宇` · `ACE RAIN｜AI汽车影像导演`） | 汽车/机车电影感短片、商业广告、人物×载具叙事分镜、10 种机位与运镜轨迹设计、10 台电影摄影机色彩基准、视频 Prompt 编译与精确修改卡返工 |
| 02 | **Opus 5.5 爆款代码视频库** | [`skills/awesome-opus5-5-videos`](./skills/awesome-opus5-5-videos) | `703 Prompts` | **自有原创整理项目**（`chuxb708-lgtm` 自有仓库） | 用代码（HTML / Canvas / SVG / Three.js / GLSL Shader / GSAP）直接生成产品宣发 MG 动画、概念解说视频（Explainer）、3D 空间镜头与交互音画短片 |

---

## 收录项目视觉速览

### 01 ·《阿宇电影感汽车视觉 CV1.0》（来源：抖音阿宇骑车/汽车摄影博主 · ACE RAIN）

<p align="center">
  <a href="./skills/ayu-cinematic-auto-visual">
    <img src="./skills/ayu-cinematic-auto-visual/assets/ayu-skill-hero.png" alt="阿宇电影感汽车视觉 CV1.0" width="100%" />
  </a>
</p>

<table>
  <tr>
    <td width="50%" align="center">
      <b>案例 C｜宝马 Z4 × 中古女骑士城市夜景（13 镜成片复盘）</b><br/><br/>
      <a href="./skills/ayu-cinematic-auto-visual"><img src="./skills/ayu-cinematic-auto-visual/assets/case-03-bmw-z4-female-knight.jpg" width="100%" /></a>
    </td>
    <td width="50%" align="center">
      <b>案例 D｜凌波丽 × 44 号改装赛车 · 东京雨夜（11 镜成片复盘）</b><br/><br/>
      <a href="./skills/ayu-cinematic-auto-visual"><img src="./skills/ayu-cinematic-auto-visual/assets/case-04-rei-44-tokyo-rain.jpg" width="100%" /></a>
    </td>
  </tr>
</table>

---

### 02 ·《Awesome Opus 5.5 爆款代码视频工作流》（来源：自有原创整理项目 · 703 Prompts）

<p align="center">
  <a href="./skills/awesome-opus5-5-videos">
    <img src="./skills/awesome-opus5-5-videos/assets/opus-videos-hero.png" alt="Opus 5.5 爆款代码视频库 703 Prompts" width="100%" />
  </a>
</p>

<table>
  <tr>
    <td width="50%" align="center">
      <b>703 条爆款程序化代码视频拼贴墙（MG / 3D / 解说 / 交互）</b><br/><br/>
      <a href="./skills/awesome-opus5-5-videos"><img src="./skills/awesome-opus5-5-videos/assets/opus-videos-mosaic.jpg" width="100%" /></a>
    </td>
    <td width="50%" align="center">
      <b>原片与实时代码重制对照 + 全量完整 Prompt 语料</b><br/><br/>
      <a href="./skills/awesome-opus5-5-videos"><img src="./skills/awesome-opus5-5-videos/assets/opus-videos-compare.jpg" width="100%" /></a>
    </td>
  </tr>
</table>

---

## 仓库目录规范

```text
video-workflow-skills/
├── assets/                                          # 仓库主视觉横幅封面
├── README.md                                        # 视频工作流 Skill 集合总览与索引
└── skills/
    ├── ayu-cinematic-auto-visual/                   # [01] 抖音阿宇骑车/汽车摄影博主（ACE RAIN）电影感汽车视觉 CV1.0
    │   ├── assets/                                  # 视觉封面、4 大原版分镜复盘大图与手册预览画廊
    │   ├── SKILL.md                                 # 八步汽车电影导演工作流指令入口
    │   ├── references/ & templates/ & docs/         # 10 份导演参考手册 + 需求卡/修改卡 + 20 页原版 PDF
    └── awesome-opus5-5-videos/                      # [02] 自有项目：Opus 5.5 爆款代码视频工作流（703 Prompts）
        ├── assets/                                  # 黑金主视觉横幅与爆款视频拼贴画廊
        ├── SKILL.md                                 # 代码生成 60fps 动态视频五步法工作流入口
        ├── CATALOG.md                               # 100 条精选视频图文分类目录
        ├── data/videos.json                         # 703 条视频结构化索引库
        └── prompts/                                 # 703 份独立 Markdown 完整 Prompt
```

---

## 快速安装与使用方式

```bash
# 克隆本集合仓库
git clone https://github.com/chuxb708-lgtm/video-workflow-skills.git

# 按需将单个或全部视频工作流 Skill 复制到全局 skills 目录
cp -r video-workflow-skills/skills/ayu-cinematic-auto-visual ~/.claude/skills/
cp -r video-workflow-skills/skills/awesome-opus5-5-videos ~/.claude/skills/
```
