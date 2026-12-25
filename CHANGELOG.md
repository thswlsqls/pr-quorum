# Changelog

## 0.23.0

New optional `config.json` key: `repos.<name>.cleanup_local`. Without it nothing changes.

- With `cleanup_local: true`, the watcher's cleanup also removes the repository's other worktrees under `<name>-worktrees` and its local branches once their PR is merged. Before, only `pr-quorum-*` and `pr-author-*` worktrees went, and 19 worktrees of merged PRs had piled up in one repository. A branch goes only when the merged PR's head contains all its commits, so squash merges work and a commit made after the merge keeps it. Closed PRs, a failed lookup, a running chain, and a branch name with an open PR keep everything.
- A worktree with uncommitted changes is kept, with one exception: when its files and index equal an older commit of its own branch and it has no untracked file. The author step moves a branch another worktree has checked out, which left 5 of those 19 looking edited.
- `watch.sh` runs no repository hook. Its worktree cleanup used to run them, and under husky's relative `core.hooksPath` those files come from the PR's branch.

## 0.22.0

No new `config.json` keys. From the first `dream.sh` run with the `move to harness code` kind (2026-11-16, 20 spec-owner runs).

- PG5 no longer counts a praise comment in the minor·nit budget. An inline praise graded `nit` took one of the 5 slots, and in one run a real finding was dropped to make room for it. A comment counts as praise by its first line's label, the same test the praise check uses.
- Posts now need PG6 to have passed on the text as it is. `pr-quorum.sh pg6` records a pass in `meta.json` (`pg6_pass`) with a checksum of every file under the folder, and `post-review`, `reply`, and `patch` refuse (exit 3, nothing posted) a file whose nearest folder with a `pre-polish/` copy (found from its real path, so a subfolder or a link does not escape it) has no matching record. A body under `pre-polish/` or a `posting-*.json` file is never posted, and a file that cannot be read fails the check. Before, PG6 only printed its result, and a reply sent in the same tool batch as a failing PG6 went up. A folder with no copy is not checked, as before.
- `pg6 <folder> --accept "<reason>"` records a pass when only markdown anchor or number tokens differ (an anchor written twice merged into one, a count kept as a word), which the rules already treated as a pass. A changed comment or summary item is never accepted. The rule and skill text say to use it, and to take the snapshot again when a later gate (PG5) changes a comment.

## 0.21.1

No new `config.json` keys.

