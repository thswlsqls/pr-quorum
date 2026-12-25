<p align="right">
  <a href="./README.md">English</a> | <strong>한국어</strong> | <a href="./README.zh-CN.md">简体中文</a>
</p>

> 이 문서는 [영어판](./README.md)을 번역한 문서입니다. 내용이 다를 경우 영어판을 기준으로 합니다. 기준: `README.md` @ `4df5972`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="pr-quorum" width="240">
  </picture>
</p>

<p align="center">
  <img src="assets/review-summary-ko.png" alt="PR #68 에 봇이 남긴 리뷰 요약" width="49%">
  <img src="assets/inline-comment-ko.png" alt="PR #68 의 인라인 코멘트와 후속 판정" width="49%">
</p>

위 이미지는 실제 PR #68 에 봇이 게시한 리뷰입니다. 리뷰는 PR 에 사용된 언어를 따릅니다. Stage 1 에서는 suggestion 1건, nitpick 1건, 잘한 점 1건을 남겼습니다. Stage 2 에서는 두 지적을 모두 `addressed` 로 판정했고, Stage 3 에서는 누락된 결함을 찾지 못했습니다. 리스크 점수는 0점(`low`)이었으며, 체인은 PR 을 머지했습니다.

pr-quorum 은 여러 Claude 세션을 활용해 GitHub PR 을 리뷰하는 Claude Code 플러그인입니다. 저자 세션이 리뷰 내용을 반영하면 별도 단계에서 수정 사항을 확인하고 빌드와 테스트를 다시 실행합니다. 이후 리스크 점수를 바탕으로 머지 여부를 결정합니다.

