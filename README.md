# Content Value Reviewer（全平台内容脱水评审官）

一个遵循开放 `SKILL.md` 规范的 AI Agent Skill，兼容 Antigravity、Claude Code、Cursor、Gemini CLI、Codex 等工具。

用于快速评估 X、小红书、微信公众号、知乎、Substack、博客等平台的长文与图文笔记：通过**带分档锚点的 100 分客观质量量表 + 独立个人匹配度 + 事实核查提醒**，帮你在 5 秒内看完评估报告，决定值不值得花时间精读原文。

## v2.0 核心设计

- **分档锚点与校准样例**：在 [references/rubric-anchors.md](./references/rubric-anchors.md) 中为 4 个客观维度定义 4 档可观测行为标准，并附 3 个端到端校准样例（S / B / C 级），降低 LLM 打分漂移。
- **体裁自适应，不只偏爱教程文**：「可迁移价值（25 分）」同时适配教程/实操类（看落地步骤）与深度分析/评论类（看分析框架与认知修正）。
- **只看文内证据，显式标注未核实宣称**：不凭空臆测作者是否抄袭，而是评估文内可观测的「一手证据度」，并在结论中单独标出文中未经外部核实的关键数据或宣称。
- **客观分与个人匹配解耦**：客观内容质量占满 100 分；「个人匹配度」单独输出 `高 / 中 / 低`，未配置个人档案时直接跳过，不硬凑模糊分数。
- **反重复扣分与防误伤**：毒点扣分上限 `-35`、总分封底 `0` 分；不以“排比/总分总”一刀切误伤人类作者，也不在同一问题上重复惩罚。
- **全平台多形态输入**：支持直接粘贴正文、发送网页链接（配合工具自带浏览器/抓取能力）或上传小红书图文截图。

## 输出示例（校准演示样例）

> 以下为 [references/rubric-anchors.md](./references/rubric-anchors.md) 中的 C 级校准演示示例；建议首次使用时拿 5~10 篇你已知好坏的文章实测校准。

```markdown
### 客观得分：`4 / 100` 【C 级】｜个人匹配：`低`
**阅读建议**：低密度二手汇总叠加情绪标题与评论区引流钩子，直接跳过即可。

| 评估维度 | 得分 | 一句话点评（须有文本依据） |
| :--- | :--- | :--- |
| 信息密度 | 8 / 25 | 1800 字反复吹捧 5 个常见工具，删去修饰后有效信息不到 100 字。 |
| 一手证据度 | 5 / 25 | 仅复述官网基础简介，未提供任何实测截图、参数或踩坑记录。 |
| 可迁移价值 | 6 / 25 | 只给工具名和口号，缺乏可复现工作流或对比选型依据。 |
| 逻辑与事实严谨度 | 10 / 25 | 未交代工具付费门槛与适用局限，结论高度夸张。 |
| **毒点扣分** | **-25** | 空洞模板腔（-10），正文藏匿核心内容引导评论区扣“1”私信领资料（-15）。 |

- **个人匹配说明**：仅停留在入门工具清单层面，与当前实战目标关联度低。
- **事实核查提醒**：文中宣称的“效率提升 10 倍”无测试方法与数据来源，未经外部核实。
- **一句话脱水结论**：将 5 个常见 AI 工具官网简介拼成焦虑帖，核心目的是评论区引流。
```

## 评分体系一览

| 模块 | 维度 | 分值 / 规则 |
| :--- | :--- | :--- |
| **客观内容质量（100 分）** | 信息密度 | 25 分 |
| | 一手证据度（仅看文内可观测证据） | 25 分 |
| | 可迁移价值（教程看实操，分析看框架） | 25 分 |
| | 逻辑与事实严谨度 | 25 分 |
| **毒点扣分（上限 `-35`，总分封底 `0`，不重复扣分）** | 空洞模板腔 / AI 批量洗稿感 | `-10 ~ -15` 分 |
| | 情绪煽动 / 贩卖焦虑 | `-10` 分 |
| | 隐性软广 / 引流钩子 | `-15` 分 |
| **个人匹配度（独立维度）** | 结合个人档案评估 | `高 / 中 / 低`（未配置则跳过） |

**评级标准**：`85–100` S 级必读 ｜ `70–84` A 级值得看 ｜ `50–69` B 级鸡肋 ｜ `0–49` C 级跳过

## 安装方法

将本仓库克隆（或下载解压）到你使用的 AI 工具对应的 `skills/` 目录即可自动生效：

### Antigravity（全局生效）
```bash
git clone https://github.com/fantasy6165/content-value-reviewer.git ~/.gemini/config/skills/content-value-reviewer
```

### Claude Code（全局生效）
```bash
git clone https://github.com/fantasy6165/content-value-reviewer.git ~/.claude/skills/content-value-reviewer
```

### Cursor（全局生效）
```bash
git clone https://github.com/fantasy6165/content-value-reviewer.git ~/.cursor/skills/content-value-reviewer
```

### Codex / Gemini CLI / 其他遵循 Agent Skills 规范的工具
```bash
git clone https://github.com/fantasy6165/content-value-reviewer.git ~/.agents/skills/content-value-reviewer
```

> 也可以直接放进任意项目的 `.agents/skills/content-value-reviewer/` 目录，仅在该项目内生效。

## 配置个人背景（可选，推荐）

为了激活独立的「个人匹配度」评估，复制一份本地档案并填写你的真实背景：

```bash
cp references/user-profile.md references/user-profile.local.md
```

编辑 `references/user-profile.local.md`（已被 `.gitignore` 忽略，不会泄露隐私也不会影响后续 `git pull`），或者直接在对话里对 AI 说：

>“帮我更新评审官的个人背景：我是 [你的职业]，关注 [领域 A / 领域 B]，当前目标是 [具体目标]。”

## 使用方式

安装后直接对话即可触发：

- **粘贴正文**：“帮我评一下这篇：[粘贴内容]”
- **发送链接**：“看看这篇值不值得读：https://x.com/...”（如果平台有登录墙，按提示在浏览器登录一次即可）
- **发送截图**：“给这几张小红书截图打个分” + 上传截图

> 建议当作**快速粗筛工具**使用，而不是绝对客观真理；启用后可先拿 5~10 篇自己已知好坏的文章跑一遍，根据个人口味微调 `references/rubric-anchors.md` 中的锚点。

## 目录结构

```text
content-value-reviewer/
├── SKILL.md                       # 核心评审指令与评分体系
├── README.md                      # 项目说明与安装文档
├── LICENSE                        # MIT 协议
├── .gitignore                     # 忽略本地隐私档案与系统临时文件
└── references/
    ├── rubric-anchors.md          # 4 档评分锚点、防误伤边界与 3 个校准样例
    ├── platform-rules.md          # X / 小红书 / 公众号 / 知乎读取要点与常见套路
    └── user-profile.md            # 个人背景档案模板（推荐复制为 user-profile.local.md 使用）
```

## License

MIT
