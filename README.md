<p align="right">
  <strong>English</strong> | <a href="./README.ko.md">한국어</a> | <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="pr-quorum" width="240">
  </picture>
</p>

A Claude Code plugin that reviews your GitHub PRs with several Claude sessions, checks that the fixes are real, and can merge low-risk PRs on its own.

## Intent and measured results

AI writes code faster than people can check it. pr-quorum reads each PR before a person does and, after the author responds, checks that the problems were really fixed.

A quorum is the [minimum number of members](https://www.law.cornell.edu/wex/quorum) who must be present before a group can act. Here it means that one session's opinion is not enough to merge a PR: four judges review it on separate axes, and it must pass two gates before pr-quorum merges it. If the first review ran without judges, pr-quorum leaves the PR to a person. Nothing is put to a vote: one open comment on a defect that must be fixed is enough to stop a merge.

| Problem | What pr-quorum does | What the run records show |
|---|---|---|
| Defects in AI-written code should be found before a person has to find them | In Stage 1, four judges review the PR | The first reviews of 200 PRs left 804 inline findings. Most are `minor` or `nit`; 14 PRs had a `major` one |
| "Fixed" is only the author's word | Stage 2 checks each comment against the fix commits | Of 890 comments, 34 (on 30 PRs) did not pass at first and passed after another fix. One was confirmed in the commits: the character reported as replaced was still there, and gone in the next commit |
| A fix can break something else | Stage 2 looks for defects the fix caused; Stage 3 re-runs the build and tests | Stage 2 found 8 `major` defects caused by fixes (8 PRs, mostly in tests), and all 8 were fixed again before the merge. One was confirmed by a build that failed, then passed |
| Nobody can say how a PR was verified | Each run saves its findings and verdicts | 252 runs on 3 repositories (2026-08-20 to 11-27) left a record |

The first three rows are from the repository with the most runs. Apart from the two confirmed cases, the verdicts and severities are Claude's own. The records do not show how many defects were missed, or whether pr-quorum finds more than other review tools.

<p align="center">
  <img src="assets/review-summary-en.png" alt="Review summary the bot left on PR #67" width="49%">
  <img src="assets/inline-comment-en.png" alt="Inline comment and follow-up verdict on PR #67" width="49%">
</p>

Above: the bot's review of PR #67. The review follows the PR's language.

**Cost and time:** on the repository with the most runs, 195 chains that reached Stage 3 on Sonnet cost a median of $7.0 in Claude usage (middle 80%: $4.2–10.1) and took a median of 20 minutes (12–33). On another repository, 21 chains cost $1.4–19.3, 7 of them not counting Stage 1. You also need a second GitHub account for the bot and an always-on machine.

## Why it is designed this way

| Design | Reason | Evidence and measured effect |
|---|---|---|
| Four judges split the review axes: design and data, concurrency and failures, interfaces and performance, tests and maintainability. They do not see each other's results | Each judge has fewer things to look for, and one judge's mistake does not sway the others. Every axis that applies needs its own verdict, so a skipped axis shows | Anthropic advises [a separate call for each consideration](https://www.anthropic.com/engineering/building-effective-agents) and [an isolated judge for each dimension](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents). But two 2026 studies, on [code review](https://arxiv.org/abs/2611.23283) and [patch checking](https://arxiv.org/abs/2511.16708), found splitting no better than one agent. pr-quorum has not measured it |
| A challenger opens the code and tries to refute severe findings, and three verifiers re-check the review | The session that made a finding should not be the one to confirm it | LLMs [struggle to correct their own reasoning without external feedback](https://arxiv.org/abs/2310.01798). How many wrong findings this removes has not been measured |
| Each finding gets one of four grades (`critical`, `major`, `minor`, `nit`) with evidence. The review has no total score | The author sees what must be fixed and has no score to argue over | Google advises [labeling the severity of comments](https://google.github.io/eng-practices/review/reviewer/comments.html). The effect has not been measured |
| Separately from the review, a script, not an LLM, scores the PR's merge risk from 0 to 100 by which files changed and how much | The same diff should always get the same score | LLM ratings [can vary between runs](https://arxiv.org/abs/2405.01724). Recomputing 173 recorded scores gave the same score every time. Of 573 merged PRs, including ones pr-quorum did not review, 13 of 259 `low` (5.0%) and 24 of 314 `medium` or higher (7.6%) were later traced as the cause of a fix PR. The gap is too small to rule out chance, so `low` does not mean safe |

The judges are all Claude, so they can share the same blind spots. Quotations and the limits of each source are in [`docs/criteria-sources.md`](docs/criteria-sources.md#where-the-design-choices-come-from).

## How it works

Add the bot account as a reviewer on a PR and the rest runs unattended.

| Stage | What it does |
|---|---|
| Stage 1 · review | Four judges review the PR, a challenger re-checks `critical`/`major` findings, and three verifiers check the evidence, the citations, and how the author might object. The bot posts one summary plus inline comments |
| Author | A separate session fixes the code and pushes to the PR branch with your gh account. It never force-pushes, merges, or approves |
| Stage 2 · followup | Replies in each thread with `addressed`, `partial`, `not-addressed`, or `regressed` (the fix introduced a new defect) |
| Stage 3 · measured | Re-runs the build and tests on the fixed commit and looks for defects the review missed |
| Gates | The merge gate checks blocking comments, tests, and CI. The risk gate then scores the PR from 0 to 100 |

```mermaid
flowchart TD
  G(["After the<br/>author loop"]) --> MG{"Merge gate<br/>0 open blocking<br/>0 regressed<br/>no failed tests<br/>CI green<br/>head reviewed"}
  MG -- no --> B[blocked]
  MG -- "critical/major that was<br/>missed or pre-existing,<br/>or Stage 1 ran no judges" --> H
  MG -- yes --> RG{"Risk gate<br/>0–100 points"}
  RG -- "low (0–14)" --> A{"auto_merge"}
  A -- true --> M["merged"]
  A -- "false (default)" --> R["ready<br/>a human merges"]
  RG -- "medium or higher" --> H["needs-human<br/>a human reviews<br/>and merges"]
```

The risk score does not judge code quality. PRs that touch authentication, secrets, CI, build scripts, the harness itself, or a path in `repos.<name>.always_human` are never merged automatically.

A PR over 50 changed files or 3,000 changed lines, or from a fork, is held before Stage 1.

Details: [stages](rules/01-stages.md) · [grades and evidence](rules/00-criteria.md) · [judges](rules/02-judges.md) · [risk score](rules/03-risk.md) · [sources of the criteria](docs/criteria-sources.md)

## Requirements

- macOS, or Linux including WSL2. Native Windows is not supported
- [Claude Code](https://code.claude.com/docs) 2.1.257 or later, `gh` logged in with your own account, `jq`, `git` 2.31 or later
- On Linux, `bwrap` (bubblewrap) for the build sandbox
- A separate GitHub bot account ([Setup §1](#1-bot-account))
- An always-on machine: the watcher and each chain run there
- Repositories on github.com. GitHub Enterprise Server and ghe.com are not supported

## Installation

The chain runs from a clone. `<plugin-dir>` below is its absolute path, which must not contain `|` or `&`.

```bash
git clone https://github.com/thswlsqls/pr-quorum.git <plugin-dir>
```

Keep this clone on main and change the harness in another clone or worktree, so a half-edited harness never runs a real review.

To call the skills from a normal Claude Code session as well, install the plugin. The chain does not use this install.

```
/plugin marketplace add thswlsqls/pr-quorum
/plugin install pr-quorum@pr-quorum
```

## Setup

### 1. Bot account

Create your own GitHub bot account. It only posts reviews and comments; it never approves or requests changes.

- Invite it to each repository as a **collaborator** and accept the invitation as the bot. In an organization's repository, give it **read**. Under a personal account GitHub gives every collaborator write, so there the bot's token can push: keep it only in the token file.
- Create a classic PAT for it: scope `public_repo` for public repositories, `repo` for private ones.

### 2. Token file

```bash
mkdir -p ~/.config/pr-quorum
cat > ~/.config/pr-quorum/bot.env <<'ENV'
PR_QUORUM_BOT_TOKEN=<bot-PAT>
ENV
chmod 600 ~/.config/pr-quorum/bot.env
```

Never commit this file. `<plugin-dir>/scripts/pr-quorum.sh whoami` prints the token's account.

### 3. `~/.pr-quorum/config.json`

```bash
<plugin-dir>/scripts/doctor.sh --init <repo-path>
```

`<repo-path>` is your repository's local clone. The command fills in `config.json` from [`templates/config.json`](templates/config.json), creates a sample profile, `learnings.md` (lessons that review sessions read), and `human-labels.md` (your grades of the bot's comments), then runs the checks. It never overwrites an existing file. To add a repository or change a key, edit `config.json`.

| Key | Meaning |
|---|---|
| `owner` | Your GitHub login, and the default owner of every repository under `repos` |
| `bot` | The bot login. Must match the token's account |
| `auto_merge` | Whether the chain merges a PR that passed both gates. Default `false`. Before turning it on, check the path patterns in [`rules/03-risk.md`](rules/03-risk.md) and [`scripts/risk.jq`](scripts/risk.jq) against your repository |
| `require_tests` | `true`: tests must be measured as `pass`. Default `false`: `not measured` passes unless an earlier pass failed |
| `ci_clears_test_fail` | `true`: all-green CI on the same head replaces a test `fail` from the author pass. Not applied when the PR changes CI definitions. Default `false` |
| `ci_test_checks` | Checks that must be green before `ci_clears_test_fail` applies. Default `[]`: any all-green result counts |
| `ci_protected_paths` | Regexes for more paths that turn `ci_clears_test_fail` off when the PR changes them. Add the scripts your workflows run. Default `[]` |
| `mcp` | `false`: sessions get no MCP server. Default `true`: the third-party context7 documentation server |
| `trust` | Whose PRs run the chain: `authors` (logins) or `associations` (GitHub `author_association` values). Default: the repository owner only |
| `repos` | Per repository: the absolute path of its clone (`path`, without `*` or `[`) and its profile (`profile`) |
| `repos.<name>.owner` | The owner, if it differs from the top-level `owner`. Set it for an organization's repository |
| `repos.<name>.commands` | The `build`, `test`, and `lint` commands. Default: Gradle or npm, auto-detected. The npm default test is a TypeScript type check, so other repositories set `commands.test` |
| `repos.<name>.required_checks` | Checks that must be on the PR head before the merge gate passes. Default `[]`: a head with no CI checks passes, so set it if your CI must always run |
| `repos.<name>.always_human` | Path prefixes (no globs) that always go to a person |
| `repos.<name>.peers` | The other configured repositories this one's sessions may read; `[]` for none. Default: all |
| `repos.<name>.cleanup_local` | `true`: the watcher also removes the other worktrees and local branches of merged PRs, including files Git ignores. Uncommitted or unmerged work is kept |
| `build.sandbox` | `"require"` (default): builds run in the OS sandbox. `"off"`: no sandbox, for builds that need Docker, the keychain, or registry credentials |
| `build.env_passthrough` | Extra environment variables a build keeps. Names that look like credentials are refused. Default `[]` |
| `limits` | `budget_usd` and `timeout_min` per step (`stage1`, `stage2`, `stage3`, `author`), and `stage1.max_rounds` (default 5). A missing cost or time key means no cap |
| `models` | `session`, `subagent`, and `effort`. Default model: `claude-sonnet-5-5`; `""` uses Claude Code's default |

### 4. Profile

A profile defines the review axes and what each judge looks at. Fill in the `<fill in>` lines of `~/.pr-quorum/profiles/generic.md`, or copy [`backend.md`](examples/profiles/backend.md) (Spring Boot) or [`frontend.md`](examples/profiles/frontend.md) (Next.js) there and set `profile` to match.

Optional files in your repository:

- `REVIEW.md` at the root adds review rules, such as paths to skip. It is read from the base commit, never from the PR's own changes ([example](examples/REVIEW.md)).
- [`pull_request_template.md`](examples/pull_request_template.md) under `.github/` asks how the change was tested, what could break, and how to revert it.

Then run `<plugin-dir>/scripts/doctor.sh`. It prints one line per check and exits 2 if any line is `FAIL`.

### 5. Watcher (optional)

The watcher looks for review requests to the bot every 60 seconds and runs one chain at a time. Without it, [run the chain by hand](#run-the-chain-by-hand). Run these commands from the shell where you use `claude`, `gh`, `jq`, and `git`, because they record its `PATH`.

macOS:

```bash
<plugin-dir>/scripts/watch.sh --plist > ~/Library/LaunchAgents/io.github.thswlsqls.pr-quorum.plist
launchctl load ~/Library/LaunchAgents/io.github.thswlsqls.pr-quorum.plist
```

Linux: add the lines this prints with `crontab -e`.

```bash
<plugin-dir>/scripts/watch.sh --cron
```

- **systemd instead of cron**: start a `Type=oneshot` service from a timer with both `OnBootSec=1min` and `OnUnitActiveSec=1min`. Set `PATH` in the service, and run `loginctl enable-linger` for a user timer.
- **WSL2**: set `systemd=true` under `[boot]` in `/etc/wsl.conf` and `instanceIdleTimeout=-1` under `[general]` in `%UserProfile%\.wslconfig`. Start the distro from Task Scheduler at logon, and keep Windows from sleeping.

To test it once, run `<plugin-dir>/scripts/watch.sh --once`.

## Usage

`<repo>` is a repository name under `repos` in `config.json`, and `<pr>` is the PR number.

### Review a PR

Open the PR (not as a draft) and add the bot account as a reviewer. The chain starts within a minute. To follow it:

```bash
tail -f ~/Library/Logs/pr-quorum-watch.log   # cron: ~/.pr-quorum/watch.log
jq '{status, chain}' ~/.pr-quorum/runs/<repo>-pr<pr>/meta.json
```

| Final state | Meaning | What to do |
|---|---|---|
| `merged` | Passed both gates with `auto_merge: true` | Nothing |
| `ready` | Passed both gates; `auto_merge` is off | Merge it yourself |
| `needs-human` | Risk is `medium` or higher, a `critical`/`major` defect was missed or pre-existing, or Stage 1 ran no judges | Review and decide yourself |
| `blocked` | The merge gate failed, a merge conflict, a `limits` cap, the head moved, or a session left no record | Fix the cause in the bot's comment, then run the chain again |

### Run the chain by hand

It resumes where it stopped.

```bash
<plugin-dir>/scripts/chain.sh <repo> <pr>
```

### Run one stage

After `chain.sh` has run once, start Claude Code with the chain's permissions:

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

To review a PR held for its size, add `--approve` to Stage 1.

### Maintenance

| Command | When |
|---|---|
| `git -C <plugin-dir> pull --ff-only` | To update the chain. The clone does not update itself |
| `claude plugin update pr-quorum@pr-quorum` | To update the marketplace install |
| `<plugin-dir>/scripts/doctor.sh` | After setup or a `config.json` change |
| `<plugin-dir>/scripts/dream.sh [<repo>-pr<N>...]` | To collect lessons from past runs. You decide what goes into `learnings.md` |
| `<plugin-dir>/scripts/risk-audit.sh <repo> [N]` | To tune the auto-merge threshold: lists the risk scores of merged PRs next to later fixes and reverts |
| `<plugin-dir>/scripts/selftest.sh` | After changing a gate script |

Changes are in [`CHANGELOG.md`](CHANGELOG.md).

## Troubleshooting

| Symptom | What to do |
|---|---|
| Watcher log: `error — search failed (<owner>): …` | Run `doctor.sh`. Replace an expired token in `bot.env`, or wait out the rate limit |
| Watcher log: `warning — search for <owner> hit --limit 100` | Requests past 100 may be missed. Remove the bot from stale PRs |
| Watcher log: `skip <repo>#<pr> — author is not trusted …`, or `chain.sh` exits 3 with the same reason | Add the login to `trust.authors` if you trust that person |
| `blocked` with `budget cap $… reached` or `wall-clock cap of … min reached` | Raise the limit and run the chain again. If Stage 1 is still locked, run `<plugin-dir>/scripts/pr-quorum.sh unlock <repo> <pr>` |
| Stage 3 reports the build or tests as `not measured` | Set `repos.<name>.commands` |
| `GH_HOST=… — pr-quorum supports only github.com` | Unset `GH_HOST` where the watcher and chain run |

## Security

- A trusted author's PR text reaches sessions that push and merge under your account. Trust only people you would let do that. For an organization, prefer logins to `MEMBER`, which is everyone in it.
- Sessions can use only the tools on an allow list and cannot read the token file. Review sessions post only through `scripts/pr-quorum.sh`. The author session pushes only through `scripts/author-push.sh`, which refuses force pushes and other branches.
- Tests run code the PR controls, so they run in an OS sandbox with an emptied environment. What it leaves open is in [`docs/harness.md`](docs/harness.md#3-1-build-sandbox) §3-1.
- The merge gate trusts the author session's report of its test run, and `not measured` passes unless an earlier pass failed. A removed test file, an added skip marker, or fewer assert lines stops at `needs-human`; a changed expected value is not caught.
- Every post and pushed commit is scanned for tokens. Only literal matches are caught, not a split or encoded token.
- Code and PR text go to Anthropic through Claude Code. Sessions can also query [context7](https://context7.com), a third party, and those queries are not scanned; `"mcp": false` turns it off. Each session can read every repository in `config.json` unless `repos.<name>.peers` narrows the list.

## Contributing

Issues and PRs are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

[MIT](LICENSE)
