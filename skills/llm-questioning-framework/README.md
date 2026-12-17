# llm-questioning-framework

将模糊困惑转化为可执行、可评估、可验证的大模型任务。这个 Skill 提供问题框定、任务路由、上下文组织、领域知识地图、结果评估和结论复审等方法。

## 功能

- 将模糊想法整理成清晰、可直接使用的提示词。
- 区分现象、原因猜测、目标、约束和关键信息缺口。
- 判断任务应直接使用大模型，还是结合搜索、代码、数据或真实实验。
- 为陌生领域生成核心概念、术语、中英文检索词和一手资料方向。
- 使用目标、输入、约束、动作、交付物和验收标准描述任务。
- 区分已验证事实、基于事实的推断和尚未验证的假设。
- 通过反向论证、反例、替代解释和低成本验证审查 AI 答案。
- 提供问题发现、知识地图、任务执行和结论复审四阶段模板。

## 适用场景

适合以下请求：

- “帮我把这个困惑改写成高质量提示词。”
- “我对这个领域不了解，不知道应该怎样问 AI。”
- “这个任务应该直接问模型，还是先搜索资料？”
- “帮我审查这段 AI 回答有没有事实错误或迎合我的观点。”
- “帮我为这个问题设计验证方法和验收标准。”

## 下载与安装

### 方式一：使用 npx skills CLI 安装（推荐）

已安装 Node.js 和 npx 时，可以直接从 GitHub 仓库安装，无需手动下载和解压。

先查看仓库中可安装的 Skill：

```bash
npx skills add lansing001/personal-skills --list
```

安装到当前项目：

```bash
npx skills add lansing001/personal-skills --skill llm-questioning-framework
```

安装到用户级目录，供多个项目使用：

```bash
npx skills add lansing001/personal-skills --skill llm-questioning-framework --global
```

按照命令行提示选择要配置的 Agent。目标工具需要受 skills CLI 支持；如果 CodeBuddy 不在其支持列表中，请使用下方的 ZIP 导入方式。

