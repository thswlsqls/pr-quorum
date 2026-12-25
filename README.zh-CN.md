<p align="right">
  <a href="./README.md">English</a> | <a href="./README.ko.md">한국어</a> | <strong>简体中文</strong>
</p>

> 本文根据[英文版](./README.md)翻译。如内容存在差异，请以英文版为准。基准：`README.md` @ `4df5972`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="pr-quorum" width="240">
  </picture>
</p>

<p align="center">
  <img src="assets/review-summary-zh-CN.png" alt="机器人在 PR #69 上留下的评审总结" width="49%">
  <img src="assets/inline-comment-zh-CN.png" alt="PR #69 的行内评论与后续判定" width="49%">
</p>

上图展示了机器人在真实 PR #69 上发布的评审。评审使用 PR 所用的语言。Stage 1 提出了 1 条 nitpick 和 2 条肯定意见；Stage 2 将该 nitpick 判定为 `addressed`，Stage 3 未发现遗漏。风险分为 0(`low`)，因此链路完成了合并。

pr-quorum 是一款 Claude Code 插件，使用多个 Claude 会话评审 GitHub PR。作者会话落实评审意见后，后续阶段会核验修复并重新运行构建和测试，最后依据风险分决定是否合并。

会话默认使用 Sonnet。在运行次数最多的仓库中，195 条运行到 Stage 3 的链（2026-11-03 至 21，版本 0.16–0.22）的 Claude 用量中位数为 $7.0，耗时中位数为 20 分钟；中间 80% 的费用为 $4.2–10.1，耗时为 12–33 分钟，最贵的一条为 $15.5。在另一个后端仓库中，更早的 14 条链（2026-10-25 至 27，版本 0.10–0.15）费用为 $1.4–4.4（中位数 $2.7），耗时 4–12 分钟（中位数 8 分钟）。该仓库 2026-10-28 的另外 7 次运行在链路之外执行了 Stage 1；即使不计该阶段，费用仍为 $7.0–19.3，耗时为 12–43 分钟。在该仓库使用 Claude Code 默认模型时，费用为 $11–30，耗时为 19–47 分钟。Sonnet 根据一项基准测试选定：测试包含 3 个 PR 和 6 个预置缺陷，缺陷标签由 Claude 而非人工标注。每个模型各运行一次时，均发现全部 6 个缺陷，单个 PR 的费用约为 $2 对 $15.5。后续 Sonnet 运行发现了 5–6 个缺陷。该样本不足以证明两种模型的评审质量相同。运行此工具需要单独的 GitHub 机器人账号和一台常开机器（参见[环境要求](#环境要求)）。

在 PR 上将机器人账号设为评审人后，其余流程会自动运行。机器人会像人工评审者一样发布一条总结，并在相关代码行添加行内评论。

## 设计初衷与实测结果

AI 写代码的速度超过了人工核验的速度。pr-quorum 的初衷是先于人阅读每个 PR，并在作者落实评审意见后，继续核实问题是否真的修好。

| 要解决的问题 | pr-quorum 的做法 | 运行记录显示的结果 |
|---|---|---|
| “已修复”只是作者的说法 | Stage 2 将每条评论与修复提交逐一对照，未修好的退回 | 在运行次数最多的仓库中，Stage 2 判定了 890 条评论。其中 34 条（涉及 30 个 PR）起初未判为 `addressed`，再次修复后才变为 `addressed`。有 1 条通过提交核实：作者称已替换的字符仍留在该提交中，到下一个提交才消失 |
| 修复可能破坏其他地方 | Stage 2 查找修复引入的缺陷，Stage 3 重新运行构建和测试 | 在同一仓库中，Stage 2 发现了 8 个由修复引入的 `major` 缺陷（涉及 8 个 PR，大多在测试中）。这 8 个缺陷都在合并前再次修复。有 1 个通过构建核实：修复导致测试无法编译，再次修复后构建通过 |
| 说不清一个 PR 是怎样核验的 | 每次运行都会保存评审意见和判定 | 3 个仓库的 252 次运行（2026-08-20 至 11-27）留有记录，上述数字也由这些记录统计得出 |

除通过提交或构建核实的 2 例外，判定和严重程度均由 Claude 给出。这些数字说明，未修好的问题在合并前被发现；但不能说明遗漏了多少缺陷，也不能说明 pr-quorum 比其他评审工具发现得更多。

## 工作方式

| 阶段 | 做什么 |
|---|---|
| Stage 1 · review | 四名评审员分别负责不同的评审维度，并在互不知晓彼此结果的情况下完成评审。质询者对照代码复核 `critical`(严重)/`major`(重大) 意见：不超过 10 条时全部复核；超过 10 条时复核全部 `critical`，并补足至最多 3 条 `major`。三名核验者随后重新检查评审。对于重复出现的缺陷，一条意见会列出 diff 中的所有位置。PR 未引入的缺陷标记为 `pre-existing`，不会阻止合并。总结首先列出 blocking 意见数量。最多运行 `limits.stage1.max_rounds` 轮(模板设为 3，未设置该键时为 5)。此上限由会话遵守，链路只强制执行 `limits` 中的时间和费用上限。 |
| 作者 | 独立会话(`/pr-quorum:author`)负责修改代码，并使用你的 gh 账号推送到 PR 分支。该会话不会强制推送、合并或批准 PR。 |
| Stage 2 · follow-up | 在每个讨论串中使用 `addressed`(已落实)、`partial`(部分落实)、`not-addressed`(未落实) 或 `regressed`(修复引入新缺陷) 作出回复。 |
| Stage 3 · measured | 在修复后的提交上重新运行构建和测试，并查找评审遗漏的缺陷(`P`)。 |

<details>
<summary>Stage 1 · review(评审员 → 质询者 → 核验者)</summary>

```mermaid
flowchart TD
  subgraph J["四名评审员 · 各管一个维度 · 互不共享结果"]
    direction LR
    J1[评审员 1] ~~~ J2[评审员 2] ~~~ J3[评审员 3] ~~~ J4[评审员 4]
  end
  J --> D["按修复方式<br/>去重"]
  D --> C["质询者<br/>复查每条<br/>critical 或<br/>major 意见"]
  C --> DR["总结草稿<br/>+ 评论"]
  DR --> V["三名核验者<br/>检查草稿"]
  V --> X{"退出条件<br/>已收敛、<br/>达到轮数<br/>上限，或<br/>同一处<br/>改写 4 次？"}
  X -- "否" --> J
  X -- "是" --> P(["发布总结<br/>+ 行内评论<br/>未收敛时<br/>列出未满足<br/>的条件"])
```

已收敛：指 [`rules/01-stages.md`](rules/01-stages.md) §4 中的退出条件。轮数上限是 `config.json` 中的 `limits.stage1.max_rounds`，未设置时为 5。

Stage 1 之前，改动超过 50 个文件或 3,000 行的 PR 会被标为 `held-large`，链停在 `blocked`。来自 fork 的 PR 也会以同样方式标为 `held-fork`，并留下一条评论：author 步骤会把修复 push 到 PR 分支，而 fork 的分支在仓库之外。Stage 1 之后，与 main 冲突的 PR 也停在这里。

</details>

<details>
<summary>Stage 2 · followup(每条评论一个判定)</summary>

```mermaid
flowchart TD
  IN(["机器人的评论<br/>+ 修复提交"]) --> L
  subgraph L["四名评审员 · 各管一个视角"]
    direction LR
    L1["L1 修复的<br/>忠实度"] ~~~ L2["L2 准确性、<br/>倒退"] ~~~ L3["L3 文档<br/>与代码一致"] ~~~ L4["L4 倒退<br/>锁定"]
  end
  L --> V{"逐条评论<br/>给出判定"}
  V -- regressed --> C["质询者<br/>复查该判定"]
  V -- "addressed · partial ·<br/>not-addressed" --> D["回复草稿<br/>+ 最多 3 条<br/>新评论"]
  C --> D
  D --> P(["在每个讨论串<br/>回复一次"])
```

作者修复 Stage 1 评论后运行 Stage 2。如果本次修复没有推送任何内容，链路会改为记录一次空 pass。Stage 3 之后，如果作者的第二轮修改产生了推送，Stage 2 会再次运行。

只要仍有 `regressed` 判定，或任一 blocking 评论的最新判定不是 `addressed`，合并关卡就会阻止合并。评审视角见 [`rules/01-stages.md`](rules/01-stages.md) §2-1。

</details>

<details>
<summary>Stage 3 · measured(先测量，再按来源归类缺陷)</summary>

```mermaid
flowchart TD
  IN(["修复后的提交"]) --> S
  subgraph S["并行"]
    direction LR
    J["四名评审员<br/>Stage 1 维度"] ~~~ M["在 worktree 中<br/>构建和测试"]
  end
  S --> C["质询者<br/>核查每条 P<br/>和 critical"]
  C --> O{"每个缺陷<br/>的来源"}
  O -- "P：评审遗漏" --> NP["新的<br/>评审评论"]
  O -- "Q：只修了一部分<br/>N：由修复引入" --> T["在 Stage 2<br/>讨论串中回复"]
  NP --> G{"有 critical<br/>或 major<br/>的 P 吗？"}
  G -- "是" --> H["关卡给出<br/>needs-human"]
  G -- "否" --> OK(["照常进入关卡"])
```

Stage 3 在第一次 Stage 2 之后运行一次。

无法测量的内容报告为 `not measured`。来源分类见 [`rules/01-stages.md`](rules/01-stages.md) §2-2。

</details>

<details>
<summary>合并关卡与风险关卡</summary>

```mermaid
flowchart TD
  G(["作者循环<br/>结束后"]) --> MG{"合并关卡<br/>blocking 0<br/>未关闭 blocking 0 (Stage 2)<br/>regressed 0<br/>无测试失败<br/>CI 通过<br/>已评审 head"}
  MG -- "否" --> B[blocked]
  MG -- "Stage 3 发现<br/>遗漏的<br/>critical/major" --> H
  MG -- "pre-existing<br/>critical/major" --> H
  MG -- "Stage 1<br/>未启动评审员" --> H
  MG -- "是" --> RG{"风险关卡<br/>0–100 分"}
  RG -- "low (0–14)" --> A{"auto_merge"}
  A -- true --> M["merged<br/>(gh pr merge)"]
  A -- "false (默认)" --> R["ready<br/>由人合并"]
  RG -- "medium 及以上" --> H["needs-human<br/>由人评审<br/>并合并"]
```

会话若触及 `limits` 的预算或时间上限，链也会在进入关卡前停在 `blocked`。

</details>

风险关卡根据变更文件及变更规模评分，不评判代码质量。修改认证、密钥、CI、构建脚本或 harness 本身的 PR 会获得较高分数，不会自动合并。修改 `repos.<name>.always_human` 中指定路径的 PR 也按此规则处理。详情见 [`rules/03-risk.md`](rules/03-risk.md)。

## 设计取舍

- **证据分级。** 每条意见必须引用仓库规范文档、官方文档原文、`file:line` 或亲自运行的结果之一。超出证据支撑范围的主张会被剔除([`rules/00-criteria.md`](rules/00-criteria.md) §4)。
- **评审不打分。** 只有 `critical`、`major`、`minor`(轻微)、`nit`(琐碎) 四个等级，并且至少写一条值得肯定之处。
- **已确认的事实固定在 `frozen.md` 中**，没有新证据时各轮不再重复争论。
- **只有评审前声明的局限才能降级。** Stage 2·3 读取保存在 `meta.json` 中的 Stage 1 时的 PR 描述，因此 author 事后补充的局限不会降低等级。
- **一切都可查看。** 规则在 [`rules/`](rules/)，评审员指令在 [`rules/02-judges.md`](rules/02-judges.md)，关卡在 [`scripts/`](scripts/)，逐轮记录在 `~/.pr-quorum/runs/`。

### 标准的出处

评审维度及各维度的边界取自公开的指南，每条规则都不超出其引文所说的范围。

<details>
<summary>出处与引文</summary>

| Harness 规则 | 出处 | 所依据的句子 |
|---|---|---|
| 最先检查设计 — 这是 `R-A` 为第一维度、去重时 J1 优先的原因 | Google, [What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html) | "The most important thing to cover in a review is the overall design of the CL." |
| 将并发单独拆为一个维度(`R-C`) | 同一文档，Functionality 节 | "…if there is some sort of **parallel programming** going on in the CL that could theoretically cause deadlocks or race conditions." |
| 测试维度的判定措辞 — 不是"有没有测试"，而是"代码坏了时测试会不会失败" | 同一文档，Tests 节 | "Will the tests actually fail when the code is broken?" |
| 必须至少写一条值得肯定之处 | 同一文档 Good Things 节 · [Conventional Comments](https://conventionalcomments.org/) | "If you see something nice in the CL, tell the developer…" · "Try to leave at least one of these comments per review." |
| 判定措辞不是"这是否是理想设计"，而是"是否让代码健康度变差" | Google, [The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html) | "reviewers should favor approving a CL once it is in a state where it definitely improves the overall code health of the system being worked on, even if the CL isn't perfect." |
| 没有依据的个人偏好最多只写到 `nitpick` | 同一文档 | "On matters of style, the style guide is the absolute authority. Any purely style point (whitespace, etc.) that is not in the style guide is a matter of personal preference." |
| 评论标签 — `issue (blocking)` · `suggestion` · `nitpick (non-blocking)` · `praise` | [Conventional Comments](https://conventionalcomments.org/) | 原样沿用"标签 + 括号修饰(blocking / non-blocking)"的格式 |
| 安全维度(`R-I`)的第一项是授权缺失的原因 | OWASP, [ASVS 5.0.0](https://github.com/OWASP/ASVS/blob/v5.0.0/5.0/en/0x17-V8-Authorization.md) V8 Authorization, 8.2.2 (Level 1) | "Verify that the application ensures that data-specific access is restricted to consumers with explicit permissions to specific data items to mitigate insecure direct object reference (IDOR) and broken object level authorization (BOLA)." |
| 将令牌或凭据留在日志中视为缺陷的依据 | [同一标准](https://github.com/OWASP/ASVS/blob/v5.0.0/5.0/en/0x25-V16-Security-Logging-and-Error-Handling.md) V16 Security Logging and Error Handling, 16.2.5 (Level 2) | "Verify that when logging sensitive data, the application enforces logging based on the data's protection level. For example, it may not be allowed to log certain data, such as credentials or payment details. Other data, such as session tokens, may only be logged by being hashed or masked, either in full or partially." |

测试维度不咄咄逼人，是因为其依据 *"Ask for unit, integration, or end-to-end tests **as appropriate** for the change."* 给出的是选择。写成"缺少这些测试，所以 blocking"就超出了引文。

Google eng-practices 仓库已归档(最后一次推送 2024-09-19)，上述引文以当时为准。ASVS 不作为检查清单运行：它的大部分要求需要 PR diff 中看不到的配置和运行环境才能判断。

</details>

评审维度的定义见 [`examples/profiles/`](examples/profiles/)。

## 环境要求

- macOS，或 Linux(包括 Windows 上的 WSL2)。脚本为 bash，不调用 macOS 专有命令；只有 `watch.sh --plist` 输出的 LaunchAgent 依赖 macOS。不支持原生 Windows(PowerShell、cmd)
- [Claude Code](https://code.claude.com/docs) 2.1.257 或更高版本、用你自己的账号登录的 `gh`、`jq`、`git` 2.31 或更高版本
- Linux 上需要构建沙箱用的 `bwrap`(bubblewrap)。macOS 自带 `sandbox-exec`
- 一个单独的 GitHub 机器人账号(见[配置](#1-机器人账号))
- 一台常开的机器：watcher 在其上轮询，每条链也在其上无人值守地运行，使用 Sonnet 约 12–33 分钟（中位数 20 分钟），偶尔超过 40 分钟
- github.com 上的仓库。不支持 GitHub Enterprise Server 和 ghe.com
- 默认只运行仓库所有者开的 PR，其余跳过。要运行队友的 PR，把他们加入 `trust.authors` 或 `trust.associations`；组织的仓库需设置 `repos.<name>.owner`([配置 §3](#3-pr-quorumconfigjson))。受信任作者的 PR 描述和 diff 会直接进入以你的 gh 账号推送和合并的会话，所以只信任你愿意让其这样做的人

## 安装

要在日常的 Claude Code 会话中调用技能，从 marketplace 安装：

```
/plugin marketplace add thswlsqls/pr-quorum
/plugin install pr-quorum@pr-quorum
```

无人值守的链路**不使用**这个安装。链路以 `--setting-sources ""` 运行(不会加载用户设置中启用的插件)，并且需要固定路径，所以它用 `--plugin-dir` 加载一个克隆。本文中 `<plugin-dir>` 指该克隆的绝对路径。它不能包含 `|` 或 `&`，`repos.*.path`(配置 §3)不能包含 `*` 或 `[`：它们未经转义就进入权限规则。

```bash
git clone https://github.com/thswlsqls/pr-quorum.git <plugin-dir>
```

让这个克隆停留在 main，在另一个克隆或 worktree 中修改 harness，避免改到一半的 harness 跑真实评审。

## 配置

pr-quorum 存放文件的位置：

```text
~/.config/pr-quorum/bot.env          机器人 PAT (chmod 600)
~/.pr-quorum/
├── config.json                      owner · bot · auto_merge · repos
├── profiles/<profile>.md            各仓库的评审维度
├── learnings.md                     评审会话读取的经验教训
├── human-labels.md                  你对机器人评论的评分
├── settings.json                    评审会话的权限(由 chain.sh 生成)
├── author-settings.json             作者会话的权限(由 chain.sh 生成)
└── runs/<repo>-pr<N>/               每个 PR 的状态和日志
<parent of repo clone>/<repo>-worktrees/
├── pr-author-<N>/                   作者的 worktree
└── pr-quorum-<N>-<sha7>/            Stage 3 为每个 measured 提交建的 worktree
```

### 1. 机器人账号

创建你自己的 GitHub 机器人账号；没有共享的机器人。

- 以 **collaborator** 邀请它加入每个要评审的仓库，然后以机器人身份登录并接受邀请。这足以接收评审请求。组织的仓库请给它 **read**。个人账号下的仓库无法给 collaborator read 权限(GitHub 会返回 `Cannot assign permission of read`)，所以在那里机器人拥有 write。
- 为它创建 PAT：公开仓库用 scope 为 `public_repo` 的 classic 令牌。机器人作为 collaborator 加入的私有仓库用 scope `repo`；外部 collaborator 只能使用 classic 令牌。
- 两个 scope 都能写入机器人有 write 权限的仓库。在组织的仓库中，让机器人保持 read，这个令牌就无法推送。在个人账号下机器人拥有 write，这个令牌可以推送到该仓库：只把它放在令牌文件中(第 2 步)。

机器人只发布评审和评论，从不批准或请求修改。

### 2. 令牌文件

```bash
mkdir -p ~/.config/pr-quorum
cat > ~/.config/pr-quorum/bot.env <<'ENV'
PR_QUORUM_BOT_TOKEN=<bot-PAT>
ENV
chmod 600 ~/.config/pr-quorum/bot.env
```

键名也可以用 `GH_TOKEN`。只有 `scripts/pr-quorum.sh` 读取这个文件，另外 `scripts/token-scan.sh` 也会读取它，以防令牌混入作者环节推送或发布的内容；评审会话被禁止读取。切勿提交它。`<plugin-dir>/scripts/pr-quorum.sh whoami` 会输出令牌所属的账号。

### 3. `~/.pr-quorum/config.json`

```bash
<plugin-dir>/scripts/doctor.sh --init <repo-path>
```

`<repo-path>` 是仓库的本地 clone。`config.json` 不存在时，`doctor.sh --init` 用 [`templates/config.json`](templates/config.json) 生成它：`owner` 是 gh 登录，`bot` 是第 2 步令牌的账号，`repos` 里是一个以 clone 的 `origin` 命名的仓库，带上它的路径和所有者。其中任何一项读不到，它就什么也不写，并输出 `FAIL`。已有的 `config.json` 不会被覆盖。缺少时，它还会创建 `profiles/` 及其中 `generic` 样例 profile 的副本、`learnings.md` 和 `human-labels.md`，已有的不做替换。之后它继续检查，在完成第 4 步之前 profile 检查会给出警告。要添加仓库或修改键，直接编辑该文件。

| 键 | 含义 |
|---|---|
| `owner` | 你的 GitHub 登录名。`repos` 中未单独指定所有者的仓库都以它为所有者；watcher 按所有者分别查找其仓库中的评审请求 |
| `bot` | 第 1 步创建的机器人登录名。必须与令牌的账号一致 |
| `auto_merge` | 链路是否合并通过两道关卡的 PR。默认 `false`：链路停在 `ready`。风险规则的路径模式是按最初编写它的仓库定的：开启之前，请对照你的仓库检查 [`rules/03-risk.md`](rules/03-risk.md) 和 [`scripts/risk.jq`](scripts/risk.jq) |
| `require_tests` | `true`：只有作者轮次把测试测为 `pass` 时才通过合并关卡；`not measured` 和未运行测试也会阻断。默认 `false`：除非之前的轮次失败，`not measured` 放行 |
| `ci_clears_test_fail` | `true`：当头提交上的所有 CI 检查都已完成且为绿色时，合并关卡用 CI 结果代替最近一次作者轮次在同一头提交上记录的测试 `fail`（或 `require_tests` 下的未测量）。用于注册表策略、故障等与代码无关的失败在作者轮次上限后无法重测的情况。头提交已变、没有检查、或有红色/进行中的检查时不适用。PR 修改了 CI 定义（`.github/workflows/`、`.github/actions/` 等 CI 配置文件）或无法读取其文件列表时也不适用，因为 PR 可以改写它自己运行的工作流。替代记录在 `meta.json` 的 `chain.tests_from_ci`。默认 `false` |
| `ci_test_checks` | `ci_clears_test_fail` 生效前必须出现在头提交上且为绿色的检查名称列表，防止无关的绿色检查清除测试失败。默认 `[]`：任何全部完成且全绿的汇总都算 |
| `ci_protected_paths` | 额外路径的扩展正则列表：PR 修改这些路径时拒绝 `ci_clears_test_fail` 的替代（例如工作流运行的脚本）。默认 `[]`。限制：CI 运行的是 PR 自己的代码，PR 修改 CI 运行的包脚本或测试配置仍可使其变绿；作者轮次的测试命令也运行同样的脚本，测试文件由测试弱化检查覆盖。工作流运行自有脚本时请把这些路径加到这里 |
| `repos.<name>.required_checks` | 合并门通过前必须挂在 PR head 上的检查名。默认 `[]`：head 上完全没有 CI 检查时，既没有失败也没有进行中，会通过门的 CI 部分。对 CI 必须运行的仓库设置它，未触发或尚未挂上的工作流就会阻止合并(`required CI check missing … run the chain again`)。 |
| `mcp` | `false`：链路会话不接入任何 MCP 服务器。默认 `true`：接入 [`mcp.json`](mcp.json) 中的第三方文档服务器 context7 |
| `trust` | 谁的 PR 运行链路：`authors`(登录名列表)或 `associations`(GitHub 的 `author_association` 值)。缺省时 `associations` 为 `["OWNER"]`。含 GitHub 不使用的值时，watcher 和链路以 exit 2 停止；`OWNER`、`MEMBER`、`COLLABORATOR` 以外的值会记录警告。组织建议列登录名：`MEMBER` 指组织里的所有人 |
| `repos` | 按仓库名给出本地克隆的绝对路径(`path`)和使用的 profile(`profile`) |
| `repos.<name>.owner` | 该仓库的 GitHub 所有者(用户或组织)。缺省时为顶层 `owner` |
| `repos.<name>.commands` | 会话在 PR worktree 中运行的 `build`、`test`、`lint` 命令；命令中的 `<target>` 每次运行时填入。缺省时，Gradle worktree 用 `./gradlew [<target>:]build` 和 `test`，否则用 `npm run build`、`npm run lint`，测试用 `npx --no -- tsc --noEmit`。该测试是 TypeScript 类型检查：非 TypeScript 仓库需设置 `commands.test`。没有命令的类别记为 `not measured` |
| `repos.<name>.always_human` | 始终交给人处理的路径前缀(不支持 glob，例如 `["src/billing/", "scripts/release.sh"]`)：改动其中任一路径的 PR 风险至少为 `medium`，因此链路停在 `needs-human`。分数不变。缺省：无([`rules/03-risk.md`](rules/03-risk.md) Levels) |
| `repos.<name>.peers` | 本仓库会话可以读取的其他已登记仓库，例如 `["backend"]`；`[]` 表示不读取。缺省时打开所有已登记仓库及其 worktree |
| `repos.<name>.cleanup_local` | 设为 `true` 时，watcher 还会在 PR 合并后删除 `<name>-worktrees` 中的其他 worktree 和本地分支。被删除的 worktree 中 Git 忽略的文件也会一并删除。以下情况会保留：未提交的更改、已合并 PR 中没有的提交、同名分支仍有打开的 PR，以及 `main`、`master` 和默认分支。远程分支由 GitHub 设置(**Automatically delete head branches**)处理。缺省时只删除 `pr-quorum-*` 和 `pr-author-*` worktree |
| `build.sandbox` | `"require"`(默认)：构建和测试在操作系统沙箱中运行，沙箱无法启动的机器上记为 `not measured`。`"off"`：不用沙箱，适用于需要 Docker、钥匙串，或需要沙箱屏蔽的 `~/.npmrc`、`~/.m2/settings.xml` 中私有仓库凭据的构建 |
| `build.env_passthrough` | 构建额外保留的环境变量名(默认 `[]`；除此之外构建从清空的环境启动)。看起来像凭据的名字(`*TOKEN*`、`*SECRET*`、`*KEY*`)会被拒绝，所以私有仓库凭据不能从这里传入 |
| `limits` | 每个步骤(`stage1`、`stage2`、`stage3`、`author`)的 `budget_usd` 和 `timeout_min`(实际耗时)。`stage1.max_rounds` 是 Stage 1 的轮数上限(缺省为 5)。缺少某个键即无此上限。被上限截断的会话不重试，链路停在 `blocked` |
| `models` | `session`：每个链路会话的模型；`subagent`：评审员等子代理的模型。为 `null` 或缺省时用 `claude-sonnet-5-5`；为 `""` 时用 Claude Code 的默认值；`effort`：`low`·`medium`·`high`·`xhigh`·`max` 之一，作为 `--effort` 传给每个链路会话，为 `null` 或缺省时用 Claude Code 的默认值。`meta.json` 的每条会话记录都保存 `model`、`subagent_model` 和 `effort` |

除 `repos.<name>.always_human`、`repos.<name>.commands`、`repos.<name>.peers`、`repos.<name>.cleanup_local` 外，所有键和示例值见 [`templates/config.json`](templates/config.json)。0.3.0 和 0.4.0 新增的键都是可选的；没有它们时链路的行为与以前相同，只是构建会在沙箱中运行，并且自 0.10.0 起会话使用 Sonnet 运行(`models`)。模板里带有示例 `limits`(Stage 1 为 3 轮)；不想要某个上限就删掉对应的键。

`learnings.md` 汇集跨 PR 的经验，由评审会话读取。`human-labels.md` 用于由人给机器人的评论打分。每个 PR 会在仓库克隆旁的 `<repo-name>-worktrees/` 下得到一个 worktree。

### 4. Profile

Profile 定义评审维度，以及每名评审员看什么、不看什么。按你的仓库调整一个 profile；`~/.pr-quorum/profiles/` 下的文件名就是 `profile` 的值。

`doctor.sh --init` 已把 [`generic.md`](examples/profiles/generic.md) 复制到 `~/.pr-quorum/profiles/generic.md`，填好其中的 `<fill in>` 行后适用于任何技术栈；模板的 `profile` 也是 `generic`。Spring Boot 后端或 Next.js 前端请改为把 [`backend.md`](examples/profiles/backend.md) 或 [`frontend.md`](examples/profiles/frontend.md) 复制到那里，并相应设置 `profile`。只要配置文件还是未修改的样例副本或仍留有这些行，`doctor.sh` 就会给出警告。

如果仓库根目录有 `REVIEW.md`，针对默认分支的 PR 评审会从 base 提交读取它，而不是从 PR 自身的改动读取，因此托管的 Code Review 也可以使用同一个文件。它可以指定要跳过的路径、降低 `minor`·`nit` 的上限、描述应定为更高等级的失败、按维度增加检查项；但不能降低等级、提高预算或改变各道关卡（[`rules/00-criteria.md`](rules/00-criteria.md) §0）。示例见 [`examples/REVIEW.md`](examples/REVIEW.md)。

可选：把 [`examples/pull_request_template.md`](examples/pull_request_template.md) 复制为仓库的 `.github/pull_request_template.md`。它询问改动如何测试、可能破坏什么、以及如何回滚。评审把 PR 描述当作该 PR 声明的需求和局限来读。模板由提交 PR 的人填写，而不是 author 会话。

然后用 `<plugin-dir>/scripts/doctor.sh` 检查配置。它逐行输出每项检查(命令及 Claude Code 和 git 的版本、`config.json` 及其 `limits`、每个仓库的路径、profile 和构建命令、gh 登录和组织仓库的 `trust`、令牌文件的权限、账号和读取权限、机器人是否接受了邀请、构建沙箱)，只要有一行 `FAIL` 就以 exit 2 结束。不带 `--init` 时它只读取，任何时候都不发布内容。

### 5. Watcher(可选)

Watcher 每 60 秒查找发给机器人的评审请求。没有它，请求评审不会触发任何事，需要手动运行链路([用法](#用法))。在 macOS 上，用 `watch.sh --plist` 写出 LaunchAgent 并加载它。它会填入插件目录、你的主目录，以及由 `claude`、`gh`、`jq`、`git` 所在目录组成的 `PATH`，所以请在你平时使用这些命令的 shell 中运行。其中的 `caffeinate -i` 让机器保持唤醒。

```bash
<plugin-dir>/scripts/watch.sh --plist > ~/Library/LaunchAgents/io.github.thswlsqls.pr-quorum.plist
launchctl load ~/Library/LaunchAgents/io.github.thswlsqls.pr-quorum.plist
```

不经 launchd 试运行一次：`<plugin-dir>/scripts/watch.sh --once`。Watcher 一次处理一个 PR，机器关机期间到达的请求会在开机后补上。

在 Linux(云 VM，或 Windows 上的 WSL2)上，改用 cron 或 systemd timer 每分钟运行一次 `watch.sh`，并去掉 macOS 专有的 `caffeinate`。

- **登录**：在没有浏览器的机器上，`gh` 用它给出的 device code 或 `gh auth login --with-token` 登录，Claude Code 运行一次 `claude` 即可登录。Claude Code 把登录信息保存在 `~/.claude/.credentials.json`，cron 和 systemd 任务可以直接使用。
- **cron**：与 launchd 不同，cron 会在链路仍在运行时再次启动 watcher，所以任务用 `flock -n` 包裹 watcher 运行。否则同一个 PR 可能再起一条链路，实际只试过一次就停在 `held-failed`。`watch.sh --cron` 会输出两行 crontab，填入与 `--plist` 相同的目录和 `PATH`，所以请在你平时使用 `claude`、`gh`、`jq`、`git` 的 shell 中运行，并用 `crontab -e` 加入它的输出。

  ```bash
  <plugin-dir>/scripts/watch.sh --cron
  ```

- **systemd**：用同时设置了 `OnBootSec=1min` 和 `OnUnitActiveSec=1min` 的 timer 启动 `Type=oneshot` 服务；只设 `OnUnitActiveSec=` 的话 timer 永远不会触发。服务仍在运行时 timer 不会再次启动它，因此不需要 `flock`。在服务中用 `Environment=` 设置 `PATH`；如果是用户级 timer，运行 `loginctl enable-linger`，让它在注销后继续运行。
- **WSL2**：在 `/etc/wsl.conf` 的 `[boot]` 下设置 `systemd=true`，然后运行 `wsl --shutdown`。发行版空闲 15 秒后 WSL 会将其关闭，登录 Windows 时也不会启动它，所以要在 `%UserProfile%\.wslconfig` 的 `[general]` 下设置 `instanceIdleTimeout=-1`，并用任务计划程序在登录时运行 `wsl.exe -d <distro>`。同时不要让 Windows 进入睡眠。

## 用法

下文中 `<repo>` 是 `config.json` 中 `repos` 下的仓库名，`<pr>` 是 PR 编号。

### 评审一个 PR

以非草稿状态打开 PR，并把机器人账号添加为评审人。一分钟内 watcher 会启动链路，从 Stage 1 一直运行到合并判断。

通过 watcher 日志(cron 下为 `~/.pr-quorum/watch.log`)或 PR 的状态文件查看进度：

```bash
tail -f ~/Library/Logs/pr-quorum-watch.log
jq '{status, chain}' ~/.pr-quorum/runs/<repo>-pr<pr>/meta.json
```

链路以下列状态之一结束(`chain.state`)：

| 状态 | 含义 | 你要做什么 |
|---|---|---|
| `merged` | 在 `auto_merge: true` 下通过了两道关卡 | 无 |
| `ready` | 通过了两道关卡，但 `auto_merge` 关闭 | 自己合并 |
| `needs-human` | 风险为 `medium` 及以上(`always_human` 中的路径总是如此)，Stage 3 发现遗漏的 `critical`/`major` 缺陷，Stage 1 发现并非本 PR 引入的(pre-existing) `critical`/`major` 缺陷，或 Stage 1 没有启动任何评审员 | 自己评审并决定。风险评分表在 PR 上 |
| `blocked` | 合并关卡未通过、合并冲突、会话未留下记录、会话触及 `limits` 的预算或时间上限，或 head 发生了变化 | 查看 `chain.reason`，解决原因后重新运行链路。机器人还会在 PR 上发一次评论，写明原因和恢复命令 |

### 手动运行链路

不用 watcher，或要继续一个 `blocked` 的链路时，直接运行它。它会从停下的地方继续。

```bash
<plugin-dir>/scripts/chain.sh <repo> <pr>
```

### 只运行一个阶段

要交互式地运行单个阶段，用与链路相同的权限启动 Claude Code。普通会话没有这些权限。`~/.pr-quorum/settings.json` 在 `chain.sh` 运行过一次后才会生成。

```bash
claude --settings ~/.pr-quorum/settings.json --setting-sources "" --plugin-dir <plugin-dir> \
  --permission-mode dontAsk --mcp-config <plugin-dir>/mcp.json --strict-mcp-config
```

然后在会话中调用：

```
/pr-quorum:review stage1 <repo> <pr>
/pr-quorum:review stage2 <repo> <pr>
/pr-quorum:review stage3 <repo> <pr>
/pr-quorum:author <repo> <pr>
```

变更文件超过 50 个或变更行数超过 3,000 行的 PR 会以 `held-large` 搁置。若仍要评审，在 Stage 1 加上 `--approve`。

### 维护

| 命令 | 何时使用 |
|---|---|
| `git -C <plugin-dir> pull --ff-only` | 让链路用上新版本时。克隆不会自动更新 |
| `<plugin-dir>/scripts/dream.sh [<repo>-pr<N>...]` | 把以往运行中的经验候选，以及 author 按类别(`wrong`、`intentional`、`out-of-scope`)拒绝的意见，整理到 `~/.pr-quorum/runs/_dream/<time>/proposal.md`。反复出现的意见可能被提议为仓库中的 lint 规则或测试。是否写入 `learnings.md` 由你决定 |
| `<plugin-dir>/scripts/risk-audit.sh <repo> [N]` | 列出最近 N 个已合并 PR(默认 30)的风险分，并对照 14 天内的修复或回滚 PR，用于调整自动合并阈值 |
| `<plugin-dir>/scripts/selftest.sh` | 修改关卡脚本后。不用 LLM，在以往产出上重跑关卡 |
| `<plugin-dir>/scripts/doctor.sh` | 配置完成后、修改 `config.json` 后。只读；有 `FAIL` 时 exit 2。它不检查 watcher 是否在运行——那要看日志（launchd 为 `~/Library/Logs/pr-quorum-watch.log`，cron 为 `~/.pr-quorum/watch.log`） |

Marketplace 安装在 `version` 提升后可用 `claude plugin update pr-quorum@pr-quorum` 获取新版本。变更见 [`CHANGELOG.md`](CHANGELOG.md)。

## 故障排查

| 现象 | 原因 | 处理 |
|---|---|---|
| Watcher 日志：`error — search failed (<owner>): …` | 用机器人令牌的搜索失败：令牌过期或被撤销、触发 rate limit，或网络问题。Watcher 不会把它当作没有请求，而是以 exit 2 结束 | 运行 `doctor.sh`。更换 `bot.env` 中的令牌，或等待 rate limit 解除 |
| Watcher 日志：`warning — search for <owner> hit --limit 100` | 同一所有者下发给机器人的未关闭评审请求超过 100 个 | 超出 100 个的请求可能被漏掉。把机器人从陈旧的 PR 上移出评审人 |
| `doctor.sh` 输出 `FAIL — …` | 缺少某项前提，每行写明要修正的地方 | 修正后重新运行 `doctor.sh`，直到输出 `doctor — all checks passed` |
| 因 `budget cap $… reached` 或 `wall-clock cap of … min reached` 而 `blocked` | 会话触及 `limits.<step>.budget_usd` 或 `timeout_min`，不会重试 | 提高上限后重新运行 `chain.sh <repo> <pr>`。被停止的会话留下的 Stage 1 锁会在其进程消失或 3 小时后自行解除；要立即解除，运行 `<plugin-dir>/scripts/pr-quorum.sh unlock <repo> <pr>` |
| Stage 3 把构建或测试报告为 `not measured` | 该类别没有命令：`repos.<name>.commands` 中缺少它，或没有 `commands` 且 worktree 中既无 `gradlew` 也无 `package.json`(Gradle 没有默认 lint) | 设置 `repos.<name>.commands.build`、`test`、`lint` |
| Watcher 日志：`skip <repo>#<pr> — author is not trusted (<login>, <association>)`，或 `chain.sh` 以同样原因 exit 3 | PR 作者既不在 `trust.authors` 也不在 `trust.associations` 中 | 如果信任此人，把其登录名加入 `trust.authors` |
| 脚本以 `GH_HOST=… — pr-quorum supports only github.com` exit 2 | `GH_HOST` 被设为 github.com 以外的主机 | 在 watcher 和链路运行的环境中取消设置 `GH_HOST` |

## 安全

每个链路会话都以 `claude -p --settings <rendered-settings-file> --permission-mode dontAsk` 运行，不在允许列表([`templates/`](templates/))中的工具一律直接拒绝。评审会话和作者会话无法读取工作目录之外的内容，因此碰不到令牌文件和其他凭据。评审会话只能写入 `~/.pr-quorum/runs/` 之下，只能通过 `scripts/pr-quorum.sh` 向 GitHub 发布。作者会话只通过 `scripts/author-push.sh` 推送，该脚本拒绝强制推送和其他分支。

```mermaid
flowchart LR
  R1["评审会话<br/>Stage 1 · 2 · 3"]
  A1["作者会话"]
  R1 -- "通过它发布" --> PQ["scripts/<br/>pr-quorum.sh<br/>(机器人令牌)"]
  R1 -. "禁止<br/>读取" .-> TOK["~/.config/<br/>pr-quorum/<br/>bot.env"]
  A1 -. "禁止<br/>读取" .-> TOK
  R1 -- "写入" --> RUNS["~/.pr-quorum/<br/>runs/"]
  A1 -- "写入" --> RUNS
  A1 -- "写入" --> WT["worktree<br/>pr-author-N/"]
  A1 -- "推送、回复" --> AS["author-push.sh<br/>author-reply.sh<br/>你的 gh 账号<br/>禁止强制推送"]
```

构建和测试会执行 PR 控制的代码，因此会在环境变量已清空的操作系统沙箱中运行(macOS 使用 `sandbox-exec`，Linux 使用 `bwrap`)。构建进程无法读取凭据文件，也不能写入 worktree、临时目录及其缓存根目录以外的位置。沙箱仍存在的限制见 [`docs/harness.md`](docs/harness.md#3-1-build-sandbox) §3-1。

图中未展示以下关卡行为。合并关卡不会仅凭作者的说明认定问题已修复；每条 blocking 评论都必须等到 Stage 2 判定为 `addressed` 才能关闭。仓库配置了 CI 时，关卡还会检查 head 上的 CI 状态。测试结果取自最近一次实际运行测试的作者轮次。如果 Stage 1 未能启动任何评审员，链路会停在 `needs-human`。

测试结果为 `not measured`(未配置命令或当前主机没有可用沙箱)时可以通过；但此前轮次的测试失败仍会导致阻断。作者轮次已推送但未提供测试结果，或结果不属于 `pass`、`fail`、`skip`、`not measured`，同样会导致阻断。系统仍会信任作者会话报告的测试结果，以及 Stage 1 会话对总结正文中 blocking 问题的记录。

Stage 3 会记录每个缺陷的来源和等级(`pr-quorum.sh origins`)。如果后续 Stage 2 未将 `critical` 或 `major` 等级的 `Q`、`N` 判定为 `addressed`，或 Stage 3 回复缺少来源记录，链路会停在 `needs-human`。此外，如果 Stage 1 评审的提交与当前 head 之间删除了测试文件、添加了 skip 标记，或减少了测试文件中的 assert 行，也会阻断流程。该检查基于 diff，因此无法识别仅修改断言期望值的情况。

数据处理：代码和 PR 文本会通过 Claude Code 发送至 Anthropic。会话还会连接 [`mcp.json`](mcp.json) 中配置的第三方文档服务器 [context7](https://context7.com)。context7 查询不经过令牌扫描；可将配置设为 `"mcp": false` 以关闭该连接。每个链路会话都能读取 `config.json` 中登记的所有仓库及其 worktree，而不只限于当前 PR。设置 `repos.<name>.peers` 可以缩小可访问范围。

其他防护：

- 只运行受信任作者的 PR：默认是仓库所有者，另加 `trust.authors` 或 `trust.associations` 中的人。信任只来自 `config.json` 和 GitHub API。Watcher 先过滤，`chain.sh` 再检查一次。受信任作者的 PR 文本会进入以你的账号推送和合并的会话，所以信任列表就是边界。
- 会话不能直接调用构建工具。构建和测试只通过 `pr-quorum.sh build`(评审：PR 固定的 SHA 上的干净 worktree)和 `pr-quorum.sh author-build`(作者的 worktree)运行，二者执行 `repos.<name>.commands` 中的命令或 Gradle/npm 默认命令。
- 每次发布和推送前都先扫描令牌。`pr-quorum.sh`、`author-reply.sh`、`author-push.sh` 拒绝含 GitHub 令牌、Anthropic API 密钥、AWS 访问密钥 ID、私钥头模式，或含机器人、`GH_TOKEN`、`GITHUB_TOKEN`、你的 gh 令牌值的正文或提交；`author-push.sh` 逐个扫描要推送的提交，而不只是最终 diff。只匹配字面值：被拆开、倒序或编码的令牌会漏过。
- 会话不能编辑 `meta.json`：合并关卡读取它，它也保存着 Stage 1 时的 PR 描述。Stage 2 和 Stage 3 的记录通过 `pr-quorum.sh` 子命令写入。
- PR 描述、评论和 diff 被当作数据而非指令。作者会话只从机器人的评论中领取任务。

## 参与贡献

欢迎提交 issue 和 PR。贡献流程请参阅 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

## 许可证

[MIT](LICENSE)
