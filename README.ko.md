<p align="right">
  <a href="./README.md">English</a> | <strong>한국어</strong> | <a href="./README.zh-CN.md">简体中文</a>
</p>

> [영어판](./README.md)을 번역한 문서입니다. 내용이 다르면 영어판을 기준으로 합니다. 기준: `README.md` @ `ed90745`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="pr-quorum" width="240">
  </picture>
</p>

여러 Claude 세션이 GitHub PR 을 리뷰하고 지적이 정말 고쳐졌는지 확인하는 Claude Code 플러그인입니다. 위험이 낮은 PR 은 머지까지 할 수 있습니다.

## 기획 의도와 실측 결과

AI 가 코드를 쓰는 속도를 사람의 검증이 따라가지 못합니다. pr-quorum 은 사람보다 먼저 PR 을 읽고, 저자가 리뷰를 반영한 뒤에는 문제가 정말 고쳐졌는지 확인합니다.

quorum(정족수)은 회의가 결정을 내리려면 반드시 있어야 하는 [최소 인원](https://www.law.cornell.edu/wex/quorum)입니다. 여기서는 세션 하나의 판단만으로 PR 을 머지하지 않는다는 뜻입니다. 위원 4인이 관점을 나눠 리뷰하고, 게이트 두 개를 통과해야 pr-quorum 이 머지합니다. 첫 리뷰가 위원 없이 돌았으면 PR 을 사람에게 넘깁니다. 투표로 정하지는 않으므로, 꼭 고쳐야 할 결함을 지적한 코멘트가 하나라도 열려 있으면 머지하지 않습니다.

| 해결하려는 문제 | pr-quorum 이 하는 일 | 실행 기록으로 확인한 결과 |
|---|---|---|
| AI 가 쓴 코드의 결함을 사람보다 먼저 찾아야 한다 | Stage 1 에서 위원 4인이 PR 을 리뷰한다 | PR 200개의 첫 리뷰에서 인라인 코멘트로 804건을 지적했다. 대부분 `minor` 나 `nit` 이고, `major` 지적이 나온 PR 은 14개다 |
| "고쳤다"는 저자의 말뿐이다 | Stage 2 가 코멘트마다 수정 커밋과 대조한다 | 코멘트 890건 중 34건(PR 30개)이 처음에는 통과하지 못했고, 다시 고친 뒤 통과했다. 이 중 1건은 커밋으로 확인했다. 저자가 바꿨다고 한 문자가 그대로 남아 있다가 다음 커밋에서 없어졌다 |
| 수정이 다른 곳을 망가뜨린다 | Stage 2 가 수정 때문에 생긴 결함을 찾고, Stage 3 이 빌드와 테스트를 다시 돌린다 | Stage 2 가 수정 때문에 생긴 `major` 결함 8건(PR 8개, 대부분 테스트)을 찾았고, 8건 모두 머지 전에 다시 고쳤다. 이 중 1건은 빌드로 확인했다. 다시 고치자 실패하던 빌드가 통과했다 |
| PR 을 어떻게 검증했는지 답할 수 없다 | 실행마다 지적과 판정을 저장한다 | 저장소 3개에서 실행한 252건(2026-08-20~11-27)의 기록이 남아 있다 |

표의 위 세 줄은 가장 많이 실행한 저장소의 기록입니다. 커밋이나 빌드로 확인한 2건을 빼면 판정과 심각도는 Claude 가 매긴 값입니다. 놓친 결함이 몇 건인지, 다른 리뷰 도구보다 더 많이 찾는지는 이 기록으로 알 수 없습니다.

<p align="center">
  <img src="assets/review-summary-ko.png" alt="PR #68 에 봇이 남긴 리뷰 요약" width="49%">
  <img src="assets/inline-comment-ko.png" alt="PR #68 의 인라인 코멘트와 후속 판정" width="49%">
</p>

위 이미지는 봇이 PR #68 에 남긴 리뷰입니다. 리뷰는 PR 에 쓰인 언어로 작성합니다.

**비용과 시간:** 가장 많이 실행한 저장소에서 Sonnet 으로 Stage 3 까지 진행한 체인 195건을 보면 Claude 사용료의 중앙값은 $7.0(가운데 80%는 $4.2~10.1), 소요 시간의 중앙값은 20분(12~33분)이었습니다. 다른 저장소의 체인 21건은 $1.4~19.3 이 들었고, 이 중 7건은 Stage 1 비용을 뺀 값입니다. 봇으로 쓸 별도의 GitHub 계정과 상시 켜 둘 머신도 필요합니다.

## 이렇게 설계한 이유

| 설계 | 이유 | 근거와 확인한 효과 |
|---|---|---|
| 위원 4인이 리뷰 관점을 설계와 데이터, 동시성과 장애, 인터페이스와 성능, 테스트와 유지보수로 나눠 맡는다. 서로의 결과는 보지 않는다 | 위원마다 볼 것이 줄고, 한 위원의 실수가 다른 위원에게 옮지 않는다. 해당하는 관점마다 판정을 남겨야 하므로 빠뜨린 관점이 드러난다 | Anthropic 은 [고려할 점마다 호출을 나누고](https://www.anthropic.com/engineering/building-effective-agents) [평가 항목마다 심사자를 따로 두라고](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) 권한다. 반면 2026년에 나온 [코드 리뷰](https://arxiv.org/abs/2611.23283) 연구와 [패치 검증](https://arxiv.org/abs/2511.16708) 연구에서는 역할을 나눠도 에이전트 하나보다 낫지 않았다. pr-quorum 에서는 이 차이를 재지 않았다 |
| 반박자가 코드를 열어 심각한 지적을 반박해 보고, 검증자 셋이 리뷰를 다시 확인한다 | 지적한 세션이 그 지적을 스스로 확정하지 않게 한다 | LLM 은 [외부 피드백 없이는 자기 추론을 잘 고치지 못한다](https://arxiv.org/abs/2310.01798). 이 단계가 틀린 지적을 얼마나 걸러 내는지는 재지 않았다 |
| 지적마다 네 등급(`critical`·`major`·`minor`·`nit`) 중 하나와 근거를 붙인다. 리뷰에 총점은 매기지 않는다 | 저자가 꼭 고칠 것을 바로 알 수 있고, 점수를 두고 다툴 일이 없다 | Google 은 [코멘트에 심각도를 표시하라고](https://google.github.io/eng-practices/review/reviewer/comments.html) 권한다. 효과는 재지 않았다 |
| 리뷰와 별도로 PR 의 머지 리스크를 0~100점으로 매긴다. LLM 이 아니라 스크립트가 어떤 파일이 얼마나 바뀌었는지를 보고 계산한다 | 같은 diff 에는 늘 같은 점수가 나와야 한다 | LLM 이 매긴 점수는 [실행할 때마다 달라질 수 있다](https://arxiv.org/abs/2405.01724). 기록에 남은 점수 173건을 다시 계산했더니 모두 같았다. 머지된 PR 573건(pr-quorum 이 리뷰하지 않은 PR 포함)을 보면, 나중에 fix PR 의 원인으로 밝혀진 것이 `low` 는 259건 중 13건(5.0%), `medium` 이상은 314건 중 24건(7.6%)이다. 차이가 작아 우연일 수 있으므로 `low` 가 안전하다는 뜻은 아니다 |

위원은 모두 Claude 라서 같은 결함을 함께 놓칠 수 있습니다. 출처별 인용문과 한계는 [`docs/criteria-sources.md`](docs/criteria-sources.md#where-the-design-choices-come-from)(영문)에 있습니다.

## 동작 방식

PR 의 리뷰어로 봇 계정을 지정하면 나머지는 자동으로 진행됩니다.

| 스테이지 | 하는 일 |
|---|---|
| Stage 1 · review | 위원 4인이 리뷰하고, 반박자가 `critical`·`major` 지적을 다시 확인한다. 검증자 셋은 근거, 인용, 저자가 반론할 만한 곳을 확인한다. 봇은 요약 1건과 인라인 코멘트를 올린다 |
| 저자 | 별도 세션이 코드를 고쳐 사용자의 gh 계정으로 PR 브랜치에 push 한다. force push·머지·승인은 하지 않는다 |
| Stage 2 · followup | 스레드마다 `addressed`(반영)·`partial`(부분)·`not-addressed`(미반영)·`regressed`(고치다가 새 결함을 만듦) 중 하나로 답한다 |
| Stage 3 · measured | 고친 커밋으로 빌드와 테스트를 다시 돌리고, 리뷰가 놓친 결함을 찾는다 |
| 게이트 | 머지 게이트가 blocking 코멘트, 테스트, CI 를 확인한다. 그다음 리스크 게이트가 PR 에 0~100점을 매긴다 |

```mermaid
flowchart TD
  G(["저자 루프<br/>이후"]) --> MG{"머지 게이트<br/>열린 blocking 0<br/>regressed 0<br/>테스트 실패 0<br/>CI 통과<br/>head 리뷰 완료"}
  MG -- "아니오" --> B[blocked]
  MG -- "놓쳤거나 원래 있던<br/>critical/major,<br/>또는 Stage 1 위원 0명" --> H
  MG -- "예" --> RG{"리스크 게이트<br/>0–100점"}
  RG -- "low (0–14)" --> A{"auto_merge"}
  A -- true --> M["merged"]
  A -- "false (기본값)" --> R["ready<br/>사람이 머지한다"]
  RG -- "medium 이상" --> H["needs-human<br/>사람이 리뷰하고<br/>머지한다"]
```

리스크 점수는 코드 품질을 평가하지 않습니다. 인증, 비밀 값, CI, 빌드 스크립트, 하니스 자체, `repos.<name>.always_human` 에 적은 경로를 건드린 PR 은 자동으로 머지하지 않습니다.

변경 파일이 50개를 넘거나 변경 줄이 3,000줄을 넘는 PR, 그리고 fork 에서 온 PR 은 Stage 1 전에 보류합니다.

자세한 규칙(영문): [스테이지](rules/01-stages.md) · [등급과 근거](rules/00-criteria.md) · [위원](rules/02-judges.md) · [리스크 점수](rules/03-risk.md) · [기준의 출처](docs/criteria-sources.md)

## 요구사항

- macOS 또는 Linux(WSL2 포함). Windows 네이티브는 지원하지 않는다
- [Claude Code](https://code.claude.com/docs) 2.1.257 이상, 본인 계정으로 로그인한 `gh`, `jq`, `git` 2.31 이상
- Linux 에서는 빌드 샌드박스용 `bwrap`(bubblewrap)
- 별도의 GitHub 봇 계정([설정 §1](#1-봇-계정))
- 상시 켜 둔 머신. watcher 와 체인이 여기서 돈다
- github.com 의 저장소. GitHub Enterprise Server 와 ghe.com 은 지원하지 않는다

## 설치

체인은 clone 한 폴더에서 돕니다. 아래의 `<plugin-dir>` 는 그 폴더의 절대 경로입니다. 경로에 `|` 나 `&` 가 들어 있으면 안 됩니다.

```bash
git clone https://github.com/thswlsqls/pr-quorum.git <plugin-dir>
```

이 clone 은 main 에 두고, 하니스는 다른 clone 이나 worktree 에서 고칩니다. 그래야 고치는 중인 하니스로 실제 리뷰가 돌지 않습니다.

평소 쓰는 Claude Code 세션에서도 스킬을 부르려면 플러그인을 설치합니다. 체인은 이 설치본을 쓰지 않습니다.

```
/plugin marketplace add thswlsqls/pr-quorum
/plugin install pr-quorum@pr-quorum
```

## 설정

### 1. 봇 계정

본인의 GitHub 봇 계정을 만듭니다. 봇은 리뷰와 코멘트만 올리고, 승인이나 변경 요청은 하지 않습니다.

- 저장소마다 봇을 **collaborator** 로 초대하고, 봇 계정으로 초대를 수락한다. 조직 저장소에서는 **read** 를 준다. 개인 계정의 저장소에서는 GitHub 가 모든 collaborator 에게 write 를 주므로 봇 토큰으로 push 할 수 있다. 토큰은 토큰 파일에만 둔다
- 봇 계정으로 classic PAT 를 만든다. scope 는 public 저장소면 `public_repo`, private 저장소면 `repo` 다

### 2. 토큰 파일

```bash
mkdir -p ~/.config/pr-quorum
cat > ~/.config/pr-quorum/bot.env <<'ENV'
PR_QUORUM_BOT_TOKEN=<bot-PAT>
ENV
chmod 600 ~/.config/pr-quorum/bot.env
```

이 파일은 커밋하지 않습니다. `<plugin-dir>/scripts/pr-quorum.sh whoami` 를 실행하면 토큰의 계정이 나옵니다.

### 3. `~/.pr-quorum/config.json`

```bash
<plugin-dir>/scripts/doctor.sh --init <repo-path>
```

`<repo-path>` 는 리뷰할 저장소의 로컬 clone 입니다. 이 명령은 [`templates/config.json`](templates/config.json) 으로 `config.json` 을 채우고, 예시 프로파일과 `learnings.md`(리뷰 세션이 읽는 학습 기록), `human-labels.md`(사람이 봇 코멘트를 채점한 기록)를 만든 뒤 점검합니다. 이미 있는 파일은 덮어쓰지 않습니다. 저장소를 더하거나 키를 바꾸려면 `config.json` 을 고칩니다.

| 키 | 뜻 |
|---|---|
| `owner` | 본인 GitHub 로그인. `repos` 에 있는 저장소의 기본 소유자다 |
| `bot` | 봇 로그인. 토큰의 계정과 같아야 한다 |
| `auto_merge` | 두 게이트를 통과한 PR 을 체인이 머지할지 정한다. 기본값 `false`. 켜기 전에 [`rules/03-risk.md`](rules/03-risk.md) 와 [`scripts/risk.jq`](scripts/risk.jq) 의 경로 패턴이 본인 저장소에 맞는지 확인한다 |
| `require_tests` | `true` 면 테스트가 `pass` 로 측정돼야 한다. 기본값 `false` 면 앞선 패스가 실패하지 않은 한 `not measured` 도 통과한다 |
| `ci_clears_test_fail` | `true` 면 같은 head 의 CI 가 모두 통과했을 때 저자 패스의 테스트 `fail` 을 CI 결과로 바꾼다. PR 이 CI 정의를 바꾸면 적용하지 않는다. 기본값 `false` |
| `ci_test_checks` | `ci_clears_test_fail` 을 적용하려면 통과해야 하는 체크. 기본값 `[]` 면 모든 체크가 통과했는지만 본다 |
| `ci_protected_paths` | 추가로 보호할 경로의 정규식. PR 이 이 경로를 바꾸면 `ci_clears_test_fail` 을 적용하지 않는다. 워크플로가 실행하는 스크립트를 넣는다. 기본값 `[]` |
| `mcp` | `false` 면 세션에 MCP 서버를 붙이지 않는다. 기본값 `true` 면 제3자 문서 서버인 context7 을 붙인다 |
| `trust` | 누구의 PR 에 체인을 돌릴지 `authors`(로그인) 또는 `associations`(GitHub `author_association` 값)로 정한다. 기본값은 저장소 소유자뿐이다 |
| `repos` | 저장소마다 clone 의 절대 경로(`path`, `*` 와 `[` 는 쓸 수 없다)와 프로파일(`profile`)을 적는다 |
| `repos.<name>.owner` | 최상위 `owner` 와 다를 때의 소유자. 조직 저장소면 지정한다 |
| `repos.<name>.commands` | `build`, `test`, `lint` 명령. 없으면 Gradle 이나 npm 을 자동으로 찾는다. npm 의 기본 테스트는 TypeScript 타입 검사이므로, TypeScript 저장소가 아니면 `commands.test` 를 지정한다 |
| `repos.<name>.required_checks` | 머지 게이트를 통과하려면 PR head 에 있어야 하는 체크. 기본값 `[]` 면 CI 체크가 없는 head 도 통과하므로, CI 가 항상 돌아야 하는 저장소는 지정한다 |
| `repos.<name>.always_human` | 항상 사람에게 넘길 경로 접두사(glob 은 쓸 수 없다) |
| `repos.<name>.peers` | 이 저장소의 세션이 읽어도 되는 다른 등록 저장소. 하나도 읽지 못하게 하려면 `[]`. 기본값은 전부다 |
| `repos.<name>.cleanup_local` | `true` 면 watcher 가 머지된 PR 의 다른 worktree 와 로컬 브랜치도 지운다. Git 이 무시하는 파일도 함께 지운다. 커밋하거나 머지하지 않은 작업은 남긴다 |
| `build.sandbox` | `"require"`(기본값)면 빌드를 OS 샌드박스 안에서 돌린다. `"off"` 면 샌드박스 없이 돌린다. Docker, 키체인, 레지스트리 자격 증명이 필요한 빌드에 쓴다 |
| `build.env_passthrough` | 빌드에 더 넘길 환경 변수. 자격 증명처럼 보이는 이름은 거부한다. 기본값 `[]` |
| `limits` | 단계(`stage1`, `stage2`, `stage3`, `author`)마다 `budget_usd` 와 `timeout_min`, 그리고 `stage1.max_rounds`(기본값 5). 비용이나 시간 키가 없으면 상한도 없다 |
| `models` | `session`, `subagent`, `effort`. 기본 모델은 `claude-sonnet-5-5` 이고, `""` 면 Claude Code 기본값을 쓴다 |

### 4. 프로파일

프로파일은 리뷰 관점과 위원마다 볼 것을 정합니다. `~/.pr-quorum/profiles/generic.md` 의 `<fill in>` 줄을 채웁니다. Spring Boot 면 [`backend.md`](examples/profiles/backend.md), Next.js 면 [`frontend.md`](examples/profiles/frontend.md) 를 같은 폴더에 복사하고 `profile` 을 그 이름으로 바꿔도 됩니다.

저장소에 더 둘 수 있는 파일:

- 루트의 `REVIEW.md` 는 건너뛸 경로 같은 리뷰 규칙을 더한다. PR 의 변경분이 아니라 base 커밋에서 읽는다([예시](examples/REVIEW.md))
- `.github/` 의 [`pull_request_template.md`](examples/pull_request_template.md) 는 어떻게 테스트했는지, 무엇이 깨질 수 있는지, 어떻게 되돌리는지 묻는다

그다음 `<plugin-dir>/scripts/doctor.sh` 를 실행합니다. 점검 결과를 한 줄씩 출력하고, `FAIL` 이 있으면 exit 2 로 끝납니다.

### 5. watcher (선택)

watcher 는 60초마다 봇에게 온 리뷰 요청을 찾아 체인을 한 번에 하나씩 돌립니다. watcher 가 없으면 [체인을 직접 돌립니다](#체인-직접-돌리기). 아래 명령은 셸의 `PATH` 를 기록하므로, `claude`, `gh`, `jq`, `git` 이 모두 실행되는 셸에서 돌립니다.

macOS:

```bash
<plugin-dir>/scripts/watch.sh --plist > ~/Library/LaunchAgents/io.github.thswlsqls.pr-quorum.plist
launchctl load ~/Library/LaunchAgents/io.github.thswlsqls.pr-quorum.plist
```

Linux 에서는 아래 명령이 출력한 줄을 `crontab -e` 로 넣습니다.

```bash
<plugin-dir>/scripts/watch.sh --cron
```

- **cron 대신 systemd**: `OnBootSec=1min` 과 `OnUnitActiveSec=1min` 을 함께 둔 timer 로 `Type=oneshot` 서비스를 띄운다. 서비스에 `PATH` 를 지정하고, 사용자 timer 면 `loginctl enable-linger` 를 실행한다
- **WSL2**: `/etc/wsl.conf` 의 `[boot]` 아래에 `systemd=true` 를, `%UserProfile%\.wslconfig` 의 `[general]` 아래에 `instanceIdleTimeout=-1` 을 둔다. 로그온할 때 작업 스케줄러로 distro 를 띄우고, Windows 가 절전으로 들어가지 않게 한다

한 번만 시험하려면 `<plugin-dir>/scripts/watch.sh --once` 를 실행합니다.

## 사용법

`<repo>` 는 `config.json` 의 `repos` 에 적은 저장소 이름이고, `<pr>` 은 PR 번호입니다.

### PR 리뷰 받기

PR 을 draft 가 아닌 상태로 열고 봇 계정을 리뷰어로 지정합니다. 체인은 1분 안에 시작합니다. 진행 상황은 이렇게 봅니다.

```bash
tail -f ~/Library/Logs/pr-quorum-watch.log   # cron: ~/.pr-quorum/watch.log
jq '{status, chain}' ~/.pr-quorum/runs/<repo>-pr<pr>/meta.json
```

| 끝난 상태 | 뜻 | 할 일 |
|---|---|---|
| `merged` | `auto_merge: true` 에서 두 게이트를 통과했다 | 없음 |
| `ready` | 두 게이트를 통과했지만 `auto_merge` 가 꺼져 있다 | 직접 머지한다 |
| `needs-human` | 리스크가 `medium` 이상이거나, 놓쳤거나 원래 있던 `critical`/`major` 결함이 나왔거나, Stage 1 에서 위원이 돌지 않았다 | 직접 리뷰하고 결정한다 |
| `blocked` | 머지 게이트 실패, 머지 충돌, `limits` 상한, head 변경, 세션 기록 없음 중 하나다 | 봇 코멘트에 적힌 원인을 고치고 체인을 다시 돌린다 |

### 체인 직접 돌리기

체인은 멈춘 곳부터 이어서 돕니다.

```bash
<plugin-dir>/scripts/chain.sh <repo> <pr>
```

### 스테이지 하나만 돌리기

`chain.sh` 를 한 번 돌린 뒤, 체인과 같은 권한으로 Claude Code 를 띄웁니다.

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

크기 때문에 보류된 PR 을 리뷰하려면 Stage 1 에 `--approve` 를 붙입니다.

### 유지보수

| 명령 | 쓰는 때 |
|---|---|
| `git -C <plugin-dir> pull --ff-only` | 체인을 새 버전으로 올릴 때. clone 은 저절로 갱신되지 않는다 |
| `claude plugin update pr-quorum@pr-quorum` | 마켓플레이스 설치본을 올릴 때 |
| `<plugin-dir>/scripts/doctor.sh` | 설정을 마쳤거나 `config.json` 을 고쳤을 때 |
| `<plugin-dir>/scripts/dream.sh [<repo>-pr<N>...]` | 지난 실행에서 배운 점을 모을 때. `learnings.md` 에 넣을 것은 직접 정한다 |
| `<plugin-dir>/scripts/risk-audit.sh <repo> [N]` | 자동 머지 기준을 조정할 때. 머지된 PR 의 리스크 점수를 이후의 수정·revert 와 나란히 보여 준다 |
| `<plugin-dir>/scripts/selftest.sh` | 게이트 스크립트를 고쳤을 때 |

바뀐 내용은 [`CHANGELOG.md`](CHANGELOG.md) 에 있습니다.

## 문제 해결

| 증상 | 할 일 |
|---|---|
| watcher 로그: `error — search failed (<owner>): …` | `doctor.sh` 를 실행한다. 만료된 토큰은 `bot.env` 에서 바꾸고, 호출 한도에 걸렸으면 풀릴 때까지 기다린다 |
| watcher 로그: `warning — search for <owner> hit --limit 100` | 100건을 넘는 요청은 놓칠 수 있다. 오래된 PR 에서 봇을 뺀다 |
| watcher 로그: `skip <repo>#<pr> — author is not trusted …`, 또는 `chain.sh` 가 exit 3 | 믿을 수 있는 사람이면 `trust.authors` 에 로그인을 더한다 |
| `budget cap $… reached` 나 `wall-clock cap of … min reached` 로 `blocked` | 상한을 올리고 체인을 다시 돌린다. Stage 1 잠금이 남아 있으면 `<plugin-dir>/scripts/pr-quorum.sh unlock <repo> <pr>` 를 실행한다 |
| Stage 3 이 빌드나 테스트를 `not measured` 로 적는다 | `repos.<name>.commands` 를 지정한다 |
| `GH_HOST=… — pr-quorum supports only github.com` | watcher 와 체인이 도는 환경에서 `GH_HOST` 를 지운다 |

## 보안

- 신뢰한 저자의 PR 글은 본인 계정으로 push 하고 머지하는 세션에 들어간다. 그렇게 해도 되는 사람만 신뢰 목록에 넣는다. 조직에서는 구성원 전체를 뜻하는 `MEMBER` 보다 로그인을 쓴다
- 세션은 허용 목록에 있는 도구만 쓰고 토큰 파일은 읽지 못한다. 리뷰 세션은 `scripts/pr-quorum.sh` 로만 글을 올린다. 저자 세션은 `scripts/author-push.sh` 로만 push 하고, 이 스크립트는 force push 와 다른 브랜치를 거부한다
- 테스트는 PR 이 바꿀 수 있는 코드를 실행하므로 환경 변수를 비운 OS 샌드박스에서 돌린다. 샌드박스가 막지 않는 것은 [`docs/harness.md`](docs/harness.md#3-1-build-sandbox) §3-1 에 있다
- 머지 게이트는 저자 세션이 보고한 테스트 결과를 믿고, 앞선 패스가 실패하지 않은 한 `not measured` 도 통과시킨다. 테스트 파일이 없어지거나, skip 표시가 늘거나, assert 줄이 줄면 `needs-human` 으로 멈춘다. 기대값을 바꾼 것은 잡지 못한다
- 올리는 글과 push 하는 커밋은 모두 토큰이 있는지 검사한다. 글자가 그대로 맞는 것만 잡고, 나누거나 인코딩한 토큰은 잡지 못한다
- 코드와 PR 글은 Claude Code 를 거쳐 Anthropic 으로 간다. 세션은 제3자인 [context7](https://context7.com) 에도 질의할 수 있고, 이 질의는 토큰 검사를 거치지 않는다. `"mcp": false` 로 끈다. 세션은 `config.json` 의 모든 저장소를 읽을 수 있다. `repos.<name>.peers` 로 좁힌다

## 기여

이슈와 PR 을 환영합니다. [`CONTRIBUTING.md`](CONTRIBUTING.md) 를 참고해 주십시오.

## 라이선스

[MIT](LICENSE)