CLI 功能说明：[skills.sh CLI 文档](https://skills.sh/docs/cli)。

### 方式二：下载 ZIP 后导入 CodeBuddy

不需要 npm、Node.js 或额外运行环境。

1. [下载最新 llm-questioning-framework.zip](https://github.com/lansing001/personal-skills/releases/latest/download/llm-questioning-framework.zip)。
2. 打开 CodeBuddy 的 **设置 → Skills**。
3. 点击右上角 **导入 Skill**，选择下载的 ZIP 文件。
4. 在 Skills 管理页面确认 `llm-questioning-framework` 已出现并启用。

官方功能说明：[CodeBuddy Skills 文档](https://www.codebuddy.ai/docs/zh/ide/Features/Skills)。

### 使用命令下载 ZIP

ZIP 已发布到 GitHub Releases，可使用以下命令下载最新版本。

Windows PowerShell：

```powershell
$zip = "$env:USERPROFILE\Downloads\llm-questioning-framework.zip"
Invoke-WebRequest -Uri "https://github.com/lansing001/personal-skills/releases/latest/download/llm-questioning-framework.zip" -OutFile $zip
Write-Output "下载完成：$zip"
```

macOS / Linux：

```bash
curl -fL "https://github.com/lansing001/personal-skills/releases/latest/download/llm-questioning-framework.zip" -o "$HOME/Downloads/llm-questioning-framework.zip"
```

下载完成后，根据目标工具选择下面的 CodeBuddy 界面导入，或 Codex / Kimi Code 解压安装。

### CodeBuddy：项目级手动安装

如果只需要在某个项目中使用，也可以解压 ZIP，并将整个目录复制到目标项目的 `.codebuddy/skills/` 下：

```text
目标项目/
└── .codebuddy/
    └── skills/
        └── llm-questioning-framework/
            ├── SKILL.md
            └── README.md
```

不要只复制 `SKILL.md` 到 `.codebuddy/skills/` 根目录；每个 Skill 都应保留独立目录。

### Codex 和 Kimi Code：解压到 Skills 目录

Codex 和 Kimi Code 都会扫描用户级通用目录 `~/.agents/skills/`。将 ZIP 解压到这个目录，可以让两款工具共用同一份 Skill。

Windows PowerShell：

```powershell
$zip = "$env:USERPROFILE\Downloads\llm-questioning-framework.zip"
$destination = "$env:USERPROFILE\.agents\skills"
New-Item -ItemType Directory -Force -Path $destination | Out-Null
Expand-Archive -LiteralPath $zip -DestinationPath $destination -Force
```

macOS / Linux：

```bash
mkdir -p "$HOME/.agents/skills"
unzip -o "$HOME/Downloads/llm-questioning-framework.zip" -d "$HOME/.agents/skills"
```

安装后应存在以下文件，不要多套一层解压目录：

```text
~/.agents/skills/llm-questioning-framework/SKILL.md
```

两款工具支持的目录如下：

| 工具 | 用户级目录 | 项目级目录 |
| --- | --- | --- |
| Codex | `~/.agents/skills/` | Git 仓库根目录下的 `.agents/skills/` |
| Kimi Code | `~/.agents/skills/`；`$KIMI_CODE_HOME/skills/`（默认 `~/.kimi-code/skills/`） | Git 仓库根目录下的 `.agents/skills/` 或 `.kimi-code/skills/` |

Codex 会自动检测新技能；如果没有显示，重启 Codex。显式调用方式：

```text
$llm-questioning-framework 帮我把“如何做副业”改写成可执行、可评估的提问。
```

官方说明：[OpenAI Codex Skills 文档](https://developers.openai.com/codex/skills/)。

Kimi Code 会自动重新加载技能目录；如果没有显示，启动新会话。显式调用方式：

```text
/skill:llm-questioning-framework 帮我把“如何做副业”改写成可执行、可评估的提问。
```

官方说明：[Kimi Code Agent Skills 文档](https://www.kimi.com/code/docs/en/kimi-code-cli/customization/skills.html)。

### npx 与 npm install 的区别

这个 Skill 是包含 `SKILL.md` 的能力包，源代码托管在 GitHub，不是独立的 JavaScript 依赖或 npm 包。

`npx skills add` 会通过 npx 运行专门的 skills CLI，由 CLI 下载并配置 Skill；单独执行 `npm install` 不会完成 CodeBuddy、Codex 或 Kimi Code 的 Skill 安装。没有 Node.js 或不愿使用 CLI 时，可以直接使用 ZIP。

对于另一台电脑，推荐流程是：

```text
支持 skills CLI 的工具：npx skills add lansing001/personal-skills --skill llm-questioning-framework --global
CodeBuddy：下载 ZIP → 设置 → Skills → 导入 Skill → 选择 ZIP
Codex / Kimi Code 手动安装：下载 ZIP → 解压到 ~/.agents/skills/ → 按各自语法调用
```

## 使用方式

安装后，可以通过各工具支持的显式调用语法使用 Skill，也可以直接用自然语言描述需求。

CodeBuddy 示例：

```text
/llm-questioning-framework 帮我把“如何做副业”改写成可执行、可评估的提问。
```

```text
我对向量数据库不了解。先帮我建立知识地图，再告诉我应该掌握哪些术语、搜索哪些资料。
```

```text
请审查下面这段 AI 回答，区分事实、推断和假设，并给出支持结论与反对结论的最强论证。
```

简单任务不会机械套用全部步骤；复杂或高风险任务可以要求完整执行问题框定、任务路由和结论复审。

## 文件结构

```text
llm-questioning-framework/
├── SKILL.md   # Skill 元数据、工作流和提示词模板
└── README.md  # 功能、下载、安装和使用说明
```

## 更新与卸载

- **CodeBuddy 更新**：下载新版 ZIP，在 Skills 管理页面重新导入；如果无法覆盖同名 Skill，先备份自定义修改，再移除旧版并导入新版。
- **Codex / Kimi Code 更新**：备份自定义修改后，将新版 ZIP 解压并覆盖原安装目录。
- **CodeBuddy 卸载**：在 Skills 管理页面禁用或移除 `llm-questioning-framework`；项目级副本可从 `.codebuddy/skills/` 中移除。
- **Codex / Kimi Code 卸载**：从实际使用的 `.agents/skills/` 或 `.kimi-code/skills/` 中移除 `llm-questioning-framework` 目录。

## 发布到其他电脑

- 公开仓库：[lansing001/personal-skills](https://github.com/lansing001/personal-skills)。
- 最新 ZIP：[GitHub Releases 下载地址](https://github.com/lansing001/personal-skills/releases/latest/download/llm-questioning-framework.zip)。

其他电脑无需克隆整个仓库。下载 ZIP 后，CodeBuddy 使用导入功能，Codex 和 Kimi Code 解压到各自的 Skills 扫描目录。维护者更新 Release 时保持附件名 `llm-questioning-framework.zip` 不变，上述最新版本下载地址即可继续使用。

## 内容来源

提炼自微信公众号文章：[《如何正确地向大模型提问》](https://mp.weixin.qq.com/s/ODwTBSoTrAhOPMIQdvzkjg)。