- `dream.sh` proposals get a new kind, `move to harness code`: a learnings row whose rule a script could judge (output format, a file's existence, a SHA or path, a condition before posting) is proposed as a check in `scripts/` with a draft `selftest.sh` case, instead of more rule text. The dream session still only reads; a human opens the harness PR and then demotes the row. Only the dream session reads `rules/04-dream.md`, so review sessions get no new text.

## 0.21.0

No new `config.json` keys.

- The risk scorecard names, under the score, the tests the merge gate read and the CI checks on the scored commit: the newest author pass that ran tests (its result and commit, written by the author session from the harness wrapper's run), or the green CI that replaced it under `ci_clears_test_fail`, and `chain.ci` when it is for the scored commit. A person the chain stops for no longer looks them up in the run folder or the Actions tab. The scorecard is posted at any level, so `ready` and `merged` PRs get the line too.
- `doctor.sh` warns when `auto_merge` is on and a repository has no `repos.<name>.required_checks`: a head with no CI checks attached passes the merge gate's CI part. A warning, not a failure, since some repositories have no CI.
- `risk-audit.sh` counts reverts and fix candidates in separate columns, per PR and per level. A revert undoes the PR; a fix candidate only shares a non-document file and a title starting with fix, so it is not a defect count until a person reads it.
- `selftest.sh` pins the merge gate's order when reasons overlap: a merge gate reason keeps the PR `blocked` before the judges, Stage 3, and pre-existing checks and the risk score run (G40–G43). New cases also cover the scorecard line (R7a–R7c), the doctor warning (D4e), and `risk-audit.sh` on a fixed PR list (A1).

## 0.20.1

- Review sessions allow `git ls-tree`. In the 0.19.0 trial runs it was the most common command refused in the review session itself (5 of 9), from the step that finds `CLAUDE.md` and `REVIEW.md` at the base commit. It reads nothing `git show <sha>:<path>` could not already read. `author-settings.json` is unchanged.

## 0.20.0

New optional `config.json` key: `repos.<name>.required_checks` (default `[]`). Without it the chain behaves as in 0.19.0.

- The merge gate passed a head with no CI checks at all: nothing failing and nothing pending reads as green, so a workflow that did not trigger, or had not attached yet, let the PR merge untested by CI. `repos.<name>.required_checks` names checks that must be attached to the head; a missing one blocks with `required CI check missing on <head>: <names> — run the chain again`. A named check that is running or failed already blocks with its own reason. The check names are recorded in `meta.json` (`chain.ci.names`).
- `doctor.sh` fails when `repos.<name>.required_checks` is not an array of strings.

## 0.19.0

New optional `config.json` key: `models.effort` (default `null`). Without it the chain behaves as in 0.18.1.

- `models.effort` (`low`, `medium`, `high`, `xhigh`, `max`) is passed to each chain session as `--effort`. Each session record in `meta.json` now keeps `model`, `subagent_model`, and `effort` (`null` when unset), so a later comparison can hold the model and effort fixed and show which ones ran. Whether subagents follow the session's effort was not checked. `doctor.sh` fails on any other value.
- `gh-get.sh` and `pr-quorum.sh` refusals now say what to use instead (a `-f` query parameter, a `repos/<owner>/<repo>/…` path for the allowed repositories, one endpoint per call, the `runs/` folder for body files). The refusal conditions are unchanged.
- The rule files keep only the reason for each measured rule; the incidents behind them (PR #31–#34, the original harness) moved to `docs/harness.md` §6-4. Review sessions no longer read them on every run. No rule changed.

## 0.18.1

No new `config.json` keys.

- Stage 3 that finds nothing new to post no longer blocks the chain. The rules say not to post an empty review, so `meta.json` had no `stage3` record and the chain stopped with "stage3 left no record 2 times in a row" on PRs that were ready to merge. The new `pr-quorum.sh stage3-none <repo> <pr> <stage_sha>` records the pass (`posted: false`, no GitHub write) and moves `stage3_replies` in; the review skill calls it in place of `post-review`.

## 0.18.0

New optional `config.json` keys: `ci_clears_test_fail` (default `false`), `ci_test_checks` and `ci_protected_paths` (default `[]`). Without them the chain behaves as in 0.17.1.

- `ci_clears_test_fail: true` lets a green CI on the head replace a test `fail` (or an unmeasured result under `require_tests`) that the newest author pass recorded on that same head. It covers failures the code does not cause, such as pnpm's `minimumReleaseAge` or a registry outage, after the author pass cap leaves no pass to measure again. It does not apply when the head moved, the head has no checks, or any check is red or still running. The replacement is written to `meta.json` (`chain.tests_from_ci`), and the author pass record is left as written.
- The clear is refused when the PR changes CI definitions (`.github/workflows/`, `.github/actions/`, other CI config files) or its file list cannot be read, because a PR can rewrite the workflows it runs. `ci_test_checks` names the checks that must be on the head and green, and `ci_protected_paths` adds more paths (such as scripts a workflow runs) that refuse the clear. README states the remaining limit: CI runs the PR's own package scripts, as the author pass's test command does.
- With the key on, a held test failure lets the merge gate wait for running CI checks, as it already did when nothing else blocked.
- `doctor.sh` checks that `ci_clears_test_fail` is a boolean and that `ci_test_checks` and `ci_protected_paths` are lists of strings.

## 0.17.1

No new `config.json` keys.

- The test-weakening check exempted every renamed test file with no patch from GitHub; a rename that also changed lines (GitHub drops the patch for large diffs) now goes to a person too. Only a pure rename is exempt.
- A Stage 3 reply whose code has no origin record (`pr-quorum.sh origins` skipped) stops at `needs-human` instead of passing unchecked.
- Risk score: access-control files by name (`*.guard.ts`, `acl`, `rbac`, `policy`, `roles`) count as auth code.
- `doctor.sh` fails when `auto_merge`, `require_tests`, or `mcp` is not a boolean (a string `"false"` would have left context7 on).
- README: the 14 complete chains ran on 0.10–0.15, not 0.10–0.14.

## 0.17.0

New optional `config.json` keys: `require_tests`, `mcp`, `repos.<name>.peers`. Without them the chain behaves as in 0.16.1, apart from the two new merge gate stops below.

- Merge gate counts test weakening from the diff (lens L4): between the commit Stage 1 reviewed and the head, a removed test file, an added skip marker, or fewer assert lines in a test file stops at `needs-human` (`chain.test_weakening`). It also stops when the history was rewritten since the reviewed commit (compare status not `ahead`), when a test file moved out of the test paths, when a changed test file has no diff from GitHub, or at 300 changed files; `.only(`/`fit(`/`.todo(` count as markers. Replayed on the merged backend PRs whose author pushed: no hit. A changed expected value is not caught.
- Stage 3 records each defect's origin class and grade with the new `pr-quorum.sh origins` (top-level `stage3_origins`). A `critical`·`major` `Q` or `N` that no later Stage 2 judged `addressed` stops at `needs-human`. Runs with no record are not checked.
- `require_tests: true` lets only a measured `pass` through the gate, and a newer pass that could not measure stops it even after an older `pass`.
- `mcp: false` starts sessions with no MCP server (context7 is a third party).
- `repos.<name>.peers` limits which other configured repositories a session can read; missing keeps every one.
- The author session reads the root `CLAUDE.md` at the PR's base commit, like the review session since 0.16.0.
- `rules/03-risk.md`: the four `low` auto-merges with follow-up fix PRs were judged (by a Claude session) — none introduced a defect.

## 0.16.1

No new `config.json` keys. Second round of the adversarial review.

- Merge gate: a later author pass that could not measure tests (`not measured`) no longer clears an earlier `fail` — 0.16.0 let that through (G15d). An author pass that pushed with no `tests.result` stops the gate.
- Risk score: `login`, `.rb`, `.php`, and JS/TS files under `middleware(s)/` count as auth code; a pure rename with no line changes no longer trips the no-patch rule.
- README (en/ko/zh-CN): the cost range is split — 14 complete chains $1.4–4.4 (median $2.7), 4–12 minutes; 7 chains whose Stage 1 ran outside the chain cost $7.0–19.3 and 12–43 minutes without it.

## 0.16.0

No new `config.json` keys. Changes from an adversarial review of the plugin against its own claims.

- Merge gate: `regressed` now counts from Stage 2's latest verdict per code across passes, as blocking comments already did — a `regressed` left in an earlier pass and not judged again used to pass when the code was not blocking (README: "Any `regressed` verdict left blocks"). A test result other than `pass`, `fail`, `skip`, or `not measured` (a typo, a missing value) stops the gate; `not measured` still passes, and the README now says so. The author skill writes `not measured` when the build wrapper refuses to run.
- PG5 counts the `minor`·`nit` budget (at most 5 in a Stage 1 post, `rules/01-stages.md` §1) and wants the `praise` label (`` `praise` ``, `**praise**`, or `praise` opening a line) rather than the word anywhere in the summary. Every past Stage 1 output in `runs/` still passes.
- Risk score (`rules/03-risk.md`, observation log 2026-11-03): Python, Go, and plain JS auth paths, `controllers/`, credential files (`id_rsa` and friends, `.pfx`, `.keystore`, `.ppk`, `.env` with two suffixes), `.netrc`/`.pypirc`/`.git-credentials` contents, `.envrc`, and HCL `Action =` are scored; a config or `.tf` file GitHub sent without a patch makes the PR at least `medium`. The last 30 merged backend PRs re-score the same.
- `doctor.sh` warns when `auto_merge` is on and a repository has no `always_human`.
- Security: the build sandbox also refuses shell startup files (`~/.zshrc`, `~/.profile`, …), `~/.vault-token`, `~/.pgpass`, `~/.azure`, `~/.boto`, `~/.terraform.d`; the token scan also catches Anthropic API keys, AWS access key IDs, and private key headers; `gh-get.sh` refuses a method-override header in any letter case; the session templates deny reading `.env.prod`, `.env.dev`, `*.pem`, `id_rsa`, `id_ed25519`. The review skill reads the root `CLAUDE.md` at the PR's base commit, not from the local clone's working tree. README Security and `docs/harness.md` §3-1 now list where data goes (Anthropic, context7), cross-repository reads, and the scan's limits.
- Rules: the S3 exit condition no longer counts a verifier that checked nothing as 0 findings; right after Phase 2 the session writes the challenger's settled facts to `frozen.md`; the Stage 1 round cap is stated as kept by the session.
- README: cost and time now lead with measured Sonnet chains ($1.4–19.3, median $3.1; 4–43 minutes, median 10, 21 chains on one repository). The 0.10.0 note "found the same planted defects" overstated a one-run, 6-defect benchmark labelled by Claude; later Sonnet runs found 5–6.

## 0.15.2

No new `config.json` keys.

- Fixed two wrong section references the orchestrator followed: the Phase 5 row of `rules/01-stages.md` points to the §10 signal table (was §7, the posting gates), and the A/B note points to `00-criteria.md` §6 (was a bare §6, which in that file is SHA pinning).
- The review skill names the pair PG2 compares (`summary.md` and the comment bodies in `comments.json`), and its paste rule now carries the `CLAUDE.md`/`REVIEW.md` exception from `01-stages.md` §3-1.
- Removed two sentences that were given twice: the "ideal design / code health" line judges received from both `00-criteria.md` §3 and `02-judges.md` §1, and the challenger ⑥ rule repeated in `00-criteria.md` §7 (kept in `02-judges.md` §5).

## 0.15.1

No new `config.json` keys.

- `doctor.sh` warns when a repository has no `commands`, no `gradlew`, and a `package.json` without a `tsconfig.json`: the auto-detected test is `tsc --noEmit`, which fails in a JavaScript repository, so set `repos.<name>.commands.test`.

## 0.15.0

No new `config.json` keys.

- The chain records on each session in `chain.sessions[]` how many subagents it launched (`subagents`), counted from the transcripts Claude Code keeps under `~/.claude/projects/` (`null` when the session's transcript is not found). After the merge gate, a Stage 1 whose sessions launched no subagents stops the chain at `needs-human` ("Stage 1 ran without judges (0 subagents) — a person checks the review"); an unknown count does not block. Stage 1 is not rerun, since it has already posted.
- The merge gate reads the test result from the newest author pass that ran tests, so a later pass with nothing to answer (`tests.result: "skip"`) no longer hides an earlier `fail`.

## 0.14.1

No new `config.json` keys.

- `pr-quorum.sh learnings` stops before the `## Already in the rules` section of `learnings.md` (older files: `## 규칙에 이미 박은 것`); a file without that heading prints whole. Dream sessions still read the whole file.
- Review sessions run `init`, `lock` and `sha` as one Bash call joined with `&&`, then `ranges` on its own; the skill says not to append `echo $?`, `cd` or shell variables, which chain permissions deny, or `;`, so a failing step stops the call.
- `rules/01-stages.md` no longer spells out the commands `pr-quorum.sh pg6` runs, and its `meta.json` schema lists only the fields sessions read or write; `lock` and `attempts` are described in `docs/harness.md`.

## 0.14.0

No new `config.json` keys.

- When a PR's base is the repository's default branch, judges, challengers and V1–V3 get the target repository's root `REVIEW.md`, read from the base commit (`git show <base_sha>:REVIEW.md`), never from the PR. It may name paths to skip, lower the `minor`·`nit` cap, describe failures to grade higher, and add checks per axis; it cannot lower a grade, raise the budget, or change invalidation conditions, gates, the risk score or the merge gate (`rules/00-criteria.md` §0). V1 checks that the review followed it. Subfolder `REVIEW.md` files and `@` includes are not read. Example in `examples/REVIEW.md`.
- Each item in the author's `declined[]` has a `kind`: `wrong`, `intentional` or `out-of-scope` (pre-existing declines are `out-of-scope`).
- `dream.sh` reads the author's `declined[]`, counts declines by kind (`unknown` for items without one), flags an axis declined as `wrong` or `intentional` in two or more PRs, and has a new kind `move to lint/test` for a finding repeated across PRs that a grep or lint rule could express; it drafts the rule or test for a human to move into the target repository.
- `rules/03-risk.md`: a missed-defect row in the observation log ends with a `missed-by:` tag naming the layer that should have caught it.

## 0.13.0

No new `config.json` keys.

- A comment on a defect that is a pattern lists every place in the diff with the same pattern and the command that found them ("0 others" when there are none); places outside the diff go on their own line and the author does not fix them. The author fixes every listed place in the diff.
- Stage 1 can mark a defect the PR did not introduce as pre-existing: the same defect is at the base commit and the PR's change does not reach it. It keeps its grade, is labelled `issue (non-blocking) · pre-existing`, goes in the summary's pre-existing section (at most 3), and stays out of the blocking table and `blocking_open`; the author declines it with a reason starting "pre-existing". A pre-existing `critical`·`major` always gets a challenger. Stage 2 and 3 do not use the mark.
- `post-review` records `pre_existing` (from the comment's first line) and `base_anchor` on Stage 1 comments and summary items; PG6 compares both. After the merge gate, a pre-existing `critical` or `major` stops the chain at `needs-human` ("pre-existing defects near this PR: …").
- PG5 fails a `pre-existing` first line labelled `issue (blocking)`, and no longer asks a pre-existing `critical` for that label.
- `pr-quorum.sh init` copies the PR description into `meta.json` as `eval_body` when it sets `eval_sha` (again on `--reset-eval` or a new `eval_sha`, not on the same one). In Stage 2·3, F9 downgrades only for limits stated by Stage 1 — `eval_body` and the `TODO` comments and design docs at `eval_sha` — so a limit the author writes into the description after the review no longer lowers a grade. Old runs with no `eval_body` do not use the description in Stage 2·3.
- The Stage 1 summary's first line starts with the blocking count; PG2 checks it against the body.

## 0.12.0

New optional `config.json` key `repos.<name>.always_human`. Without it the chain behaves as in 0.11.0.

- `repos.<name>.always_human` lists path prefixes (no globs) that always go to a person. A PR touching one, at its new or old path, is raised from `low` to `medium` and stops at `needs-human`; higher levels and a secret's `critical` are unchanged, and so is the score. The risk `override` names the prefix and a file, joined with `; ` to the secret reason when both apply. `risk-audit.sh` scores without the list, so threshold tuning still reads the score alone.
- The `needs-human` reason ends with the override when there is one, so a 0-point `medium` says why it stopped.
- The risk scorecard gives each override reason its own line: a secret still says to remove and rotate it; an owner-listed path names the prefix and a file and keeps the level's action.
- The scorecard posts again on the same head when its level, score or override changes: `meta.risk.commented_sha` carries over only when the override is also the same, and the chain keys the scorecard `risk-<sha7>-<level>-<score>-<override hash>`. Before this, a rule change on the same head left the old scorecard up, though `rules/03-risk.md` said it posted again.
- `doctor.sh` fails when `always_human` is present and not a list of strings.

## 0.11.0

No new `config.json` keys.

- The merge gate holds every blocking comment until Stage 2 judges it `addressed`. Before this it read only the author session's own count of open blockers, so a blocking comment the author reported as fixed merged even when Stage 2 judged it `partial` or `not-addressed`, or when Stage 2 was skipped because nothing was pushed. Verdicts are merged across all Stage 2 passes, latest first, and a blocking code with no verdict holds too. Blocking means the comment's first line is labelled `issue (blocking)` (now recorded as `blocking` in `stage1[].comments`) or it is `critical`; old records count only `critical`. A blocking `S2-` comment raised after the last author pass stops with its own reason. The stop notice says a person can check the codes and merge by hand.
- Stage 1 writes the findings that went to the summary body to `summary-items.json` next to `summary.md`. `post-review` records them as `stage1[].summary_items` (`[]` without the file), the merge gate counts their blocking codes, Stage 2 judges them by code, and PG6 checks that the pre-post edit kept their count, codes, grades, blocking flags and anchors.
- PG5 fails a `critical` comment whose first line is not labelled `issue (blocking)`.
- The merge gate reads the head's CI checks. A failed check run (anything but success, neutral or skipped) or a failed or errored commit status blocks, naming the check. Checks still running are read again every 30 seconds for up to 10 minutes, then the chain stops at `blocked` with "run the chain again". A repository with no checks merges as before. The last read is kept in `chain.ci`.

## 0.10.1

- `watch.sh --cron` prints the two crontab lines with the plugin folder, `$HOME` and the same `PATH` as `--plist`, quoting the folder, lock and log for cron's `/bin/sh`. README Setup §5 uses it instead of a crontab with placeholders.

## 0.10.0

No new `config.json` keys. `models` changes meaning: a `null` or missing `session` or `subagent` now runs `claude-sonnet-5-5`; set it to `""` to keep Claude Code's default, as before.

- Chain sessions and their subagents run on Sonnet by default. In a 3-PR benchmark Sonnet found the same planted defects for about $2 per PR, against $15.5 on Claude Code's default model.
- `doctor.sh --init` also creates `~/.pr-quorum/profiles/`, `learnings.md` and `human-labels.md`, and copies `examples/profiles/generic.md` to `profiles/generic.md` when it is missing. It replaces nothing. README Setup §3 and §4 drop the `mkdir`, `touch` and `cp` steps.
- `watch.sh --plist` prints the macOS LaunchAgent with the plugin folder, `$HOME` and a `PATH` of the folders `claude`, `gh`, `jq` and `git` are found in. README Setup §5 uses it instead of a plist with placeholders.
- README Setup §1: a repository under a personal account cannot give a collaborator read, so the bot has write there; read applies to an organization's repository. `doctor.sh` no longer says to invite the bot "with read".

## 0.9.0

No new `config.json` keys. `templates/config.json` holds `__OWNER__`, `__BOT__` and `__REPO_PATH__` where it had sample logins and a sample path.

- `doctor.sh --init <repo-path>` writes `~/.pr-quorum/config.json` from the template when there is none: `owner` from the gh login, `bot` from the bot token's account (`pr-quorum.sh whoami`, still the only reader of `bot.env`), and one repository named after the clone's github.com `origin`, with its absolute path and owner. It writes nothing if any of these cannot be read, never overwrites an existing file, and then runs the usual checks. README Setup §3 uses it instead of copying and editing the template.
- `doctor.sh` reports the new template tokens as template values, so a hand-copied template still fails.

## 0.8.0

No new `config.json` keys. `templates/config.json` now starts from the `generic` profile with no `commands`, so build and test commands are detected (`gradlew`, `package.json`).

- Stop notices are no longer lost. A stop notice is skipped only when GitHub says the PR is merged or closed; a failed read of its state posts anyway, since the stop may be that very read failing. A risk scorecard that cannot be posted stops the chain as `blocked` with a notice, instead of ending `ready` or `needs-human` with nothing on the PR. A fork or large-PR notice that failed is posted again on the next run (its key adopts one already posted).
- A Stage 1 session that hits its cost or time cap, or leaves no record twice, sets `held-failed`, so the watcher no longer runs Stage 1 again with the same budget. The stop notice says how to resume.
- Stage 2 does not start a session when the first author pass pushed nothing and the head is the one Stage 1 judged. The chain records an empty Stage 2 pass (`skipped`) that Stage 3 and the merge gate read. This saves one session per such PR.
- The risk score counts `Dockerfile`, `*.Dockerfile`, `Dockerfile.<suffix>`, `Containerfile` and `compose`/`docker-compose` YAML files as files that run at build time, so a PR changing one of them is at least `medium` even with a test file alongside. Before this such a PR could be `low` and auto-merge.
- `doctor.sh` warns when a repository belongs to an organization whose members' PRs would be skipped by `trust`, when `limits` is missing, and when a repository has no `commands` and no `gradlew` or `package.json`. It fails when a `limits.*.budget_usd` is not a number, when the bot token cannot read a repository, when `bot` is the `owner`, and when a repository `path` is not absolute. `pr-quorum.sh whoami <repo>` also checks the bot can read that repository.
- README states the per-PR cost and the always-on machine in its first lines, and Setup copies the `generic` profile.

## 0.7.0

No new `config.json` keys.

- Sessions read GitHub only through `gh-get.sh`, and only the PR's own repository. `gh-get.sh` sends a request only when its first argument is `repos/<owner>/<repo>[/…]` for a repository in `config.json`. Inside the chain it also has to be the run's repository, which the chain passes in `PR_QUORUM_SLUG` (this can only narrow the list). Paths with `..`, `.`, `%`, `:` (an `owner:branch` compare reaches other forks) or a second endpoint are refused, and so is `search/…`. A `?query` is refused with a hint to pass it as `-f key=value`, which `gh api` sends as the query string with GET. The session templates no longer allow `gh pr view`, `gh pr diff`, `gh pr list`, `gh pr checks` or `gh search`, and the author skill reads the PR through `gh-get.sh`. Before this, text in a PR could make a session read another private repository with the user's gh login and post it in a comment.
- The watcher marks a chain that died after Stage 1 (killed, reboot, power loss: its lock pid is gone and its state is not an end state) as `blocked`, and posts one stop notice if the PR is open. Before this, the chain stayed in its in-progress state and the watcher skipped the PR as already reviewed, so nobody was told. The chain still does not resume on its own. The watcher also skips a PR whose chain is running (or still starting), instead of counting a failed attempt that could hold it at `held-failed`.
- `chain.sh` and `watch.sh` stop at start with exit 2 and the missing command's name when `claude`, `gh`, `jq` or `git` is not on `PATH`, instead of trying sessions that exit 127. A missing `jq` is no longer reported as "config.json is not valid JSON". `doctor.sh` prints the folder each command was found in, for the watcher's `PATH`.

## 0.6.0

No new `config.json` keys. `git` 2.31 or later is now required, and fork PRs stop before Stage 1.

- Repository git hooks no longer run in the chain. A repository that points `core.hooksPath` into its own tree (husky does) used to run a PR's hooks, or ones a build wrote into the worktree, on the author session's `git commit` and on `author-push.sh`'s `git push`, outside the build sandbox. The chain now gives every session `core.hooksPath=/dev/null` through `GIT_CONFIG_*`, which a session cannot override under its permissions. `author-push.sh` and the build's `git status` pass it with `-c`. This also turns off git-lfs's pre-push upload, so a PR that adds LFS objects needs a person to push them. The chain exits 2 before any session if `git` is older than 2.31, the first version that reads `GIT_CONFIG_*`, and `doctor.sh` checks the version.
- The scripts keep their temp files under `~/.pr-quorum/tmp/` instead of `$TMPDIR`. A process a sandboxed build left running could write `$TMPDIR` and rewrite the risk score file before the gate read it. The build sandbox cannot read or write `~/.pr-quorum`. The watcher's cleanup removes entries there older than a day, which a killed script leaves behind. A build's leftover processes are still not stopped on macOS ([`docs/harness.md`](docs/harness.md#3-1-build-sandbox) §3-1).
- `reply` and `comment` no longer post twice when a rerun follows a post whose response was lost or whose recording failed. A reply ends with a hidden marker (comment id, stage, head SHA), and an unrecorded bot reply with the same marker is recorded instead of posted again. `reply` exits 4 when it posts but cannot record. `comment` takes an optional key (`comment <repo> <pr> <file> [<key>]`) and skips posting when a bot comment with that key exists. The chain keys the risk scorecard, the stop notice, the large-PR notice, and the fork notice. A stop notice's key includes how many notices were recorded before it, so a stop that comes back after a different one is announced again.
- A PR whose head is in a fork (or a deleted fork) stops at `held-fork` before Stage 1 with one comment, instead of spending Stage 1 and then failing at the author's push. The watcher skips it like the other `held-*` states.
- CI: `.github/workflows/selftest.yml` runs `bash -n` and `selftest.sh` on macOS (`/bin/bash` 3.2) and Ubuntu for each PR. The Ubuntu job runs without `bwrap`: its build sandbox checks do not pass yet.

## 0.5.0

No new `config.json` keys. The risk score counts more files, so some PRs that were `low` now are not.

- The risk score counts more files that run in CI, at build or test time, or as agent configuration: composite actions (`.github/actions/`, and `action.yml` at the top level or under `.github/`), git hooks (`.husky/`, `.pre-commit-config.yaml`), `tox.ini`, `noxfile.py`, `build.rs`, `.mcp.json`, `CLAUDE.local.md`, and `CODEOWNERS` (removal included) each add 15 points, so a PR changing only one of them is `medium`. The plugin's own top-level `mcp.json`, which every chain session loads, counts toward the harness signal. A secret added to a `.toml`, `.ini`, or `.cfg` file counts like one in `.yml` (30, `critical`). Re-scoring the last 30 merged PRs gave no change.
- When the chain cannot read the PR head or state from GitHub after Stage 1 (the conflict check, the head check after an author pass, the merge gate), it stops at `blocked` (exit 4) and posts the stop notice, instead of exiting with the PR left unmerged and no comment, or running the next step on an empty value.
- New sample profile [`examples/profiles/generic.md`](examples/profiles/generic.md): stack-neutral judge sections with `<fill in>` lines only for project context and measurement baselines.
- `doctor.sh` reports template values left in `config.json` (`your-github-login`, `your-repo`, `/absolute/path/to/...`) as one `FAIL`, tells a missing or invisible repository (404) apart from a bot that is not a collaborator, prints the error when GitHub cannot be reached, warns when a profile is an unmodified copy of a sample or still has `<fill in` lines, and checks that each `repos.<name>.commands` entry can start (`./gradlew` with no `gradlew` in the repository is a `FAIL`; an npm-family command with no `package.json` is a warning).

## 0.4.0

New `config.json` keys are optional. Builds now run in a sandbox by default (first item), and session permissions are narrower; both can change what an existing setup is allowed to do.

- `pr-quorum.sh build` and `author-build` run the build command with an emptied environment inside an OS sandbox: `sandbox-exec` (Seatbelt) on macOS, `bwrap` (bubblewrap) on Linux. The build shell cannot read credential files (`~/.config`, `~/.ssh`, `~/.aws`, `~/.npmrc`, `~/.m2/settings.xml`, the bot token file, the macOS keychain, and others), cannot write outside the worktree, the temp folder, and its own cache root `~/.cache/pr-quorum-build/`, and cannot write the git dir. Network stays open. `build.sandbox` is `"require"` (default) or `"off"`; with `"require"` and no working sandbox the build exits 2 as not measured. `build.env_passthrough` lists extra variable names to keep; names that look like credentials are refused. A build that needs private-registry credentials from `~/.npmrc` or `~/.m2/settings.xml` needs `"off"`. The first sandboxed build downloads its Gradle distribution and dependencies into the new cache root. `doctor.sh` checks that the sandbox starts. Remaining risks are listed in `docs/harness.md` §3-1.
- Review and author sessions block reads outside their working folders (`permissions.blockReadsOutsideWorkingDirectories`; Claude Code 2.1.257 or later, which `doctor.sh` checks). `profiles/` and the plugin folder are opened with `--add-dir`; skills read `config.json` and `learnings.md` through the new `pr-quorum.sh config` and `pr-quorum.sh learnings`. The three session templates share one credential deny list, and sessions can no longer read local secret env files (`.env`, `.env.local`, `.env.*.local`, `.env.development`/`production`/`staging`/`test`, `.envrc`); `.env.example` and similar stay readable. `git diff`/`log`/`show --output` and `git diff --no-index` are denied, and `git worktree add` is allowed only into each repository's `<repo>-worktrees/` folder.
- The risk score counts dependency changes at 15 points, so a PR that changes only a manifest or lock file is `medium`. `buildSrc/`, `Makefile`, `.npmrc`, `.yarnrc(.yml)`, `conftest.py`, and `*.config.{js,ts,mjs,cjs,...}` count as build scripts, a plaintext token in `.npmrc` counts as a secret, and a renamed or copied file also counts at its old path. Past PRs #38 and #43 rescore from 50 to 55 (still `high`).
- `post-review` no longer posts a review twice when a rerun follows a post whose recording failed or whose response was lost. The review body ends with a hidden stage marker, and a bot review on the same SHA with that marker that `meta.json` does not know is recorded instead of posted again. GitHub reads retry up to 3 times on 5xx, 429, and secondary rate limits; writes are never retried.
- The watcher removes worktrees of PRs that GitHub reports as merged or closed, asking each PR's state directly (no 200-PR limit), skipping PRs whose chain is running, at most every 30 minutes. `watch.sh --gc-only` runs the cleanup at once.

## 0.3.0

New `config.json` keys are optional. With none of them set, the chain runs as in 0.2.1, except for how builds run (last item).

- PRs from trusted authors run the chain: `trust.authors` (logins) and `trust.associations` (GitHub `author_association` values, default `["OWNER"]`). Unknown association values stop the watcher and chain with exit 2; values beyond `OWNER`, `MEMBER`, `COLLABORATOR` log a warning. Skipped PRs log `author is not trusted (<login>, <association>)`.
- `repos.<name>.owner` sets a repository's GitHub owner, so one `config.json` can hold personal and organization repositories. Missing, it is the top-level `owner`. The watcher searches once per owner.
- Only github.com is supported. With `GH_HOST` set to another host, `watch.sh`, `chain.sh`, `pr-quorum.sh`, and `doctor.sh` exit 2 before reading or posting anything.
- `limits.<step>.budget_usd` and `limits.<step>.timeout_min` cap each chain session (`stage1`, `stage2`, `stage3`, `author`), and `limits.stage1.max_rounds` caps Stage 1 rounds (5 when missing). A session cut by a cap is not retried; the chain stops at `blocked` with the cap in the reason. `models.session` and `models.subagent` pick the session and subagent models. The template sets sample limits.
- A failed watcher search (expired token, rate limit, network) logs `error — search failed` and exits 2 instead of reporting no review requests. The search asks for up to 100 PRs per owner and warns when it hits that.
- `scripts/doctor.sh` checks the first-run setup, one line per check, and exits 2 on any `FAIL`. `pr-quorum.sh whoami` prints the bot token's login.
- Every post and push is scanned for tokens first. `pr-quorum.sh`, `author-reply.sh`, and `author-push.sh` refuse (exit 3) a body or commit holding a GitHub token pattern or a known token value; `author-push.sh` scans each pushed commit.
- Sessions can no longer edit `meta.json`. Stage 2 and Stage 3 records go through new `pr-quorum.sh` subcommands: `stage2-begin`, `verdicts`, `stage3-replies`.
- The risk score counts code under nested `docs/` and `contents/` folders (only top-level ones are documents), `doctor.sh` and `token-scan.sh` as harness scripts, and build, dependency, and test files of Maven, Python, Go, and Rust.
- Builds and tests run only through `pr-quorum.sh build` (review sessions) and `pr-quorum.sh author-build` (the author session), which run `repos.<name>.commands.{build,test,lint}`. Without `commands` they fall back to `./gradlew` or `npm run build`/`npm run lint`/`npx --no -- tsc --noEmit`, as before. The session settings no longer allow `./gradlew`, `npm`, or `npx` directly, so a profile or local setup that called them must use the wrapper.

## 0.2.1

- Axis names in posted comments and the summary legend (names and headers) follow the PR's language, like the rest of the review. When the profile is in another language, the session translates the names and keeps one translation per axis for the whole PR. Before, they were copied from the profile, so a Korean PR got English axis names with an English profile.

## 0.2.0

- Docs, prompts, and script messages are in English.
- Stored values (verdicts, grades, status) and the posted Stage 2 verdict line now use English IDs: `addressed`·`partial`·`not-addressed`·`regressed`, `critical`·`major`·`minor`·`nit`, `pending`·`running`·`done`·`held-large`·`held-failed`. Readers still accept the old Korean values, so existing runs in `~/.pr-quorum/runs/` keep working.
- Review text follows the language of the PR.
- `README.ko.md` and `README.zh-CN.md` translate the README. Each records the `README.md` commit it follows, and `scripts/selftest.sh` warns when a translation falls behind.

## 0.1.1

- `pr-quorum.sh` rejects, with exit 1 before calling GitHub, a repository name not in `repos` of `config.json` and a SHA that is not 7–40 hex characters.

## 0.1.0

First public release. Moved a review harness that ran inside a personal repository into a Claude Code plugin.

Two things were fixed before release.

- `reply`, `patch`, and `patch-review` in `pr-quorum.sh` exit 1 before calling GitHub when given a non-numeric comment or review id.
- The risk scorecard comment the bot leaves points to either "auto-merge" or "a human merges" depending on the `auto_merge` setting, and links to the rule document in this repository.
