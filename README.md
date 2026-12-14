# Shell Safety / Shell 安全

`shell-safety` 是一个 Codex Skill，用于减少 PowerShell、SSH、Bash、POSIX sh、archive、文件传输与 container 启动链中的跨平台执行错误。

权威 package 位于 `skills/shell-safety/`，用户级安装位置为 `~/.agents/skills/shell-safety`；源码与独立安装镜像分离，源码修改不会自动覆盖安装。历史 tag/Release 保留各自的原始制品身份。

它把源码解析、参数绑定、制品字节、远端解释器和真实运行拆成独立 gate，帮助在进入高风险运行前发现 parameter set、quoting、EOL、shebang、checksum、entrypoint 和 exit code 问题。

项目为什么存在、成功结果、范围与非目标见 [项目蓝图](docs/blueprint.md)。

## 使用方式

在适用任务中使用：

```text
$shell-safety
```

典型场景包括：

- PowerShell 调用 SSH、SCP、Docker、WSL 或 Linux shell；
- Windows 上生成的脚本或 archive 上传后在 Linux 失败；
- `bash` 与 `/bin/sh` dialect 混用；
- native command 的 argv、`$LASTEXITCODE` 或多层 quoting 不可靠；
- 用户希望双击 PS1 或以 PS1 为入口的交互工具，需要保留脚本身份并正确配置 PowerShell 7 快捷方式；
- Compose、wrapper 与 image entrypoint 的主进程 owner 不唯一。
- 已授权 Windows → SSH → Linux/FNOS sudo 动作需要每次使用独立 WPF 遮蔽输入，且不能让密码进入 queued PTY、terminal history、argv、environment 或文件。