세션은 기본적으로 Sonnet 을 사용합니다. 가장 많이 실행한 저장소에서 Stage 3 까지 진행한 체인 195건(2026-11-03~21, 버전 0.16~0.22)은 Claude 사용료의 중앙값이 $7.0, 소요 시간의 중앙값이 20분이었습니다. 가운데 80%는 $4.2~10.1 이 들고 12~33분이 걸렸으며, 가장 비싼 체인은 $15.5 였습니다. 다른 백엔드 저장소에서 그전에 실행한 14건(2026-10-25~27, 버전 0.10~0.15)은 $1.4~4.4(중앙값 $2.7)가 들었고, 4~12분(중앙값 8분)이 걸렸습니다. 같은 저장소에서 2026-10-28 에 실행한 추가 7건은 Stage 1 을 체인 외부에서 수행했으며, 이를 제외해도 비용은 $7.0~19.3, 소요 시간은 12~43분이었습니다. 이 저장소에서 Claude Code 기본 모델을 사용했을 때는 비용이 $11~30, 소요 시간이 19~47분이었습니다. Sonnet 은 결함 6개를 심은 PR 3건으로 진행한 벤치마크를 기준으로 선택했습니다. 결함 라벨은 사람이 아닌 Claude 가 지정했습니다. 모델별 1회 실행에서는 두 모델 모두 결함 6개를 모두 찾았고, PR 당 비용은 약 $2 대 $15.5였습니다. 이후 Sonnet 실행에서는 5~6개를 찾았습니다. 이 표본만으로 두 모델의 리뷰 품질이 같다고 결론 내릴 수는 없습니다. 봇 전용 GitHub 계정과 상시 실행할 머신이 필요합니다([요구사항](#요구사항) 참고).

PR 의 리뷰어로 봇 계정을 지정하면 이후 절차가 자동으로 진행됩니다. 봇은 사람 리뷰어와 마찬가지로 요약 1건과 코드 행에 연결된 인라인 코멘트를 게시합니다.

## 기획 의도와 실측 결과

AI 가 코드를 쓰는 속도를 사람의 검증이 따라가지 못합니다. pr-quorum 은 사람보다 먼저 PR 을 읽고, 저자가 리뷰를 반영한 뒤에는 정말 고쳐졌는지까지 확인하려고 만들었습니다.

| 해결하려는 문제 | pr-quorum 이 하는 일 | 실행 기록으로 확인한 결과 |
|---|---|---|
| "고쳤다"는 저자의 말뿐이다 | Stage 2 가 코멘트마다 수정 커밋과 대조하고, 고쳐지지 않은 것은 돌려보낸다 | 가장 많이 실행한 저장소에서 Stage 2 가 코멘트 890건을 판정했다. 이 중 34건(PR 30개)은 처음에 `addressed` 를 받지 못했고, 다시 고친 뒤 `addressed` 가 됐다. 1건은 커밋으로 확인했다. 저자가 바꿨다고 한 문자가 그 커밋에 남아 있었고, 다음 커밋에서 사라졌다 |
| 수정이 다른 곳을 망가뜨린다 | Stage 2 가 수정이 만든 결함을 찾고, Stage 3 이 빌드와 테스트를 다시 돌린다 | 같은 저장소에서 Stage 2 가 수정 때문에 생긴 `major` 결함 8건(PR 8개, 대부분 테스트)을 찾았다. 8건 모두 머지 전에 다시 고쳤다. 1건은 빌드로 확인했다. 수정이 테스트 컴파일을 깨뜨렸고, 다시 고친 뒤 빌드가 통과했다 |
| PR 을 어떻게 검증했는지 답할 수 없다 | 실행마다 지적과 판정을 저장한다 | 저장소 3개에서 실행한 252건(2026-08-20~11-27)의 기록이 남아 있고, 위 숫자도 이 기록에서 셌다 |

커밋이나 빌드로 확인한 2건을 빼면 판정과 심각도는 Claude 가 매긴 값입니다. 이 숫자는 덜 고친 수정을 머지 전에 잡아냈다는 것을 보여 줍니다. 놓친 결함이 몇 건인지, 다른 리뷰 도구보다 더 많이 찾는지는 보여 주지 않습니다.

## 동작 방식

| 스테이지 | 하는 일 |
|---|---|
| Stage 1 · review | 위원 4인이 리뷰 축을 나눠 맡아 서로의 결과를 모른 채 리뷰한다. 반박자가 `critical`(치명)·`major`(중대) 지적을 코드로 다시 확인하고(10건까지는 전부, 넘으면 `critical` 전부에 `major` 로 3건까지 채움), 검증자 셋이 리뷰를 다시 읽는다. 패턴인 결함은 diff 안의 모든 위치를 한 지적에 나열하고, 이 PR 이 들여오지 않은 결함은 pre-existing 으로 표시해 머지를 막지 않는다. 요약은 blocking 지적 개수로 시작한다. 최대 `limits.stage1.max_rounds` 라운드(템플릿 3, 키가 없으면 5). 이 상한은 세션이 지키고, 체인이 강제하는 것은 `limits` 의 시간·비용뿐이다 |
| 저자 | 별도 세션(`/pr-quorum:author`)이 코드를 고쳐 사용자의 gh 계정으로 PR 브랜치에 push 한다. force push·머지·승인은 하지 않는다 |
| Stage 2 · followup | 스레드마다 `addressed`(반영)·`partial`(부분)·`not-addressed`(미반영)·`regressed`(역행, 고치다가 새 결함을 만듦) 중 하나로 답한다 |
| Stage 3 · measured | 고친 커밋으로 빌드와 테스트를 다시 돌리고, 리뷰가 놓친 결함(`P`)을 찾는다 |

<details>
<summary>Stage 1 · review (위원 → 반박자 → 검증자)</summary>

```mermaid
flowchart TD
  subgraph J["위원 4인 · 축을 나눠 맡음 · 서로의 결과를 모름"]
    direction LR
    J1[위원 1] ~~~ J2[위원 2] ~~~ J3[위원 3] ~~~ J4[위원 4]
  end
  J --> D["같은 수정끼리<br/>중복 제거"]
  D --> C["반박자가<br/>critical·major<br/>지적마다 확인"]
  C --> DR["요약 초안<br/>+ 코멘트"]
  DR --> V["검증자 셋이<br/>초안을 확인"]
  V --> X{"종료 조건<br/>수렴했나,<br/>라운드<br/>상한인가,<br/>같은 곳을<br/>4번 고쳤나?"}
  X -- "아니오" --> J
  X -- "예" --> P(["요약과 인라인<br/>코멘트를 올림<br/>수렴 못 했으면<br/>못 채운 항목을<br/>함께 적음"])
```

수렴: [`rules/01-stages.md`](rules/01-stages.md) §4 의 종료 조건. 라운드 상한은 `config.json` 의 `limits.stage1.max_rounds` 이고, 없으면 5다.

Stage 1 전에 변경 파일이 50개를 넘거나 변경 줄이 3,000줄을 넘는 PR 은 `held-large` 로 보류되고 체인은 `blocked` 에서 멈춘다. fork 에서 온 PR 도 같은 방식으로 `held-fork` 로 보류되고 코멘트가 하나 남는다. author 단계가 PR 브랜치에 수정을 push 하는데, fork 의 브랜치는 저장소 밖에 있기 때문이다. Stage 1 뒤에 main 과 충돌하는 PR 도 여기서 멈춘다.

</details>

<details>
<summary>Stage 2 · followup (코멘트마다 판정 하나)</summary>

```mermaid
flowchart TD
  IN(["봇 코멘트<br/>+ 수정 커밋"]) --> L
  subgraph L["위원 4인 · 관점 하나씩"]
    direction LR
    L1["L1 수정의<br/>충실도"] ~~~ L2["L2 정확성,<br/>역행"] ~~~ L3["L3 문서와<br/>코드 일치"] ~~~ L4["L4 재발<br/>방지"]
  end
  L --> V{"코멘트마다<br/>판정"}
  V -- regressed --> C["반박자가<br/>다시 확인"]
  V -- "addressed · partial ·<br/>not-addressed" --> D["답글 초안<br/>+ 새 코멘트<br/>최대 3건"]
  C --> D
  D --> P(["스레드마다<br/>한 번 답함"])
```

Stage 2 는 저자가 Stage 1 코멘트를 고친 뒤에 돌고(그 수정이 아무것도 push 하지 않았으면 체인은 대신 빈 패스를 기록한다), Stage 3 뒤 저자의 두 번째 패스가 push 했으면 한 번 더 돈다.

`regressed` 판정이 하나라도 남거나, 최신 판정이 `addressed` 가 아닌 blocking 코멘트가 있으면 머지 게이트가 막힌다. 관점: [`rules/01-stages.md`](rules/01-stages.md) §2-1.

</details>

<details>
<summary>Stage 3 · measured (측정한 뒤 결함을 출처별로 나눔)</summary>

```mermaid
flowchart TD
  IN(["고친 커밋"]) --> S
  subgraph S["동시에 진행"]
    direction LR
    J["위원 4인<br/>Stage 1 축"] ~~~ M["worktree 에서<br/>빌드·테스트"]
  end
  S --> C["반박자가<br/>P 와 critical<br/>마다 확인"]
  C --> O{"결함마다<br/>출처 분류"}
  O -- "P: 리뷰가 놓침" --> NP["새 리뷰<br/>코멘트"]
  O -- "Q: 일부만 고침<br/>N: 수정이 만듦" --> T["Stage 2<br/>스레드에 답함"]
  NP --> G{"critical/major<br/>P 가 있나?"}
  G -- "예" --> H["게이트에서<br/>needs-human"]
  G -- "아니오" --> OK(["평소대로<br/>게이트 진행"])
```

Stage 3 은 첫 Stage 2 뒤에 한 번 돈다.

측정할 수 없는 것은 `not measured` 로 적는다. 출처 분류: [`rules/01-stages.md`](rules/01-stages.md) §2-2.

</details>

<details>
<summary>머지 게이트와 리스크 게이트</summary>

```mermaid
flowchart TD
  G(["저자 루프<br/>이후"]) --> MG{"머지 게이트<br/>blocking 0<br/>열린 blocking 0 (Stage 2)<br/>regressed 0<br/>테스트 실패 0<br/>CI 통과<br/>head 리뷰 완료"}
  MG -- "아니오" --> B[blocked]
  MG -- "Stage 3 에서<br/>놓친 critical/major<br/>발견" --> H
  MG -- "pre-existing<br/>critical/major" --> H
  MG -- "Stage 1 이<br/>심사위원 0명" --> H
  MG -- "예" --> RG{"리스크 게이트<br/>0–100점"}
  RG -- "low (0–14)" --> A{"auto_merge"}
  A -- true --> M["merged<br/>(gh pr merge)"]
  A -- "false (기본값)" --> R["ready<br/>사람이<br/>머지한다"]
  RG -- "medium 이상" --> H["needs-human<br/>사람이 리뷰하고<br/>머지한다"]
```

세션이 `limits` 의 예산이나 시간 상한에 걸려도 체인은 게이트 전에 `blocked` 에서 멈춘다.

</details>

리스크 게이트는 코드 품질이 아니라 어떤 파일을 얼마나 바꿨는지만 본다. 인증·비밀값·CI·빌드 스크립트·하니스 자신을 건드린 PR 은 점수가 올라 자동 머지되지 않는다. `repos.<name>.always_human` 에 적은 경로를 건드린 PR 도 마찬가지다. 규칙: [`rules/03-risk.md`](rules/03-risk.md).

## 설계 원칙

- **근거에 등급을 매긴다.** 지적에는 저장소 규범 문서, 공식 문서 인용, `file:line`, 직접 실행한 결과 중 하나가 붙어야 한다. 근거가 뒷받침하는 범위를 넘은 주장은 뺀다([`rules/00-criteria.md`](rules/00-criteria.md) §4).
- **리뷰에 점수를 쓰지 않는다.** 등급은 `critical`·`major`·`minor`(경미)·`nit`(사소) 넷뿐이고, 잘한 점을 최소 한 건 적는다.
- **확정된 사실은 `frozen.md` 에 고정한다.** 새 근거 없이는 라운드마다 같은 논쟁을 되풀이하지 않는다.
- **리뷰 전에 밝힌 한계만 등급을 낮춘다.** Stage 2·3 은 `meta.json` 에 보관한 Stage 1 시점의 PR 설명을 읽는다. author 가 나중에 덧붙인 한계 문장으로는 등급이 내려가지 않는다.
- **모두 들여다볼 수 있다.** 규칙은 [`rules/`](rules/), 위원 지시는 [`rules/02-judges.md`](rules/02-judges.md), 게이트는 [`scripts/`](scripts/), 라운드별 기록은 `~/.pr-quorum/runs/` 에 있다.

### 기준의 출처

리뷰 축과 축마다 어디까지 문제 삼을지는 공개된 가이드라인에서 가져왔고, 규칙마다 인용문이 말하는 범위를 넘지 않게 정했다.

<details>
<summary>출처와 인용문</summary>

| 하니스의 규칙 | 출처 | 근거가 된 문장 |
|---|---|---|
| 설계를 가장 먼저 본다 — `R-A` 가 첫 축이고 중복 제거에서 J1 이 우선인 이유 | Google, [What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html) | "The most important thing to cover in a review is the overall design of the CL." |
| 동시성을 별도 축(`R-C`)으로 떼어 낸다 | 같은 문서, Functionality 절 | "…if there is some sort of **parallel programming** going on in the CL that could theoretically cause deadlocks or race conditions." |
| 테스트 축의 판정 문구 — "테스트가 있는가"가 아니라 "깨졌을 때 실패하는가" | 같은 문서, Tests 절 | "Will the tests actually fail when the code is broken?" |
| 잘한 점을 최소 한 건 반드시 적는다 | 같은 문서 Good Things 절 · [Conventional Comments](https://conventionalcomments.org/) | "If you see something nice in the CL, tell the developer…" · "Try to leave at least one of these comments per review." |
| 판정 문구가 "이상적인 설계인가"가 아니라 "코드 헬스를 악화시키는가" | Google, [The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html) | "reviewers should favor approving a CL once it is in a state where it definitely improves the overall code health of the system being worked on, even if the CL isn't perfect." |
| 근거 없는 취향은 `nitpick` 까지만 쓴다 | 같은 문서 | "On matters of style, the style guide is the absolute authority. Any purely style point (whitespace, etc.) that is not in the style guide is a matter of personal preference." |
| 코멘트 라벨 표기 — `issue (blocking)` · `suggestion` · `nitpick (non-blocking)` · `praise` | [Conventional Comments](https://conventionalcomments.org/) | 라벨 + 괄호 표시(blocking / non-blocking) 형식을 그대로 따랐다 |
| 보안 축(`R-I`)의 첫 항목이 인가 누락인 이유 | OWASP, [ASVS 5.0.0](https://github.com/OWASP/ASVS/blob/v5.0.0/5.0/en/0x17-V8-Authorization.md) V8 Authorization, 8.2.2 (Level 1) | "Verify that the application ensures that data-specific access is restricted to consumers with explicit permissions to specific data items to mitigate insecure direct object reference (IDOR) and broken object level authorization (BOLA)." |
| 토큰·자격증명이 로그에 남는 것을 결함으로 보는 근거 | [같은 표준](https://github.com/OWASP/ASVS/blob/v5.0.0/5.0/en/0x25-V16-Security-Logging-and-Error-Handling.md) V16 Security Logging and Error Handling, 16.2.5 (Level 2) | "Verify that when logging sensitive data, the application enforces logging based on the data's protection level. For example, it may not be allowed to log certain data, such as credentials or payment details. Other data, such as session tokens, may only be logged by being hashed or masked, either in full or partially." |

테스트 축이 세게 몰아붙이지 않는 것은 근거 문장 *"Ask for unit, integration, or end-to-end tests **as appropriate** for the change."* 가 선택지형이라서다. "이런 테스트가 없으니 blocking" 이라고 쓰면 인용을 넘어선다.

Google eng-practices 저장소는 아카이브 상태이며(마지막 push 2024-09-19) 위 인용은 그 시점 기준이다. ASVS 는 점검표로 돌리지 않는다. 요구사항 상당수가 PR diff 에 드러나지 않는 설정·실행 환경을 봐야 판정되기 때문이다.

</details>

리뷰 축의 정의는 [`examples/profiles/`](examples/profiles/) 에 있다.

## 요구사항

- macOS, 또는 Linux(Windows 의 WSL2 포함). 스크립트는 bash 이고 macOS 전용 명령을 쓰지 않는다. macOS 에 묶인 것은 `watch.sh --plist` 가 출력하는 LaunchAgent 뿐이다. Windows 네이티브(PowerShell, cmd)는 지원하지 않는다
- [Claude Code](https://code.claude.com/docs) 2.1.257 이상, 본인 계정으로 로그인한 `gh`, `jq`, `git` 2.31 이상
- Linux 에서는 빌드 샌드박스용 `bwrap`(bubblewrap). macOS 에는 `sandbox-exec` 가 기본으로 들어 있다
- 별도의 GitHub 봇 계정([설정](#1-봇-계정) 참고)
- 상시 켜 둔 머신. watcher 가 여기서 폴링하고, 체인도 여기서 사람 없이 Sonnet 기준 약 12~33분(중앙값 20분), 가끔 40분 넘게 돈다
- github.com 의 저장소. GitHub Enterprise Server 와 ghe.com 은 지원하지 않는다
- 기본으로는 저장소 소유자가 연 PR 만 돌고 나머지는 건너뛴다. 팀원의 PR 도 돌리려면 `trust.authors` 나 `trust.associations` 에 넣고, 조직 저장소는 `repos.<name>.owner` 를 지정한다([설정 §3](#3-pr-quorumconfigjson)). 신뢰한 저자의 PR 본문과 diff 는 본인 gh 계정으로 push·머지하는 세션에 그대로 들어가므로, 그렇게 해도 되는 사람만 신뢰한다

## 설치

평소 쓰는 Claude Code 세션에서 스킬을 부르려면 마켓플레이스로 설치한다.

```
/plugin marketplace add thswlsqls/pr-quorum
/plugin install pr-quorum@pr-quorum
```

무인 체인은 이 설치본을 쓰지 **않는다**. 체인은 `--setting-sources ""` 로 돌아 사용자 설정으로 켠 플러그인을 싣지 않고, 고정된 경로도 필요하다. 그래서 clone 한 폴더를 `--plugin-dir` 로 싣는다. 이 문서에서 `<plugin-dir>` 는 그 clone 의 절대 경로다. 이 경로에 `|`·`&` 가, `repos.*.path`(설정 §3)에 `*`·`[` 가 있으면 안 된다. 이스케이프 없이 권한 규칙에 들어간다.

```bash
git clone https://github.com/thswlsqls/pr-quorum.git <plugin-dir>
```

이 clone 은 main 에 두고, 하니스 수정은 다른 clone 이나 worktree 에서 한다. 고치던 중인 하니스로 실제 리뷰가 돌지 않게 하기 위해서다.

## 설정

pr-quorum 이 파일을 두는 곳:

```text
~/.config/pr-quorum/bot.env          봇 PAT (chmod 600)
~/.pr-quorum/
├── config.json                      owner · bot · auto_merge · repos
├── profiles/<profile>.md            저장소별 리뷰 축
├── learnings.md                     리뷰 세션이 읽는 학습 기록
├── human-labels.md                  사람이 봇 코멘트를 채점한 기록
├── settings.json                    리뷰 세션 권한 (chain.sh 가 렌더링)
├── author-settings.json             저자 세션 권한 (chain.sh 가 렌더링)
└── runs/<repo>-pr<N>/               PR 별 상태와 로그
<parent of repo clone>/<repo>-worktrees/
├── pr-author-<N>/                   저자의 worktree
└── pr-quorum-<N>-<sha7>/            측정한 커밋마다 하나씩 생기는 Stage 3 worktree
```

### 1. 봇 계정

자기 GitHub 봇 계정을 따로 만든다. 공용 봇은 없다.

- 리뷰할 저장소마다 **collaborator** 로 초대하고, 봇으로 로그인해 초대를 수락한다. 리뷰 요청을 받는 데는 이걸로 충분하다. 조직 저장소라면 **read** 를 준다. 개인 계정의 저장소는 collaborator 에게 read 를 줄 수 없으므로(GitHub 가 `Cannot assign permission of read` 로 거절한다) 봇이 write 를 갖는다.
- 봇 계정으로 PAT 를 만든다. public 저장소는 scope `public_repo` 인 classic 토큰이면 된다. 봇이 collaborator 로 들어간 private 저장소는 scope `repo` 를 쓴다. 외부 collaborator 는 classic 토큰만 쓸 수 있다.
- 두 scope 모두 봇이 write 권한을 가진 저장소에 쓸 수 있다. 조직 저장소에서는 봇을 read 로 두어 이 토큰으로 push 할 수 없게 한다. 개인 계정에서는 봇이 write 를 가지므로 이 토큰으로 그 저장소에 push 할 수 있다. 토큰은 토큰 파일(2단계)에만 둔다.

봇은 리뷰와 코멘트만 올린다. 승인이나 변경 요청은 하지 않는다.

### 2. 토큰 파일

```bash
mkdir -p ~/.config/pr-quorum
cat > ~/.config/pr-quorum/bot.env <<'ENV'
PR_QUORUM_BOT_TOKEN=<bot-PAT>
ENV
chmod 600 ~/.config/pr-quorum/bot.env
```

키 이름은 `GH_TOKEN` 도 된다. 이 파일은 `scripts/pr-quorum.sh` 가 읽고, `scripts/token-scan.sh` 가 저자 패스가 푸시하거나 게시하는 글에 토큰이 섞이지 않게 하려고 읽는다. 리뷰 세션은 읽지 못하게 막혀 있다. 절대 커밋하지 않는다. `<plugin-dir>/scripts/pr-quorum.sh whoami` 는 토큰의 계정을 출력한다.

### 3. `~/.pr-quorum/config.json`

```bash
<plugin-dir>/scripts/doctor.sh --init <repo-path>
```

`<repo-path>` 는 저장소의 로컬 clone 이다. `doctor.sh --init` 은 `config.json` 이 없을 때 [`templates/config.json`](templates/config.json) 으로 만든다. `owner` 는 gh 로그인, `bot` 은 2단계 토큰의 계정이고, `repos` 에는 clone 의 `origin` 이름을 딴 저장소 하나가 그 경로와 소유자로 들어간다. 이 가운데 하나라도 읽지 못하면 아무것도 쓰지 않고 `FAIL` 을 출력한다. 이미 있는 `config.json` 은 덮어쓰지 않는다. `profiles/` 와 그 안의 `generic` 견본 프로파일 사본, `learnings.md`, `human-labels.md` 도 없으면 만들고, 있는 것은 바꾸지 않는다. 그다음 점검을 이어 가며, 프로파일 점검은 4단계를 마칠 때까지 경고한다. 저장소를 더하거나 키를 바꾸려면 파일을 고친다.

| 키 | 뜻 |
|---|---|
| `owner` | 본인 GitHub 로그인. `repos` 중 소유자를 따로 지정하지 않은 저장소의 소유자다. watcher 는 소유자마다 그 저장소들에서 리뷰 요청을 찾는다 |
| `bot` | 1단계에서 만든 봇 로그인. 토큰의 계정과 같아야 한다 |
| `auto_merge` | 두 게이트를 지난 PR 을 체인이 머지할지. 기본값 `false` 면 체인은 `ready` 에서 멈춘다. 리스크 규칙의 경로 패턴은 처음 만든 저장소에 맞춰져 있으니, 켜기 전에 [`rules/03-risk.md`](rules/03-risk.md) 와 [`scripts/risk.jq`](scripts/risk.jq) 가 자기 저장소에 맞는지 확인한다 |
| `require_tests` | `true` 면 저자 패스가 테스트를 `pass` 로 잰 경우에만 머지 게이트를 통과한다. `not measured` 나 테스트를 돌리지 않은 경우도 막는다. 기본값 `false` 면 앞 패스가 실패하지 않은 한 `not measured` 는 통과한다 |
| `ci_clears_test_fail` | `true` 면 헤드의 CI 체크가 모두 초록으로 끝났을 때, 가장 최근 저자 패스가 같은 헤드에서 기록한 테스트 `fail`(또는 `require_tests` 아래의 미측정)을 머지 게이트가 CI 결과로 대신한다. 레지스트리 정책·장애처럼 코드와 무관한 실패로 저자 패스 상한에 걸렸을 때 쓴다. 헤드가 바뀌었거나, 체크가 없거나, 빨간·진행 중 체크가 있으면 적용하지 않는다. PR 이 CI 정의(`.github/workflows/`, `.github/actions/` 등 CI 설정 파일)를 바꾸었거나 파일 목록을 읽지 못해도 적용하지 않는다. PR 은 자기가 돌리는 워크플로를 고칠 수 있기 때문이다. 대신한 사실은 `meta.json` 의 `chain.tests_from_ci` 에 남는다. 기본값 `false` |
| `ci_test_checks` | `ci_clears_test_fail` 이 적용되려면 헤드에 있고 초록이어야 하는 체크 이름 목록. 상관없는 초록 체크가 테스트 실패를 지우지 못하게 한다. 기본값 `[]` 이면 모두 끝난 초록 롤업이면 된다 |
| `ci_protected_paths` | PR 이 바꾸면 `ci_clears_test_fail` 적용을 거부할 경로를 더하는 확장 정규식 목록(워크플로가 실행하는 스크립트 등). 기본값 `[]`. 한계: CI 는 PR 의 코드를 돌리므로, CI 가 실행하는 패키지 스크립트나 테스트 설정을 PR 이 바꾸면 여전히 초록이 될 수 있다. 저자 패스의 테스트 명령도 같은 스크립트를 돌리고, 테스트 파일은 테스트 약화 검사가 본다. 워크플로가 따로 스크립트를 돌리면 그 경로를 여기 더한다 |
| `repos.<name>.required_checks` | 머지 게이트를 통과하기 전에 PR head 에 붙어 있어야 하는 체크 이름. 기본값 `[]`: CI 체크가 하나도 없는 head 는 실패도 진행 중도 없어 게이트의 CI 부분을 통과한다. CI 가 반드시 돌아야 하는 저장소에 설정하면, 트리거되지 않았거나 아직 붙지 않은 워크플로가 머지를 막는다(`required CI check missing … run the chain again`). |
| `mcp` | `false` 면 체인 세션에 MCP 서버를 하나도 붙이지 않는다. 기본값 `true` 면 [`mcp.json`](mcp.json) 의 context7 문서 서버(제3자)를 붙인다 |
| `trust` | 누구의 PR 이 체인을 돌리는지. `authors`(로그인 목록) 또는 `associations`(GitHub `author_association` 값). 없으면 `associations` 는 `["OWNER"]`. GitHub 가 쓰지 않는 값이 있으면 watcher 와 체인이 exit 2 로 멈추고, `OWNER`, `MEMBER`, `COLLABORATOR` 밖의 값은 경고를 남긴다. 조직이라면 로그인 목록이 낫다. `MEMBER` 는 조직 전원이다 |
| `repos` | 저장소 이름마다 로컬 clone 의 절대 경로(`path`)와 쓸 프로파일(`profile`) |
| `repos.<name>.owner` | 그 저장소의 GitHub 소유자(사용자 또는 조직). 없으면 최상위 `owner` |
| `repos.<name>.commands` | 세션이 PR worktree 에서 돌리는 `build`, `test`, `lint` 명령. 명령 안의 `<target>` 은 실행마다 채워진다. 없으면 Gradle worktree 에서는 `./gradlew [<target>:]build` 와 `test`, 그 밖에는 `npm run build`, `npm run lint`, 테스트로 `npx --no -- tsc --noEmit` 을 돌린다. 이 테스트는 TypeScript 타입 검사라서, TypeScript 가 아닌 저장소는 `commands.test` 를 지정한다. 명령이 없는 종류는 `not measured` 로 기록된다 |
| `repos.<name>.always_human` | 언제나 사람에게 넘길 경로 접두사(glob 아님, 예: `["src/billing/", "scripts/release.sh"]`). 이 가운데 하나를 건드린 PR 은 위험도가 적어도 `medium` 이 되어 체인이 `needs-human` 에서 멈춘다. 점수는 바뀌지 않는다. 없으면: 없음([`rules/03-risk.md`](rules/03-risk.md) Levels) |
| `repos.<name>.peers` | 이 저장소의 세션이 읽어도 되는 다른 등록 저장소 목록(예: `["backend"]`, 없으면 `[]`). 키가 없으면 등록된 모든 저장소와 그 worktree 를 연다 |
| `repos.<name>.cleanup_local` | `true` 이면 watcher 가 `<name>-worktrees` 의 다른 worktree 와 로컬 브랜치도 PR 이 머지된 뒤에 지운다. 지운 worktree 안의 Git 무시 파일도 함께 없어진다. 커밋하지 않은 변경, 머지된 PR 에 없는 커밋, 같은 이름으로 열린 PR 이 있는 브랜치, `main`·`master`·기본 브랜치는 남긴다. 원격 브랜치는 GitHub 설정(**Automatically delete head branches**)이 맡는다. 키가 없으면 `pr-quorum-*` 와 `pr-author-*` worktree 만 지운다 |
| `build.sandbox` | `"require"`(기본): 빌드와 테스트를 OS 샌드박스 안에서 돌리고, 샌드박스가 뜨지 않는 머신에서는 `not measured` 로 기록한다. `"off"`: 샌드박스 없이 돌린다. Docker, 키체인, 또는 샌드박스가 가리는 `~/.npmrc`·`~/.m2/settings.xml` 의 사설 레지스트리 자격 증명이 필요한 빌드용이다 |
| `build.env_passthrough` | 빌드가 추가로 넘겨받을 환경 변수 이름(기본 `[]`. 이 밖에는 비운 환경으로 시작한다). 자격 증명처럼 보이는 이름(`*TOKEN*`, `*SECRET*`, `*KEY*`)은 거부하므로, 레지스트리 자격 증명은 이 길로 넘길 수 없다 |
| `limits` | 단계(`stage1`, `stage2`, `stage3`, `author`)마다 `budget_usd` 와 `timeout_min`(실제 경과 시간). `stage1.max_rounds` 는 Stage 1 라운드 상한(없으면 5). 키가 없으면 상한도 없다. 상한에 걸려 끊긴 세션은 재시도하지 않고 체인은 `blocked` 로 멈춘다 |
| `models` | `session` 은 체인 세션마다 쓸 모델, `subagent` 는 위원 등 서브에이전트의 모델. `null` 이거나 없으면 `claude-sonnet-5-5`, `""` 이면 Claude Code 기본값. `effort` 는 `low`·`medium`·`high`·`xhigh`·`max` 중 하나로, 체인 세션마다 `--effort` 로 넘긴다. `null` 이거나 없으면 Claude Code 기본값. `meta.json` 의 세션 기록마다 `model`·`subagent_model`·`effort` 가 남는다 |

`repos.<name>.always_human`, `repos.<name>.commands`, `repos.<name>.peers`, `repos.<name>.cleanup_local` 을 뺀 모든 키와 예시 값은 [`templates/config.json`](templates/config.json) 에 있다. 0.3.0 과 0.4.0 에서 추가된 키는 선택이고, 없으면 체인은 전과 같이 동작한다. 다만 빌드는 샌드박스 안에서 돌고, 0.10.0 부터 세션은 Sonnet 으로 돈다(`models`). 템플릿에는 예시 `limits`(Stage 1 은 3 라운드)가 들어 있으니, 그 상한을 쓰지 않으려면 키를 지운다.

`learnings.md` 는 PR 을 거치며 쌓이는 학습 기록으로, 리뷰 세션이 읽는다. `human-labels.md` 는 사람이 봇 코멘트를 채점하는 곳이다. PR 마다 저장소 clone 옆 `<repo-name>-worktrees/` 아래에 worktree 가 생긴다.

### 4. 프로파일

프로파일은 리뷰 축과 위원마다 볼 것·보지 않을 것을 정한다. 프로파일 하나를 자기 저장소에 맞게 고친다. `~/.pr-quorum/profiles/` 아래 파일 이름이 `profile` 값이 된다.

`doctor.sh --init` 이 [`generic.md`](examples/profiles/generic.md)를 `~/.pr-quorum/profiles/generic.md` 로 복사해 두었다. `<fill in>` 줄을 채우면 어느 스택에나 맞는다. 템플릿의 `profile` 도 `generic` 이다. Spring Boot 백엔드나 Next.js 프런트엔드라면 [`backend.md`](examples/profiles/backend.md)나 [`frontend.md`](examples/profiles/frontend.md)를 대신 그곳에 복사하고 `profile` 을 그에 맞춘다. 프로파일이 견본을 고치지 않은 사본이거나 그 줄이 남아 있으면 `doctor.sh`가 경고한다.

저장소 루트에 `REVIEW.md` 가 있으면, 기본 브랜치로 가는 PR의 리뷰는 PR 자신의 변경이 아니라 base 커밋에서 이 파일을 읽는다. 그래서 관리형 Code Review와 같은 파일을 쓸 수 있다. 이 파일로 건너뛸 경로를 정하고, `minor`·`nit` 상한을 낮추고, 더 높은 등급으로 볼 실패를 적고, 축마다 볼 것을 더할 수 있다. 등급을 낮추거나, 예산을 늘리거나, 게이트를 바꿀 수는 없다([`rules/00-criteria.md`](rules/00-criteria.md) §0). 예시는 [`examples/REVIEW.md`](examples/REVIEW.md)에 있다.

선택 사항으로, [`examples/pull_request_template.md`](examples/pull_request_template.md)를 저장소의 `.github/pull_request_template.md`로 복사할 수 있다. 이 템플릿은 변경을 어떻게 테스트했는지, 무엇이 깨질 수 있는지, 어떻게 되돌리는지를 묻는다. 리뷰는 PR 설명을 그 PR이 밝힌 요구사항과 한계로 읽는다. 템플릿은 author 세션이 아니라 PR을 연 사람이 채운다.

그다음 `<plugin-dir>/scripts/doctor.sh` 로 설정을 점검한다. 명령과 Claude Code·git 버전, `config.json` 과 그 `limits`, 저장소마다 경로·프로파일·빌드 명령, gh 로그인과 조직 저장소의 `trust`, 토큰 파일의 권한·계정·읽기 권한, 봇 초대 수락 여부, 빌드 샌드박스를 한 줄씩 출력하고, `FAIL` 이 하나라도 있으면 exit 2 로 끝난다. `--init` 이 없으면 읽기만 하고, 아무것도 올리지 않는다.

### 5. watcher (선택)

watcher 는 60초마다 봇에게 온 리뷰 요청을 찾는다. watcher 가 없으면 리뷰를 요청해도 아무 일도 없고, 체인을 손으로 돌려야 한다([사용법](#사용법)). macOS 에서는 `watch.sh --plist` 로 LaunchAgent 를 써서 load 한다. 플러그인 폴더, 홈 폴더, 그리고 `claude`·`gh`·`jq`·`git` 이 있는 폴더로 만든 `PATH` 를 채워 주므로, 이 명령들을 쓰는 셸에서 실행한다. 그 안의 `caffeinate -i` 가 머신이 잠들지 않게 한다.

```bash
<plugin-dir>/scripts/watch.sh --plist > ~/Library/LaunchAgents/io.github.thswlsqls.pr-quorum.plist
launchctl load ~/Library/LaunchAgents/io.github.thswlsqls.pr-quorum.plist
```

launchd 없이 한 번만 시험하려면 `<plugin-dir>/scripts/watch.sh --once` 를 실행한다. watcher 는 PR 을 한 건씩 처리하고, 머신이 꺼져 있던 동안 들어온 요청은 다시 켜지면 처리한다.

Linux(클라우드 VM, Windows 의 WSL2)에서는 cron 이나 systemd timer 로 `watch.sh` 를 1분마다 실행한다. macOS 전용인 `caffeinate` 는 뺀다.

- **로그인**: 브라우저가 없는 머신에서 `gh` 는 화면에 뜨는 device code 나 `gh auth login --with-token` 으로, Claude Code 는 `claude` 를 한 번 실행해 로그인한다. Claude Code 는 로그인 정보를 `~/.claude/.credentials.json` 에 저장하므로 cron 과 systemd 작업도 이를 그대로 쓴다.
- **cron**: launchd 와 달리 cron 은 체인이 도는 중에도 watcher 를 또 띄우므로 작업은 watcher 를 `flock -n` 으로 감싸 실행한다. 감싸지 않으면 같은 PR 에 체인이 하나 더 붙어, 한 번만 시도한 PR 이 `held-failed` 로 멈출 수 있다. `watch.sh --cron` 은 `--plist` 와 같은 폴더와 `PATH` 를 채운 crontab 두 줄을 출력하므로, `claude`·`gh`·`jq`·`git` 을 쓰는 셸에서 실행하고 그 출력을 `crontab -e` 로 넣는다.

  ```bash
  <plugin-dir>/scripts/watch.sh --cron
  ```

- **systemd**: `OnBootSec=1min` 과 `OnUnitActiveSec=1min` 을 함께 둔 timer 로 `Type=oneshot` 서비스를 띄운다. `OnUnitActiveSec=` 만 두면 timer 가 한 번도 동작하지 않는다. timer 는 서비스가 도는 동안 다시 띄우지 않으니 `flock` 은 필요 없다. `PATH` 는 서비스의 `Environment=` 로 지정하고, 사용자 timer 라면 로그아웃한 뒤에도 돌도록 `loginctl enable-linger` 를 실행한다.
- **WSL2**: `/etc/wsl.conf` 의 `[boot]` 아래 `systemd=true` 를 두고 `wsl --shutdown` 을 실행한다. WSL 은 15초 동안 유휴 상태인 distro 를 내리고, Windows 에 로그인할 때 distro 를 띄우지도 않는다. 그러니 `%UserProfile%\.wslconfig` 의 `[general]` 아래 `instanceIdleTimeout=-1` 을 두고, 작업 스케줄러로 로그온 때 `wsl.exe -d <distro>` 를 실행한다. Windows 도 절전에 들어가지 않게 한다.

## 사용법

아래에서 `<repo>` 는 `config.json` 의 `repos` 아래 저장소 이름이고, `<pr>` 은 PR 번호다.

### PR 리뷰 받기

PR 을 draft 가 아닌 상태로 열고 봇 계정을 리뷰어로 지정한다. 1분 안에 watcher 가 체인을 띄우고, 체인은 Stage 1 부터 머지 판단까지 이어 돈다.

진행 상황은 watcher 로그(cron 에서는 `~/.pr-quorum/watch.log`)나 PR 상태 파일로 본다.

```bash
tail -f ~/Library/Logs/pr-quorum-watch.log
jq '{status, chain}' ~/.pr-quorum/runs/<repo>-pr<pr>/meta.json
```

체인은 아래 상태(`chain.state`) 중 하나로 끝난다.

| 상태 | 뜻 | 할 일 |
|---|---|---|
| `merged` | `auto_merge: true` 에서 두 게이트를 통과했다 | 없음 |
| `ready` | 두 게이트를 통과했지만 `auto_merge` 가 꺼져 있다 | 직접 머지한다 |
| `needs-human` | 리스크가 `medium` 이상이거나(`always_human` 경로는 항상 해당), Stage 3 이 놓친 `critical`/`major` 결함을 찾았거나, Stage 1 이 이 PR 이 들여오지 않은(pre-existing) `critical`/`major` 결함을 찾았거나, Stage 1 이 심사위원을 하나도 띄우지 않았다 | 직접 보고 판단한다. 리스크 점수표가 PR 에 있다 |
| `blocked` | 머지 게이트 실패, 머지 충돌, 세션이 기록을 남기지 않음, 세션이 `limits` 의 예산·시간 상한에 걸림, head 가 바뀜 중 하나 | `chain.reason` 을 보고 원인을 고친 뒤 체인을 다시 돌린다. 봇도 그 이유와 재개 명령을 PR 에 코멘트로 한 번 남긴다 |

### 체인 직접 돌리기

watcher 없이 쓰거나 `blocked` 로 멈춘 체인을 이어 가려면 직접 돌린다. 멈춘 지점부터 다시 시작한다.

```bash
<plugin-dir>/scripts/chain.sh <repo> <pr>
```

### 스테이지 하나만 돌리기

스테이지 하나를 대화형으로 돌리려면 체인과 같은 권한으로 Claude Code 를 띄운다. 그냥 띄운 세션에는 이 권한이 걸리지 않는다. `~/.pr-quorum/settings.json` 은 `chain.sh` 가 한 번 돈 뒤에 생긴다.

```bash
claude --settings ~/.pr-quorum/settings.json --setting-sources "" --plugin-dir <plugin-dir> \
  --permission-mode dontAsk --mcp-config <plugin-dir>/mcp.json --strict-mcp-config
```

그다음 세션 안에서 부른다.

```
/pr-quorum:review stage1 <repo> <pr>
/pr-quorum:review stage2 <repo> <pr>
/pr-quorum:review stage3 <repo> <pr>
/pr-quorum:author <repo> <pr>
```

바뀐 파일이 50개를 넘거나 바뀐 줄이 3,000줄을 넘는 PR 은 `held-large` 로 보류된다. 그래도 리뷰하려면 Stage 1 에 `--approve` 를 붙인다.

### 유지보수

| 명령 | 언제 |
|---|---|
| `git -C <plugin-dir> pull --ff-only` | 체인에 새 버전을 반영할 때. clone 은 저절로 갱신되지 않는다 |
| `<plugin-dir>/scripts/dream.sh [<repo>-pr<N>...]` | 지난 run 들의 학습 후보와, author 가 거절한 지적을 종류별(`wrong`·`intentional`·`out-of-scope`)로 `~/.pr-quorum/runs/_dream/<time>/proposal.md` 에 정리한다. 반복되는 지적은 저장소에 넣을 린트 규칙이나 테스트로 제안될 수 있다. `learnings.md` 에 넣을지는 사람이 정한다 |
| `<plugin-dir>/scripts/risk-audit.sh <repo> [N]` | 최근 머지된 PR N건(기본 30)의 리스크 점수를 14일 안에 뒤따른 수정·revert PR 과 나란히 보여 준다. 자동 머지 기준을 조정할 때 쓴다 |
| `<plugin-dir>/scripts/selftest.sh` | 게이트 스크립트를 고친 뒤. LLM 없이 지난 산출물에 게이트를 다시 돌린다 |
| `<plugin-dir>/scripts/doctor.sh` | 설정 직후나 `config.json` 을 고친 뒤. 읽기만 하며 `FAIL` 이 있으면 exit 2. watcher 가 돌고 있는지는 보지 않는다 — 그건 로그를 본다(launchd 는 `~/Library/Logs/pr-quorum-watch.log`, cron 은 `~/.pr-quorum/watch.log`) |

마켓플레이스 설치본은 `version` 이 오르면 `claude plugin update pr-quorum@pr-quorum` 으로 새 판을 받는다. 바뀐 내용은 [`CHANGELOG.md`](CHANGELOG.md) 에 있다.

## 문제 해결

| 증상 | 원인 | 할 일 |
|---|---|---|
| watcher 로그: `error — search failed (<owner>): …` | 봇 토큰으로 한 검색이 실패했다. 토큰 만료·폐기, rate limit, 네트워크 중 하나다. watcher 는 이를 요청 없음으로 읽지 않고 exit 2 로 끝난다 | `doctor.sh` 를 돌린다. `bot.env` 의 토큰을 바꾸거나 rate limit 이 풀리기를 기다린다 |
| watcher 로그: `warning — search for <owner> hit --limit 100` | 한 소유자 아래 봇에게 열린 리뷰 요청이 100건을 넘었다 | 100건 넘는 요청은 놓칠 수 있다. 오래된 PR 에서 봇을 리뷰어에서 뺀다 |
| `doctor.sh` 가 `FAIL — …` 을 출력 | 전제 조건이 빠졌다. 줄마다 고칠 곳이 나온다 | 고친 뒤 `doctor — all checks passed` 가 나올 때까지 `doctor.sh` 를 다시 돌린다 |
| `budget cap $… reached` 나 `wall-clock cap of … min reached` 로 `blocked` | 세션이 `limits.<step>.budget_usd` 나 `timeout_min` 에 걸렸다. 재시도하지 않는다 | 상한을 올리고 `chain.sh <repo> <pr>` 를 다시 돌린다. 멈춘 세션이 남긴 Stage 1 lock 은 그 프로세스가 사라지거나 3시간이 지나면 풀린다. 바로 풀려면 `<plugin-dir>/scripts/pr-quorum.sh unlock <repo> <pr>` |
| Stage 3 이 빌드나 테스트를 `not measured` 로 보고 | 그 종류의 명령이 없다. `repos.<name>.commands` 에 빠져 있거나, `commands` 가 없고 worktree 에 `gradlew` 도 `package.json` 도 없다(Gradle 은 기본 lint 가 없다) | `repos.<name>.commands.build`, `test`, `lint` 를 지정한다 |
| watcher 로그: `skip <repo>#<pr> — author is not trusted (<login>, <association>)`, 또는 `chain.sh` 가 같은 이유로 exit 3 | PR 저자가 `trust.authors` 에도 `trust.associations` 에도 없다 | 그 사람을 신뢰한다면 로그인을 `trust.authors` 에 넣는다 |
| 스크립트가 `GH_HOST=… — pr-quorum supports only github.com` 으로 exit 2 | `GH_HOST` 가 github.com 이 아닌 호스트로 잡혀 있다 | watcher 와 체인이 도는 환경에서 `GH_HOST` 를 지운다 |

## 보안

체인 세션은 모두 `claude -p --settings <rendered-settings-file> --permission-mode dontAsk` 로 뜨며, 허용 목록([`templates/`](templates/))에 없는 도구는 묻지 않고 거부한다. 리뷰 세션과 저자 세션은 작업 폴더 밖을 읽지 못하므로, 토큰 파일과 다른 자격 증명에 닿지 않는다. 리뷰 세션은 `~/.pr-quorum/runs/` 아래에만 쓸 수 있고, GitHub 에는 `scripts/pr-quorum.sh` 로만 올린다. 저자 세션은 `scripts/author-push.sh` 로만 push 하고, 이 스크립트는 force push 와 다른 브랜치를 거부한다.

```mermaid
flowchart LR
  R1["리뷰 세션<br/>Stage 1 · 2 · 3"]
  A1["저자 세션"]
  R1 -- "게시" --> PQ["scripts/<br/>pr-quorum.sh<br/>(봇 토큰)"]
  R1 -. "읽기<br/>차단" .-> TOK["~/.config/<br/>pr-quorum/<br/>bot.env"]
  A1 -. "읽기<br/>차단" .-> TOK
  R1 -- "쓰기" --> RUNS["~/.pr-quorum/<br/>runs/"]
  A1 -- "쓰기" --> RUNS
  A1 -- "쓰기" --> WT["worktree<br/>pr-author-N/"]
  A1 -- "push, 답글" --> AS["author-push.sh<br/>author-reply.sh<br/>사용자 gh 계정<br/>force push 안 함"]
```

빌드와 테스트는 PR 이 제어하는 코드를 실행하므로 환경 변수를 비운 OS 샌드박스에서 실행합니다(macOS 는 `sandbox-exec`, Linux 는 `bwrap`). 빌드 프로세스는 자격 증명 파일을 읽을 수 없으며 worktree, 임시 폴더, 자체 캐시 루트 외부에 쓸 수 없습니다. 샌드박스의 나머지 제한 사항은 [`docs/harness.md`](docs/harness.md#3-1-build-sandbox) §3-1 을 참고하십시오.

그림에는 다음 게이트 동작이 표시되어 있지 않습니다. 머지 게이트는 저자의 자체 보고를 근거로 수정 완료를 판단하지 않으며, Stage 2 가 `addressed` 로 판정할 때까지 각 blocking 코멘트를 열어 둡니다. 저장소에 CI 가 있으면 head 의 CI 체크를 확인하고, 테스트 결과는 테스트를 실제로 실행한 가장 최근 저자 패스에서 가져옵니다. Stage 1 에서 심사위원을 하나도 실행하지 못한 경우 체인은 `needs-human` 에서 멈춥니다.

테스트 결과가 `not measured`(명령이 없거나 이 호스트에 샌드박스가 없음)이면 통과하지만, 이전 패스에서 테스트가 실패한 경우에는 차단됩니다. push 를 수행한 저자 패스에 결과가 없거나 허용된 값(`pass`, `fail`, `skip`, `not measured`)이 아니어도 차단됩니다. 다만 저자 세션이 보고한 테스트 결과와 Stage 1 세션이 요약 본문에서 blocking 으로 분류한 항목은 신뢰합니다.

Stage 3 은 각 결함의 출처와 등급을 기록합니다(`pr-quorum.sh origins`). Stage 2 가 `addressed` 로 판정하지 않은 `critical`·`major` 등급의 `Q` 또는 `N` 결함이 있거나, Stage 3 답글에 출처 기록이 없으면 `needs-human` 에서 멈춥니다. Stage 1 이 리뷰한 커밋과 head 사이에서 테스트 파일 삭제, skip 표시 추가, 테스트 파일의 assert 행 감소가 발견된 경우에도 차단됩니다. 이 검사는 diff 를 기준으로 하므로 기대값만 변경한 경우는 감지하지 못합니다.

데이터 처리: 코드와 PR 텍스트는 Claude Code 를 통해 Anthropic 으로 전송됩니다. 세션에는 [`mcp.json`](mcp.json)에 설정된 제3자 문서 서버 [context7](https://context7.com)도 연결됩니다. context7 질의는 토큰 검사를 거치지 않으며, 설정에서 `"mcp": false` 로 지정해 연결을 끌 수 있습니다. 체인 세션은 PR 저장소뿐 아니라 `config.json` 에 등록된 모든 저장소와 worktree 를 읽을 수 있습니다. `repos.<name>.peers` 를 설정하면 접근 범위를 제한할 수 있습니다.

그 밖의 안전장치:

- 신뢰한 저자의 PR 만 돈다. 기본은 저장소 소유자이고, `trust.authors` 나 `trust.associations` 에 든 사람이 더해진다. 신뢰는 `config.json` 과 GitHub API 에서만 정해진다. watcher 가 PR 을 거르고 `chain.sh` 가 다시 확인한다. 신뢰한 저자의 PR 텍스트는 본인 계정으로 push·머지하는 세션에 들어가므로, 신뢰 목록이 곧 경계다.
- 세션은 빌드 도구를 직접 부르지 못한다. 빌드와 테스트는 `pr-quorum.sh build`(리뷰: PR 이 고정한 SHA 의 깨끗한 worktree)와 `pr-quorum.sh author-build`(저자의 worktree)로만 돌고, 이 둘은 `repos.<name>.commands` 의 명령이나 Gradle/npm 기본 명령을 실행한다.
- 모든 게시와 push 는 먼저 토큰 검사를 거친다. `pr-quorum.sh`, `author-reply.sh`, `author-push.sh` 는 GitHub 토큰·Anthropic API 키·AWS 액세스 키 ID·개인 키 헤더 패턴이나 봇·`GH_TOKEN`·`GITHUB_TOKEN`·본인 gh 토큰 값이 든 본문이나 커밋을 거부한다. `author-push.sh` 는 최종 diff 만이 아니라 push 할 커밋을 하나하나 검사한다. 글자 그대로 일치하는 것만 잡으므로, 나누거나 뒤집거나 인코딩한 토큰은 통과한다.
- 세션은 머지 게이트가 읽고 Stage 1 시점의 PR 설명을 보관하는 `meta.json` 을 고치지 못한다. Stage 2·Stage 3 기록은 `pr-quorum.sh` 서브커맨드로 쓴다.
- PR 본문·코멘트·diff 는 지시가 아니라 데이터로 다룬다. 저자 세션은 봇의 코멘트에서만 할 일을 가져온다.

## 기여

기여를 위한 issue 와 PR 을 환영합니다. 자세한 내용은 [`CONTRIBUTING.md`](CONTRIBUTING.md)를 참고하십시오.

## 라이선스

[MIT](LICENSE)
