# 宿主兼容性与能力分层

## 标准与最低条件

采用 [Agent Skills](https://agentskills.io/specification) 的核心交集：目录 `kha-orchestrator/SKILL.md`、YAML frontmatter 的 `name`、`description`、普通 Markdown 和相对路径 references。**无专有 hooks、agent 字段、shell 工具名、MCP server 依赖**。`compatibility`/`metadata` 是标准可选项；极少数旧版解析器若不接受，可删除可选 frontmatter，但不要破坏必选 `name`/`description`。

执行有四层不同的能力，不可混为一谈：

1. **发现**：能否扫描 Skill 目录并列出技能。
2. **加载**：能否读取 `SKILL.md` 和引用的相对路径文档。
3. **执行**：Agent 是否具有合适的终端/进程调用工具并能找到 `kha` 二进制。
4. **连接**：该执行容器/系统是否允许连接 KHA API、持有合法授权且可以承担费用。

仅满足前两项是“说明文档可读”，不代表能运行 KHA。

## 当前核对的目录

| Host | Project root | User root | Notes |
|---|---|---|---|
| Codex | `.agents/skills/kha-orchestrator` | `~/.agents/skills/kha-orchestrator` | 用户可通过 AGENTS.md 短规则提高评估频率 |
| DeepSeek Harness / DSH | `.agents/skills/kha-orchestrator` 或 `.dsh/skills/kha-orchestrator` | `~/.agents/skills/kha-orchestrator` 或 `~/.dsh/skills/kha-orchestrator` | 具体 dsh preset 和 provider 可能改变优先级 |
| Claude Code (local) | `.claude/skills/kha-orchestrator` | `~/.claude/skills/kha-orchestrator` | 本机 Claude Code 与 Claude 云端聊天的文件系统不通用 |
| Google Antigravity | `.agents/skills/kha-orchestrator` | `~/.gemini/config/skills/kha-orchestrator` 或 `~/.agents/skills/kha-orchestrator` | 若宿主启用 pre-tool hook（如强制经由 `fastsh` MCP 执行命令），`kha` 调用需走合规 MCP 通道；子代理未必自动继承宿主 MCP |
| Cursor | `.cursor/skills/kha-orchestrator` 或 `.agents/skills/kha-orchestrator` | `~/.cursor/skills/kha-orchestrator` 或 `~/.agents/skills/kha-orchestrator` | 只保留一份规范路径防漂移；IDE 禁网沙箱下不可调用云端 KHA |
| Gemini CLI | `.gemini/skills/kha-orchestrator` 或 `.agents/skills/kha-orchestrator` | `~/.gemini/skills/kha-orchestrator` 或 `~/.agents/skills/kha-orchestrator` | 以所用 Gemini CLI 版本实际扫描目录与沙箱网络策略为准 |
| OpenCode | `.opencode/skills/kha-orchestrator` 或 `.agents/skills/kha-orchestrator` | `~/.config/opencode/skills/kha-orchestrator` 或 `~/.agents/skills/kha-orchestrator` | 需确认当前 agent 配置具有终端与外网权限 |
| Other hosts | 查其官方 Skill discovery paths | 同左 | 若不兼容 Agent Skills，则需人工/适配层读取正文 |

## Windows 与跨环境 CLI / MCP 注意事项

- **Python 脚本调用（Windows `py -3`）**：本技能自带的校验与安装脚本（`scripts/validate_skill.py`、`scripts/install.py`）在 Windows 上应优先使用 `py -3`（例如 `py -3 scripts/validate_skill.py`），以避开 `python` 指向 Microsoft Store 空别名或 `python3` 未配置的问题；macOS / Linux 使用 `python3`。
- **Shell 与沙箱链路隔离**：`kha` CLI 的二进制位置、登录态和外网权限高度依赖**实际执行命令的环境**（例如 Windows 原生 PowerShell、WSL、MCP 沙箱或容器之间的 `PATH` 与凭证目录相互独立）。务必在当前真正执行工具的同一链路上运行 `kha version` 与 `kha whoami` 验证，不得拿宿主机外部终端的状态推论沙箱内部可用。
- **Pre-Tool Hook 与沙箱边界**：若工作区设置了 pre-tool hook（如拦截原生终端工具并要求改走 `fastsh` MCP），禁止试图绕过 hook；在合规通道内确认 `kha` 可用性与外网策略，无网络/未鉴权时如实回退至 `LOCAL`。

## 官方 kha Skill 需要单独处理

`kha install-skill -g` 的默认根目录 `~/.agents/skills/kha/` 对 Codex/DSH 常见配置可见，但**Claude Code 默认不扫描这个目录**。在 Claude Code 上，使用 `kha install-skill --dir` 将官方 `kha` 包安装到 `~/.claude/skills` 或让其读取相应文档；先通过本机 `kha install-skill --help` 检查 `--dir` 参数含义。两个技能目录分别为 `kha/` 与 `kha-orchestrator/`，不能相互覆盖。

## 激活与优先级

- 各宿主的自动触发都依赖描述匹配、会话上下文与宿主版本，**不能保证“每个任务都提醒自己”**。
- 需更多主动性时，在宿主的常驻指令里添加一条“遇到合适的复杂任务先评估 kha-orchestrator”，不是“一定要执行”。参阅 `adapters/`。
- 受更高优先级用户/系统规则、无网络、安全沙箱、组织政策限制时，本 Skill 不能越权调用 CLI。
- `.agents/skills` 与 `.dsh/skills` 同名部署时可能发生优先级覆盖；优先部署**同一版本的一份**，减少漂移。

## 已核对文档

- https://agentskills.io/specification
- https://developers.openai.com/api/reference/cli
- https://code.claude.com/docs/en/skills
- https://omdsh.agi.fans/docs/skills-and-mcp/
- https://dsh-cc.github.io/guide/skills