一次性 sudo 路径先生成 exact action digest，取得对应 action-time authorization 后，才在固定 PowerShell 7 STA session 中显示 `PasswordBox.SecurePassword` GUI。GUI 前后都会复核 destination、absolute target argv、SSH/helper、`known_hosts`、可选 identity metadata 与 `MaxOutputBytes`；任何漂移、cancel、mismatch、GUI/SSH 前置失败、输出超限或 protocol 不完整都停止，不回退到普通终端或持久 SecretStore。具体合同与示例见 [中文操作参考](skills/shell-safety/references/zh-CN.md#6-一次性-sudo-遮蔽输入)。

规范源码支持显式可选 `HostKeyAlias`，将已核对的安全 token 原样绑定到 digest、GUI 确认及 SSH argv，保留 `-F NUL` 下的 host-key 查询身份；未传入保持原合同。值域与停止条件见 [HostKeyAlias 合同](skills/shell-safety/references/zh-CN.md#显式-hostkeyalias)。

双击 PS1 的普通消费项目优先使用 `.lnk` 直接启动经核验的 PowerShell 7，沿用项目明确绑定；未绑定时有界发现入口，不把本仓维护路径当成唯一合法位置。覆盖前保留旧快捷方式恢复副本，保存后回读四字段；配置通过不代表业务启动成功。具体规则见 [双击交互启动合同](skills/shell-safety/references/zh-CN.md#7-windows-双击交互启动)。

对话框采用 680×600 布局、折叠技术详情和滚动，支持绑定摘要的 `ActionTitle`/`ActionDescription`；第一框 Tab 到第二框，第二框 Enter 确认，Esc 取消。输入时提供非空/一致性反馈，只有两次非空且一致才允许确认；有误时留窗修正。不提供眼睛按钮。假口令交互预览命令见 [对话框说明](skills/shell-safety/references/zh-CN.md#原版对话框布局与键盘)。

## 项目结构

- `skills/shell-safety/`：权威 Skill package。
- `skills/shell-safety/scripts/Test-PowerShellSyntax.ps1`：官方 PowerShell AST Parser 的安全薄适配器，提供精确收集、计数、ReparsePoint、Text/Json 与稳定退出码。
- `skills/shell-safety/scripts/Test-ShellSyntax.ps1`：Bash/sh parser 的 backend-aware 薄适配器，提供 dialect、identity、path-domain、Text/Json 与条件式 ShellCheck。
- `skills/shell-safety/scripts/Invoke-MaskedSudoOverSsh.psm1`：action digest、WPF 双输入、结构化 SSH argv、短暂内存传输与三层结果编排。
- `skills/shell-safety/scripts/Invoke-MaskedSudoOverSsh.Remote.sh`：不保存密码的 remote FIFO protocol helper；把 sudo 与 target 输出、退出码分层，对每个流执行硬上限并精确清理工作根。
- `skills/shell-safety/references/windows-bootstrap.md`：缺少固定 PowerShell 7 入口时按需读取的一次性引导边界。
- `tests/Test-PowerShellSyntax.Tests.ps1`：使用 Pester 和临时夹具验证子进程身份、路径清单、解析与退出码。
- `tests/Test-ShellSyntax.Tests.ps1`：覆盖 Bash/sh dialect、backend、identity、工具缺失和输出合同的 Pester fixtures。
- `tests/Test-ConsumerDepth.Tests.ps1`：离线验证消费者角色、授权深度、Target gate 与 portable package 引用边界。
- `tests/Test-MaskedSudoOverSsh.Tests.ps1`：使用 synthetic sentinel、fake sudo 与 target fixture 验证 GUI/identity gate、零泄漏、分层协议、状态文件 ownership、输出上限和 cleanup。
- `tests/Invoke-Pester.ps1`：断言 Pester expected/actual/failure count 的项目级 runner。
- `docs/blueprint.md`：项目意图、成功结果、范围、长期约束与更新触发的共享权威。
- `docs/consumer-forward-test-plan.md`：可提交的项目级测试证据；包含代表性 task reference，但不进入 portable Skill package。
- `DESIGN.md`：设计与 authority 边界。
- `docs/architecture.md`：多层执行模型和验证顺序。
- `DEVLOG.md`：本地踩坑与维护证据，Git ignored。
- `TODO.md`：本地当前行动，Git ignored。

## 当前限制

2026-10-28 验收的独立安装快照为 `shell-safety`，8 文件、106870 bytes，与当时源码逐字节及 SHA-256 一致。后续[日常验证摘要](skills/shell-safety/SKILL.md#日常快速模式默认)和[中文参考](skills/shell-safety/references/zh-CN.md#2-powershell-adapter)修订仅在源码，尚未同步安装。已有聊天可能缓存旧指令。安装与加载证据见[架构说明](docs/architecture.md#状态与用途)。

在 Windows 的 Codex 会话中，工具外层和验证器可能使用不同的 PowerShell。按[解释器合同](docs/architecture.md#解释器合同)核对实际进程、参数和退出码。工具获准执行后，仍须检查验证结果。

本次新 identifier/路径通过 `main` 交付；历史 `v1.1.0` 固定提交 `04c437eeac4ff8d4f5d14340d5aa56e6a0ec69ba`，归档仍使用旧 `powershell-bash-safety` 包路径，不包含 `skills/shell-safety/`，不能把旧 tag/资产称为新 ID 版本。固定制品身份、导出/验证、显式更新与回退流程见 [架构说明](docs/architecture.md#固定版本交付与更新回退)。

- Skill 只提供防错与验证方法，不授予远程写入、部署、服务中断、凭据读取或生产执行权限。
- parser PASS 不等于 package、transport 或 runtime PASS。
- 用户级已安装副本是独立 mirror；源码变化不会自动安装。
- PSScriptAnalyzer 是可选增强；不可用时明确 `NOT_RUN`，不由 syntax adapter 安装。Pester 与编辑器实时诊断都不替代官方 AST gate。
- 本 Skill 维护验证器及一次性 sudo 安全链固定调用 `C:\Program Files\PowerShell\7\pwsh.exe`；普通消费项目的双击入口遵守上述合同。PowerShell 7、Starship、Pastel Powerline、NFM、Profile、PATH 与终端设置均是独立 action-time milestone，本 Skill 不自动执行这些变更。
- 默认 Fast 只验证受影响文件；Milestone 条件增加 lint/tests；Target 仅在发布、部署或明确目标兼容性需求时进入。Git Bash PASS 不是 Linux/FNOS/container PASS。
- 消费者角色不会自动扩大验证深度：实施者默认 Fast、按相关变化进入 Milestone；只读审查者不继承 fixture、Target 或运维执行权限。
- 一次性 sudo helper 不授予 action-time authorization，也不证明真实 GUI foreground、SSH authentication、sudo policy 或 target runtime；已有 Windows 本地 synthetic 与安装加载证据不能替代这些 `NOT_VERIFIED` 的 Target 层。
- GUI 只减少屏幕回显与意外 history 记录；值仍短暂存在当前用户进程内存并经 SSH encrypted channel 传输。需要 inherited stdin 的 target command 不受支持。
