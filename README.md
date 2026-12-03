# 我的 AI 个人档案

一个给 **AI 看**的仓库，不是一个给人看的简历。

放到 GitHub 上之后，任何支持 `AGENTS.md` 的智能体（Claude Code、Codex、Cursor、Copilot、Gemini CLI、Windsurf、Aider……）克隆下来就知道我是谁；不支持的（ChatGPT、豆包、Kimi、Cherry Studio 等）把 `quick-prompt.md` 粘进自定义指令，效果一样。

---

## 仓库结构

```
personal-ai-profile/
├── AGENTS.md                     # 主入口：硬性规则 + 读取顺序
├── CLAUDE.md                     # Claude Code 适配（指向 AGENTS.md）
├── GEMINI.md                     # Gemini CLI 适配
├── .github/copilot-instructions.md  # GitHub Copilot 适配
├── quick-prompt.md               # 精简版，粘进任意聊天框
├── memory.md                     # 增量事实（AI 可回填）
├── profile.json                  # 机器可读结构化档案
└── profile/
    ├── 01-identity.md            # 我是谁
    ├── 02-style.md               # 沟通与输出偏好（最重要）
    ├── 03-aesthetic.md           # 审美与创作硬指标
    ├── 04-life.md                # 生活与消费
    ├── 05-tech.md                # 设备与技术环境
    ├── 06-knowledge.md           # 中医 / 玄学 / 兴趣
    ├── 07-projects.md            # 在做的事
    ├── 08-health.md              # 健康档案（敏感）
    ├── 09-practice.md            # 把脉体感 / 玄学实操 / 文创产品线
    ├── 10-bazi.md                # 命盘：四柱、用神、大运、职业适配
    └── 11-traits.md              # 性格与天赋：我怎么运转、怎么配合我
```

---

## 四种用法

**1. 编程类 Agent（Claude Code / Codex / Cursor）**
把仓库克隆到本地，在该目录启动，或把 `AGENTS.md` 放到 `~/` 全局配置目录。Claude Code 自 2026-09 起原生读 `AGENTS.md`，`CLAUDE.md` 只做转发。

**2. 任意聊天框（ChatGPT / 豆包 / Kimi / 通义）**
打开 `quick-prompt.md`，全选复制，粘到「自定义指令 / 系统提示词 / 记忆」里。约 400 字，够用。

**3. 多平台同步**
在 GitHub 建仓 → 每次更新只改这一个仓库 → 各处引用同一个 raw 链接：
`https://raw.githubusercontent.com/<你的用户名>/personal-ai-profile/main/AGENTS.md`
支持"从网址导入知识库"的产品（NotebookLM、Cherry Studio 知识库、Dify）直接填这个链接。

**4. 本地软链（一台机器，多处共用）**
```powershell
# 示例：把全局档案链到各工具
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\CLAUDE.md" -Target "D:\桌面\工作项目文件\personal-ai-profile\AGENTS.md"
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.gemini\GEMINI.md" -Target "D:\桌面\工作项目文件\personal-ai-profile\AGENTS.md"
```

---

## 维护原则

- **一处修改，处处生效。** 不要复制粘贴出第二份，只维护 `AGENTS.md` + `profile/*`。
- **偏好写成可执行的规则**，不写"我喜欢高效"这种没用的形容词。要写"不要开场白，结论放第一句"。
- **新事实追加到 `memory.md`**，不改写历史。
- **`08-health.md` 含隐私，已被 `.gitignore` 排除，只留在本地。** 想让 AI 也读到健康档案，就把仓库改成 Private 再手动加回来。

---

## 在线地址

仓库：`https://github.com/951679770/personal-ai-profile`

给不支持克隆的工具直接用这个链接（支持"从网址导入"的产品填它即可）：

```
https://raw.githubusercontent.com/951679770/personal-ai-profile/main/AGENTS.md
```

---

## 一句话

这份档案的目的只有一个：**我跟任何一个 AI 开口，它就已经知道我是谁、要什么、别废话。**