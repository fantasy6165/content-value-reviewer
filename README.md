# Content Value Reviewer（全平台内容脱水评审官）

一个适用于主流 AI Agent 工具（Antigravity、Claude Code、Cursor、Gemini CLI、Codex 等）的开放标准 Skill（`SKILL.md`）。

面对 X、小红书、公众号、知乎等平台铺天盖地的流量爽文、AI 洗稿和隐性软广，它用一套**极其严苛的 100 分量化评分 + 负分毒点扣分体系**，帮你 **5 秒判断一篇内容是“真干货”还是“流量垃圾”**。

## 核心特点

- **全平台适用**：支持 X（Twitter）、小红书（含图文大字报截图）、微信公众号、知乎、即刻、Substack、Medium 及任意博客网页。
- **多种输入方式**：直接粘贴正文、丢网页链接（配合工具自带浏览器/抓取能力）、或直接发小红书/长图截图均可评分。
- **反流量毒点机制**：对 AI 洗稿（`-10 ~ -20`）、贩卖焦虑（`-10`）、软广/评论区引流钩子（`-15`）叠加扣分，甚至可扣至负分。
- **个人化精准匹配（30 分）**：支持在本地填写自己的职业、关注领域与当前目标，只为你当下真正需要的内容打高分；留空时自动降级为“普适启发性”。
- **极简输出**：不废话、不和稀泥，直接给出总分评级、6 维度毒舌点评表和一句话脱水结论。

## 效果示例

```markdown
### 最终得分：`13 / 100` 【C 级 · 纯流量洗稿 + 引流钩子，直接关掉】

| 评估维度 | 得分 | 一句话毒舌点评 |
| :--- | :--- | :--- |
| 信息密度 | 7 / 20 | 2000 字里反复换说法讲同一句废话，有效信息不到三行。 |
| 稀缺与一手度 | 3 / 20 | 明显拼接英文区二手热帖，没有任何本人实测数据或踩坑细节。 |
| 可复用/实操性 | 5 / 15 | 只扔了几个工具名字和空泛口号，照着根本没法落地。 |
| 逻辑与诚实度 | 8 / 15 | 只晒极端成功案例，完全回避成本、失败率和适用前提。 |
| 个人匹配度 | 15 / 30 | 主题沾边，但内容深度远低于实战所需。 |
| **毒点扣分** | **-25** | 满屏排比总结 AI 味重（-10），文末诱导评论区扣“1”进群卖课（-15）。 |

**一句话脱水结论**：把几个常见 AI 工具简介拼在一起制造焦虑，核心目的是引流进付费群。
```

## 评分体系一览

| 模块 | 维度 | 满分 / 扣分 |
| :--- | :--- | :--- |
| **客观内容质量（70 分）** | 信息密度 | 20 分 |
| | 稀缺性与一手度 | 20 分 |
| | 可复用 / 实操性 | 15 分 |
| | 逻辑与诚实度 | 15 分 |
| **个人匹配度（30 分）** | 与个人背景的相关度（未配置时自动改为普适启发性） | 30 分 |
| **爆文毒点扣分（可叠加至负分）** | AI 味 / 洗稿味过重 | `-10 ~ -20` 分 |
| | 情绪煽动 / 贩卖焦虑 | `-10` 分 |
| | 软广 / 卖课 / 评论区引流钩子 | `-15` 分 |

**评级标准**：`85–100` S 级必读 ｜ `70–84` A 级值得看 ｜ `50–69` B 级鸡肋 ｜ `< 50` C 级垃圾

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

## 配置个人背景（强烈推荐）

为了激活 **30 分「个人匹配度」**，复制一份本地档案并填写你的真实背景：

```bash
cp references/user-profile.md references/user-profile.local.md
```

编辑 `references/user-profile.local.md`（已被 `.gitignore` 忽略，不会泄露隐私也不会影响后续 `git pull`），或者直接在对话里对 AI 说：

> “帮我更新评审官的个人背景：我是独立开发者，关注 AI Agent 和海外 SaaS 增长，当前目标是 3 个月内做出第一个付费产品。”

## 使用方式

安装后无需再粘贴任何 Prompt，直接对话即可触发：

- **粘贴正文**：“帮我评一下这篇：[粘贴内容]”
- **发送链接**：“看看这篇值不值得读：https://x.com/...”（如果平台有登录墙，按提示在内置浏览器登录一次即可）
- **发送截图**：“给这几张小红书截图打个分” + 上传截图

## 目录结构

```text
content-value-reviewer/
├── SKILL.md                       # 核心评审指令与评分体系
├── README.md                      # 项目说明与安装文档
├── LICENSE                        # MIT 协议
├── .gitignore                     # 忽略本地隐私档案与系统临时文件
└── references/
    ├── platform-rules.md          # X / 小红书 / 公众号 / 知乎读取要点与毒点速查
    └── user-profile.md            # 个人背景档案模板（推荐复制为 user-profile.local.md 使用）
```

## License

MIT
