<p align="right">
  <a href="./README.md">English</a> | <a href="./README.ko.md">한국어</a> | <strong>简体中文</strong>
</p>

> 本文译自[英文版](./README.md)。如有差异，以英文版为准。基准：`README.md` @ `ed90745`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="pr-quorum" width="240">
  </picture>
</p>

pr-quorum 是一款 Claude Code 插件：由多个 Claude 会话评审 GitHub PR，核实问题是否真的修好，并可自动合并低风险 PR。

## 设计初衷与实测结果

AI 写代码的速度超过了人工核验的速度。pr-quorum 先于人阅读每个 PR，并在作者落实评审意见后，核实问题是否真的修好。

quorum（法定人数）是指会议作出决定所需的[最低出席人数](https://www.law.cornell.edu/wex/quorum)。用在这里，意思是单个会话的判断不足以合并一个 PR：四名评审员分别从不同维度评审，PR 还要通过两道关卡，pr-quorum 才会合并。如果首次评审没有评审员参与，pr-quorum 会把 PR 交给人处理。这里没有投票，只要还有一条指出必改缺陷的评论未关闭，就不会合并。

| 要解决的问题 | pr-quorum 的做法 | 运行记录显示的结果 |
|---|---|---|
| AI 所写代码的缺陷，应先于人发现 | 在 Stage 1，由四名评审员评审 PR | 200 个 PR 的首次评审共留下 804 条行内意见，大多为 `minor` 或 `nit`，有 14 个 PR 出现 `major` 意见 |
| “已修复”只是作者的说法 | Stage 2 将每条评论与修复提交对照 | 890 条评论中有 34 条（涉及 30 个 PR）起初未通过，再次修复后通过。其中 1 条通过提交核实：作者称已替换的字符仍在，到下一个提交才消失 |
| 修复可能破坏其他地方 | Stage 2 查找修复引入的缺陷，Stage 3 重新运行构建和测试 | Stage 2 发现 8 个由修复引入的 `major` 缺陷（涉及 8 个 PR，大多在测试中），均在合并前再次修复。其中 1 个通过构建核实：构建先失败，再次修复后通过 |
| 说不清一个 PR 是怎样核验的 | 每次运行都保存评审意见和判定 | 3 个仓库的 252 次运行（2026-08-20 至 11-27）留有记录 |

前三行来自运行次数最多的仓库。除上述 2 例外，判定和严重程度均由 Claude 给出。这些记录无法说明遗漏了多少缺陷，也无法说明 pr-quorum 是否比其他评审工具发现得更多。

<p align="center">
  <img src="assets/review-summary-zh-CN.png" alt="机器人在 PR #69 上留下的评审总结" width="49%">
  <img src="assets/inline-comment-zh-CN.png" alt="PR #69 的行内评论与后续判定" width="49%">
</p>

上图是机器人对 PR #69 的评审。评审使用 PR 所用的语言。

**费用与时间：** 在运行次数最多的仓库中，195 条使用 Sonnet 并运行到 Stage 3 的链路，Claude 用量中位数为 $7.0（中间 80%：$4.2–10.1），耗时中位数为 20 分钟（12–33 分钟）。在另一个仓库中，21 条链路的费用为 $1.4–19.3，其中 7 条未计入 Stage 1。另外还需要一个供机器人使用的 GitHub 账号和一台常开机器。

## 为什么这样设计

| 设计 | 理由 | 依据与实测效果 |
|---|---|---|
| 四名评审员分担评审维度：设计与数据、并发与故障、接口与性能、测试与可维护性，互不知晓彼此结果 | 每名评审员要看的内容更少，一人的失误也不会影响其他人。每个适用的维度都要给出判定，漏看的维度会显露出来 | Anthropic 建议[每个考量点单独调用一次](https://www.anthropic.com/engineering/building-effective-agents)，并[为每个评估维度单设评审](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)。但 2026 年的两项研究（[代码评审](https://arxiv.org/abs/2611.23283)和[补丁检验](https://arxiv.org/abs/2511.16708)）发现，拆分角色并不比单个智能体更好。pr-quorum 尚未做过对比测量 |
| 质询者打开代码，尝试推翻严重的意见；三名核验者再检查一遍评审 | 提出意见的会话不应自己确认自己的意见 | LLM [在没有外部反馈时难以纠正自己的推理](https://arxiv.org/abs/2310.01798)。这一步能去掉多少错误意见，尚未测量 |
| 每条意见附依据，并标注四个等级之一（`critical`、`major`、`minor`、`nit`）。评审不打总分 | 作者能直接看出哪些必须修改，也没有分数可争 | Google 建议[标明评论的严重程度](https://google.github.io/eng-practices/review/reviewer/comments.html)。效果尚未测量 |
| 在评审之外，由脚本而非 LLM 为 PR 的合并风险打 0–100 分，依据是改动了哪些文件、改动多少 | 同一个 diff 应当始终得到同样的分数 | LLM 的评分[每次运行都可能不同](https://arxiv.org/abs/2405.01724)。重新计算 173 条有记录的分数，结果全部相同。在 573 个已合并的 PR（含未经 pr-quorum 评审的）中，后来被查明是修复 PR 起因的，`low` 有 259 个中的 13 个（5.0%），`medium` 及以上有 314 个中的 24 个（7.6%）。差距太小，不能排除偶然，因此 `low` 并不代表安全 |

评审员都是 Claude，可能漏掉同样的缺陷。各出处的引文和局限见 [`docs/criteria-sources.md`](docs/criteria-sources.md#where-the-design-choices-come-from)（英文）。

## 工作方式

在 PR 上将机器人账号设为评审人，其余流程自动运行。

| 阶段 | 做什么 |
|---|---|
| Stage 1 · review | 四名评审员评审 PR，质询者复核 `critical`/`major` 意见，三名核验者检查依据、引文以及作者可能提出的异议。机器人发布一条总结和若干行内评论 |
| 作者 | 独立会话修改代码，用你的 gh 账号推送到 PR 分支。不会强制推送、合并或批准 |
| Stage 2 · followup | 在每个讨论串中回复 `addressed`(已落实)、`partial`(部分落实)、`not-addressed`(未落实) 或 `regressed`(修复引入新缺陷) |
| Stage 3 · measured | 在修复后的提交上重新运行构建和测试，并查找评审遗漏的缺陷 |
| 关卡 | 合并关卡检查 blocking 评论、测试和 CI。随后风险关卡为 PR 打 0–100 分 |

```mermaid
flowchart TD
  G(["作者循环<br/>结束后"]) --> MG{"合并关卡<br/>未关闭 blocking 0<br/>regressed 0<br/>无测试失败<br/>CI 通过<br/>已评审 head"}
  MG -- "否" --> B[blocked]
  MG -- "遗漏或原有的<br/>critical/major，<br/>或 Stage 1 无评审员" --> H
  MG -- "是" --> RG{"风险关卡<br/>0–100 分"}
  RG -- "low (0–14)" --> A{"auto_merge"}
  A -- true --> M["merged"]
  A -- "false (默认)" --> R["ready<br/>由人合并"]
  RG -- "medium 及以上" --> H["needs-human<br/>由人评审<br/>并合并"]
```

风险分不评价代码质量。涉及身份验证、密钥、CI、构建脚本、工具自身，或 `repos.<name>.always_human` 所列路径的 PR 不会自动合并。

改动超过 50 个文件或 3,000 行的 PR，以及来自 fork 的 PR，会在 Stage 1 之前被搁置。

详细规则（英文）：[阶段](rules/01-stages.md) · [等级与依据](rules/00-criteria.md) · [评审员](rules/02-judges.md) · [风险分](rules/03-risk.md) · [标准的出处](docs/criteria-sources.md)

## 环境要求

- macOS，或 Linux（含 WSL2）。不支持 Windows 原生环境
- [Claude Code](https://code.claude.com/docs) 2.1.257 或更高版本、以你自己的账号登录的 `gh`、`jq`、`git` 2.31 或更高版本
- Linux 上需要 `bwrap`(bubblewrap)，用于构建沙箱
- 一个单独的 GitHub 机器人账号（[配置 §1](#1-机器人账号)）
- 一台常开机器，watcher 和链路都在上面运行
- github.com 上的仓库。不支持 GitHub Enterprise Server 和 ghe.com

## 安装

链路从克隆目录运行。下文的 `<plugin-dir>` 是该目录的绝对路径，不能包含 `|` 或 `&`。

```bash
git clone https://github.com/thswlsqls/pr-quorum.git <plugin-dir>
```

让这个克隆保持在 main，在另一个克隆或 worktree 中修改工具，以免改到一半的工具用于真实评审。

如需在平时的 Claude Code 会话中也调用这些技能，请安装插件。链路不使用这份安装。

```
/plugin marketplace add thswlsqls/pr-quorum
/plugin install pr-quorum@pr-quorum
```

## 配置

### 1. 机器人账号

创建你自己的 GitHub 机器人账号。它只发布评审和评论，不会批准或请求更改。

- 在每个仓库中将它邀请为 **collaborator**，并以机器人身份接受邀请。在组织仓库中授予 **read**。在个人账号的仓库中，GitHub 会给每个 collaborator 写权限，因此机器人的 token 可以推送：只把它放在 token 文件里
- 为它创建 classic PAT：公开仓库用 scope `public_repo`，私有仓库用 `repo`

### 2. Token 文件

```bash
mkdir -p ~/.config/pr-quorum
cat > ~/.config/pr-quorum/bot.env <<'ENV'
PR_QUORUM_BOT_TOKEN=<bot-PAT>
ENV
chmod 600 ~/.config/pr-quorum/bot.env
```

切勿提交此文件。运行 `<plugin-dir>/scripts/pr-quorum.sh whoami` 可查看 token 所属账号。

### 3. `~/.pr-quorum/config.json`

```bash
<plugin-dir>/scripts/doctor.sh --init <repo-path>
```

`<repo-path>` 是你的仓库的本地克隆。该命令根据 [`templates/config.json`](templates/config.json) 填写 `config.json`，创建示例 profile、`learnings.md`（评审会话读取的经验）和 `human-labels.md`（你对机器人评论的评分），然后运行检查。已有文件不会被覆盖。要添加仓库或修改键，请编辑 `config.json`。

| 键 | 含义 |
|---|---|
| `owner` | 你的 GitHub 登录名，也是 `repos` 下各仓库的默认所有者 |
| `bot` | 机器人登录名，必须与 token 的账号一致 |
| `auto_merge` | 链路是否合并通过两道关卡的 PR。默认 `false`。开启前，请核对 [`rules/03-risk.md`](rules/03-risk.md) 和 [`scripts/risk.jq`](scripts/risk.jq) 中的路径模式是否适合你的仓库 |
| `require_tests` | `true`：测试必须测得 `pass`。默认 `false`：只要之前没有失败，`not measured` 也能通过 |
| `ci_clears_test_fail` | `true`：同一 head 的 CI 全部通过时，用该结果替换作者会话记录的测试 `fail`。PR 修改了 CI 定义时不适用。默认 `false` |
| `ci_test_checks` | 应用 `ci_clears_test_fail` 前必须通过的检查。默认 `[]`：只看全部检查是否通过 |
| `ci_protected_paths` | 正则表达式，用于增加路径：PR 改动这些路径时不应用 `ci_clears_test_fail`。请填入工作流运行的脚本。默认 `[]` |
| `mcp` | `false`：会话不连接 MCP 服务器。默认 `true`：连接第三方文档服务器 context7 |
| `trust` | 为谁的 PR 运行链路：`authors`（登录名）或 `associations`（GitHub `author_association` 的值）。默认仅限仓库所有者 |
| `repos` | 每个仓库的克隆绝对路径（`path`，不能含 `*` 或 `[`）和 profile（`profile`） |
| `repos.<name>.owner` | 与顶层 `owner` 不同时的所有者。组织仓库需要设置 |
| `repos.<name>.commands` | `build`、`test`、`lint` 命令。默认自动识别 Gradle 或 npm。npm 的默认测试是 TypeScript 类型检查，其他仓库请设置 `commands.test` |
| `repos.<name>.required_checks` | 通过合并关卡前，PR head 上必须有的检查。默认 `[]`：没有任何 CI 检查的 head 也会通过，因此 CI 必须运行的仓库请设置此项 |
| `repos.<name>.always_human` | 始终交由人处理的路径前缀（不支持 glob） |
| `repos.<name>.peers` | 该仓库的会话可以读取的其他已配置仓库；`[]` 表示没有。默认全部 |
| `repos.<name>.cleanup_local` | `true`：watcher 还会删除已合并 PR 的其他 worktree 和本地分支，包括 Git 忽略的文件。未提交或未合并的工作会保留 |
| `build.sandbox` | `"require"`（默认）：构建在操作系统沙箱中运行。`"off"`：不使用沙箱，用于需要 Docker、钥匙串或 registry 凭据的构建 |
| `build.env_passthrough` | 构建额外保留的环境变量。名称像凭据的会被拒绝。默认 `[]` |
| `limits` | 每个步骤（`stage1`、`stage2`、`stage3`、`author`）的 `budget_usd` 和 `timeout_min`，以及 `stage1.max_rounds`（默认 5）。未设置费用或时间键时没有上限 |
| `models` | `session`、`subagent` 和 `effort`。默认模型为 `claude-sonnet-5-5`；`""` 表示使用 Claude Code 的默认值 |

### 4. Profile

Profile 定义评审维度和每名评审员的关注点。填写 `~/.pr-quorum/profiles/generic.md` 中的 `<fill in>` 行；也可以把 [`backend.md`](examples/profiles/backend.md)（Spring Boot）或 [`frontend.md`](examples/profiles/frontend.md)（Next.js）复制到同一目录，并相应修改 `profile`。

仓库中的可选文件：

- 根目录的 `REVIEW.md` 可添加评审规则，例如要跳过的路径。它从 base 提交读取，不读取 PR 自身的改动（[示例](examples/REVIEW.md)）
- `.github/` 下的 [`pull_request_template.md`](examples/pull_request_template.md) 询问如何测试、可能破坏什么、如何回退

然后运行 `<plugin-dir>/scripts/doctor.sh`。它逐行输出检查结果，只要有一行 `FAIL` 就以 exit 2 结束。

### 5. Watcher（可选）

Watcher 每 60 秒查找一次发给机器人的评审请求，每次运行一条链路。没有它时，请[手动运行链路](#手动运行链路)。以下命令会记录当前 shell 的 `PATH`，请在能使用 `claude`、`gh`、`jq` 和 `git` 的 shell 中运行。

macOS：

```bash
<plugin-dir>/scripts/watch.sh --plist > ~/Library/LaunchAgents/io.github.thswlsqls.pr-quorum.plist
launchctl load ~/Library/LaunchAgents/io.github.thswlsqls.pr-quorum.plist
```

Linux：用 `crontab -e` 添加以下命令输出的内容。

```bash
<plugin-dir>/scripts/watch.sh --cron
```

- **用 systemd 代替 cron**：用同时设置 `OnBootSec=1min` 和 `OnUnitActiveSec=1min` 的 timer 启动 `Type=oneshot` 服务。在服务中设置 `PATH`；用户 timer 还需运行 `loginctl enable-linger`
- **WSL2**：在 `/etc/wsl.conf` 的 `[boot]` 下设置 `systemd=true`，在 `%UserProfile%\.wslconfig` 的 `[general]` 下设置 `instanceIdleTimeout=-1`。登录时用任务计划程序启动发行版，并防止 Windows 休眠

如需只测试一次，请运行 `<plugin-dir>/scripts/watch.sh --once`。

## 用法

`<repo>` 是 `config.json` 中 `repos` 下的仓库名，`<pr>` 是 PR 编号。

### 评审 PR

以非草稿状态打开 PR，并将机器人账号设为评审人。链路会在一分钟内启动。查看进度：

```bash
tail -f ~/Library/Logs/pr-quorum-watch.log   # cron: ~/.pr-quorum/watch.log
jq '{status, chain}' ~/.pr-quorum/runs/<repo>-pr<pr>/meta.json
```

| 最终状态 | 含义 | 该做什么 |
|---|---|---|
| `merged` | 在 `auto_merge: true` 下通过两道关卡 | 无 |
| `ready` | 通过两道关卡，但 `auto_merge` 已关闭 | 自行合并 |
| `needs-human` | 风险为 `medium` 或更高，发现遗漏或原有的 `critical`/`major` 缺陷，或 Stage 1 没有运行评审员 | 自行评审并决定 |
| `blocked` | 合并关卡未通过、合并冲突、达到 `limits` 上限、head 变动，或会话没有留下记录 | 按机器人评论中的原因处理，然后重新运行链路 |

### 手动运行链路

链路会从停下的地方继续。

```bash
<plugin-dir>/scripts/chain.sh <repo> <pr>
```

### 只运行一个阶段

运行过一次 `chain.sh` 后，用与链路相同的权限启动 Claude Code：

```bash
claude --settings ~/.pr-quorum/settings.json --setting-sources "" --plugin-dir <plugin-dir> \
  --permission-mode dontAsk --mcp-config <plugin-dir>/mcp.json --strict-mcp-config
```

```
/pr-quorum:review stage1 <repo> <pr>
/pr-quorum:review stage2 <repo> <pr>
/pr-quorum:review stage3 <repo> <pr>
/pr-quorum:author <repo> <pr>
```

要评审因规模过大而被搁置的 PR，请在 Stage 1 后加上 `--approve`。

### 维护

| 命令 | 何时使用 |
|---|---|
| `git -C <plugin-dir> pull --ff-only` | 更新链路。克隆不会自动更新 |
| `claude plugin update pr-quorum@pr-quorum` | 更新 marketplace 安装 |
| `<plugin-dir>/scripts/doctor.sh` | 完成配置或修改 `config.json` 之后 |
| `<plugin-dir>/scripts/dream.sh [<repo>-pr<N>...]` | 汇总以往运行的经验。由你决定哪些写入 `learnings.md` |
| `<plugin-dir>/scripts/risk-audit.sh <repo> [N]` | 调整自动合并阈值：将已合并 PR 的风险分与之后的修复和 revert 并列显示 |
| `<plugin-dir>/scripts/selftest.sh` | 修改关卡脚本之后 |

变更记录见 [`CHANGELOG.md`](CHANGELOG.md)。

## 故障排查

| 现象 | 该做什么 |
|---|---|
| Watcher 日志：`error — search failed (<owner>): …` | 运行 `doctor.sh`。在 `bot.env` 中更换过期的 token，或等待速率限制解除 |
| Watcher 日志：`warning — search for <owner> hit --limit 100` | 超过 100 条的请求可能被遗漏。从陈旧的 PR 中移除机器人 |
| Watcher 日志：`skip <repo>#<pr> — author is not trusted …`，或 `chain.sh` 以同样原因 exit 3 | 如果你信任此人，将其登录名加入 `trust.authors` |
| `blocked`，并显示 `budget cap $… reached` 或 `wall-clock cap of … min reached` | 提高上限后重新运行链路。如果 Stage 1 仍被锁定，运行 `<plugin-dir>/scripts/pr-quorum.sh unlock <repo> <pr>` |
| Stage 3 将构建或测试报告为 `not measured` | 设置 `repos.<name>.commands` |
| `GH_HOST=… — pr-quorum supports only github.com` | 在 watcher 和链路的运行环境中取消设置 `GH_HOST` |

## 安全

- 受信任作者的 PR 文本会进入以你的账号推送和合并的会话，因此只信任你愿意授予这种权限的人。对于组织，请优先使用登录名，而不是代表全体成员的 `MEMBER`
- 会话只能使用允许列表中的工具，无法读取 token 文件。评审会话只能通过 `scripts/pr-quorum.sh` 发布内容。作者会话只能通过 `scripts/author-push.sh` 推送，该脚本拒绝强制推送和其他分支
- 测试会运行 PR 可以控制的代码，因此在清空环境变量的操作系统沙箱中运行。沙箱未阻止的内容见 [`docs/harness.md`](docs/harness.md#3-1-build-sandbox) §3-1
- 合并关卡信任作者会话报告的测试结果；只要之前没有失败，`not measured` 也能通过。删除测试文件、增加 skip 标记或减少 assert 行时，会停在 `needs-human`；修改期望值则无法发现
- 每次发布的内容和推送的提交都会扫描 token。只能发现字面匹配，无法发现拆分或编码后的 token
- 代码和 PR 文本通过 Claude Code 发送给 Anthropic。会话还可以查询第三方服务 [context7](https://context7.com)，这些查询不经过 token 扫描；`"mcp": false` 可将其关闭。每个会话都能读取 `config.json` 中的所有仓库，可用 `repos.<name>.peers` 缩小范围

## 贡献

欢迎提交 issue 和 PR。参见 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

## 许可证

[MIT](LICENSE)
