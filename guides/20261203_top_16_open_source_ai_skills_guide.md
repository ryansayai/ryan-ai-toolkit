# 220 万星！16 个实测封神开源 AI Skill 全清单与零门槛安装指南

> **配套视频**：《治审美、省额度、跨天不失忆！总星标破 220 万的 16 个开源 AI Skill 全盘分享》  
> **整理出品**：Ryan的硅基补全计划  
> **核实说明**：全部 16 个功能型仓库 + 1 个统一安装器（`vercel-labs/skills`）的英文仓库名、实测数据与 GitHub 星标均已完成 README 核对（星标为统计时实测值，开源社区每日仍在持续增长）。

---

## 一、4 大套装 · 16 个功能型仓库全清单

### 套装 1：颜值画师装（4 个 · 专治 AI 塑料模板味 & 丑图表）

| 序号 | GitHub 仓库（`owner/repo`） | 参考星标 | 核心痛点与杀手锏 |
| :---: | :--- | :---: | :--- |
| **01** | `Leonxlnx/taste-skill` | **12.3 万★** | 专治千篇一律的模板审美：给 AI 注入艺术指导与参考图，写完页面自动拉起浏览器在电脑/平板/手机三屏下自查边距与留白，循环修到顺眼为止 |
| **02** | `pbakaus/impeccable` | **11.9 万★** | 官方原生适配反重力：内置专业设计词表，写完界面跑 `/audit` 或 `/polish` 自动审美批判，把廉价渐变、卡片套卡片拦在上线前 |
| **03** | `tt-a1i/archify` | **10.1 万★** | 一句话把复杂代码库或方案变成 10 种可点击、可缩放的交互式架构图 / 一页式图解 / 故事讲解视频 |
| **04** | `cathrynlavery/diagram-design` | **7.5 万★** | 告别丑陋 Mermaid 流程图：内置 52 种出版级 HTML+SVG 信息图，支持自动吸取网站品牌配色，直接塞进 PPT 与图文排版 |

---

### 套装 2：省额记忆装（2 个 · 肉眼可见省 Token + 跨天不失忆）

| 序号 | GitHub 仓库（`owner/repo`） | 参考星标 | 核心痛点与杀手锏 |
| :---: | :--- | :---: | :--- |
| **05** | `rtk-ai/rtk` | **8.8 万★** | *Rust Token Killer*：零依赖单文件代理，25ms 内把 `git`/测试/编译等 100+ 种冗长开发命令输出最高砍掉 **90%**，敲 `rtk gain` 实时查看省了多少 Token |
| **06** | `thedotmack/claude-mem` | **12.1 万★** | **跨会话永久记忆**：自动压缩记录每次干过的活，明天新开窗口自动注入上下文，真正做到跨天不失忆（兼容 Gemini / Claude Code / Codex） |

---

### 套装 3：架构铁律装（5 个 · 少返工 + 拒绝过度封装）

| 序号 | GitHub 仓库（`owner/repo`） | 参考星标 | 核心痛点与杀手锏 |
| :---: | :--- | :---: | :--- |
| **07** | `mattpocock/skills` | **33.5 万★** | 大神直接开源自用 `.agents` 目录，明星技能 `/grill-me` 动手前先像资深架构师一样反向拷打你把需求问透，配合 `/handoff` 一键交接上下文 |
| **08** | `affaan-m/ECC` | **31.3 万★** | 全栈级 Agent 性能优化体系：打包上百个实战技能、会话随时存档恢复，自带 `AgentShield` 自动安全审计 |
| **09** | `DietrichGebert/ponytail` | **20.1 万★** | 反常识神库——让 AI 像最“懒”的资深工程师一样思考：“最好的代码就是没写的代码”。官方 39 项任务实测：**代码量 -53%、Token -45%，高风险逻辑测试覆盖率反从 68% 飙到 98%** |
| **10** | `github/spec-kit` | **15.3 万★** | **GitHub 官方出品**规范驱动开发（SDD）工具箱，覆盖新功能定 Spec、修 Bug 查根因、评估点子可行性三轨标准流程 |
| **11** | `addyosmani/agent-skills` | **12.1 万★** | 前谷歌 Chrome 工程负责人出品：给 AI 套上 `/spec → /plan → /build → /test → /review → /ship` 六步生产级流水线，写代码不再像抽盲盒 |

