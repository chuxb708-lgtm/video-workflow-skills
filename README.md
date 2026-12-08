# 视频工作流 Skill 集合仓库（Video Workflow Skills）

专门用于整理、归档与沉淀高质量 **AI 视频工作流 Agent Skills** 的集合仓库。涵盖电影感分镜拆解、主体与摄影机运镜设计、人物/场景/载具资产一致性锁定、导演级视听调度以及可执行视频 Prompt 编译复核工作流。

所有收录的 Skill 均遵循标准 `SKILL.md` 规范结构（放置在 `skills/<skill-name>/` 下），可直接挂载至 **Caret / Claude Code / Codex / Cursor / OpenAI Agents** 等主流智能体环境开箱使用。

---

## 已收录视频工作流 Skill 清单

| 序号 | Skill 名称 | 目录路径 | 版本 | 来源 / 原作者标注 | 核心适用场景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | **阿宇电影感汽车视觉** | [`skills/ayu-cinematic-auto-visual`](./skills/ayu-cinematic-auto-visual) | `CV1.0` | **抖音阿宇骑车摄影博主 / 汽车摄影博主**（`ACE RAIN｜AI汽车影像导演`） | 汽车/机车电影感短片、商业广告、人物×载具叙事分镜、10 种机位与运镜轨迹设计、10 台电影摄影机色彩基准、视频/图像 Prompt 编译与精确修改卡返工 |

---

## 仓库目录规范

```text
video-workflow-skills/
├── README.md                                        # 视频工作流 Skill 集合总览与索引
└── skills/
    └── ayu-cinematic-auto-visual/                   # [01] 抖音阿宇骑车/汽车摄影博主（ACE RAIN）电影感汽车视觉 CV1.0
        ├── README.md                                # 该 Skill 独立说明、来源标注与文件导航
        ├── SKILL.md                                 # Agent 核心工作流指令入口
        ├── manifest.txt                             # 原始包文件清单
        ├── agents/
        │   └── openai.yaml                          # OpenAI / 多端 Agent 适配元数据
        ├── references/                              # 10 份导演分步参考手册（资产/判断/动作/10种机位/运镜/10台电影机/Prompt/复核/导演风格/Z4女骑士案例）
        ├── templates/                               # 项目需求卡.md & 修改卡.md
        └── docs/
            └── 阿宇电影感汽车视觉_V1.0_PDF阅读手册.pdf   # 原版 20 页高清黑金阅读手册
```

---

## 快速安装与使用方式

### 1. Caret / Claude Code / Codex 本地挂载
将需要启用的子目录复制到本地全局或项目级 `skills` 目录即可自动识别：

```bash
# 克隆本集合仓库
git clone https://github.com/chuxb708-lgtm/video-workflow-skills.git

# 按需将单个视频工作流 Skill 复制到全局 skills 目录（以阿宇电影感汽车视觉为例）
cp -r video-workflow-skills/skills/ayu-cinematic-auto-visual ~/.claude/skills/
```

### 2. 新增收录约定
后续往本仓库新增视频类工作流 Skill 时，统一在 `skills/<skill-slug>/` 下创建独立目录（至少包含 `SKILL.md` 与 `README.md`），并在本页顶部的「已收录视频工作流 Skill 清单」中登记**来源博主 / 原作者署名**与适用场景。