---

### 套装 4：破圈全能装（5 个 · 职场人 / 自媒体 / 创作者必装）

| 序号 | GitHub 仓库（`owner/repo`） | 参考星标 | 核心痛点与杀手锏 |
| :---: | :--- | :---: | :--- |
| **12** | `blader/humanizer` | **7.5 万★** | **一键去 AI 味**：对照维基百科 AI 写作特征清单专杀机械腔，官方 16 轮盲测评委 16 次全选其改写稿 |
| **13** | `mvanhorn/last30days-skill` | **7.7 万★** | **近 30 天全网深度调研**：横扫 Reddit、X、YouTube、HN 及 Polymarket 预测市场，按真实热度排序输出带信源研报，做选题神器 |
| **14** | `vercel-labs/agent-browser` | **5.5 万★** | Rust 原生驱动浏览器，让 AI 长出眼睛和手，自动打开网页、按 `@e1/@e2` 编号点按钮、做验收测试 |
| **15** | `obsidianmd/obsidian-skills` | **5.5 万★** | **Obsidian 官方出品**（原生明确支持 Antigravity）：按规范接管 Markdown 笔记、Bases 数据库与 JSON Canvas 白板，打理第二大脑 |
| **16** | `anthropics/skills` | **20.2 万★** | **Anthropic 官方技能母库**：开源了生产级 Word（`docx`）、PDF（`pdf`）、PPT（`pptx`）、Excel（`xlsx`）文档处理技能，日常办公闭眼装 |

---

## 二、零门槛安装指南（2 种最省事装法）

### 方法一：用 Vercel 官方统一安装器一键装（支持 75+ 主流 AI 工具）

核心安装器仓库：**`vercel-labs/skills`**（**4.1 万★**），终端一行命令即可按需安装任意仓库：

```bash
# 通用格式
npx skills add <owner/repo>

# 举例：安装去 AI 味或设计审计技能
npx skills add blader/humanizer
npx skills add pbakaus/impeccable
```

### 方法二：纯白话交给反重力自动装（0 命令行基础推荐）

直接把下面这句话发给反重力（Antigravity），把 `【仓库名】` 换成上面表格里的任意一个：

```text
请帮我查找 GitHub 仓库【例如：pbakaus/impeccable】，阅读它的官方 README 安装说明，并把这个 Skill 仅安装到当前项目目录里，不要装到全局目录。装好后告诉我怎么触发使用。
```

---

## 三、选装黄金铁律（千万别 16 个一口气全装进全局！）

- **按项目隔离安装**：写代码的仓库装架构类，做自媒体的文件夹装 `humanizer` / `last30days-skill` / `diagram-design`，整理笔记的库装 `obsidian-skills`。
- **防止上下文冗余与触发打架**：全局目录堆满几十个用不着的 Skill 描述，既浪费开局上下文，又容易让 Agent 路由混乱；保持每个项目只放 3–5 个精准 Skill，智商永远在线。

---

**资料全部免费**，最新版都在飞书：https://tcn3iq6zlpv5.feishu.cn/wiki/ITgNw3VaDihMnokk6OEcNblXndh ｜ 交互官网：https://ryansayai.github.io  
**懒人用法**：可直接把 GitHub 仓库（`https://github.com/ryansayai/ryan-ai-toolkit`）丢给你的 AI / Agent 自动下载整理，自己直接看也行。

- **AI 自媒体交流群**：交流 AI 自媒体与搞钱，不想做免费群——**前 100 人 49 元**（交个朋友，不保证交付），**之后 99 元**，会在群里定时给大家答疑交流。口播、不露脸 IP、动效、选题、稿子，卡住了在群里问，我来回答。加微信 `ryansayai`，备注 **「进群」**。
- **一对一咨询 / 自媒体带做**：群友 **299 元/小时**，非群友 **499 元/小时**。专门弄你的账号（看视频、改稿子、做动效、搭不露脸 IP，先把问题发我，帮不上不收钱）。加微信 `ryansayai`，备注 **「咨询」**。
