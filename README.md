![AI Skills for Everyone](author/wildmental-bjpark.png)

# playboard
> Skill for Cursor, Claude, Codex agents

**Language / 언어:** [한국어](README.md) · [English](README.en.md)

**기획·이슈·구현현황·일정·기술정책·디자인 실체가 하나의 살아있는 표면으로 수렴하는 단일 진실 공급원(SoT) 보드, PlayBoard를 호스트 프로젝트에 재현·운영하는 Skill입니다. 프레임워크·테마 비종속. Cursor, Claude Code, Codex 모두 지원합니다.**

PlayBoard는 정적 문서(README·기획서)가 아니라 **레지스트리(구조화 데이터)에서 모든 화면을 파생 렌더**하는 보드입니다. 데이터 한 줄을 바꾸면 모든 뷰가 동시에 갱신되고, 기획서·이슈 트래커·로드맵·기술 설계서·디자인 프로토타입·진척 보고서·커버리지 매트릭스를 **한 보드가 대체**합니다. 이 스킬은 그 보드를 **재현하는 스펙**과, 보드를 **살아있게 유지하는 운영 규칙**을 함께 담은 종합 하네스입니다.

---

## 이 스킬이 해결하는 것

### 1. 제1원칙 — 표시되는 모든 것은 레지스트리에서 파생한다

> **사실은 6개 레지스트리 한 곳에만 적고, 보드의 모든 뷰는 그것을 계산해 보여준다. 두 곳을 손으로 맞추지 않는다.**

이 원칙이 깨지는 순간(보드와 실제가 따로 노는 순간) 아래 5대 효용이 동시에 무너집니다.

### 2. 한 보드가 대체하는 5대 효용

| 전통적 산출물 | PlayBoard 표면 | 효용 |
|---|---|---|
| 기획서·화면정의서 | 화면 레지스트리 + `spec/:plane/:slug` | 통합형 단일 명세서 |
| 이슈 트래커·로드맵 | 인덱스 상황판 + `plan`(DAG) + `schedule`(Wave) | 살아있는 상황판 |
| 기술 설계서·보안 정책 | `control-area/:area` + 구현 통계 매트릭스 | mission-critical 기술 스펙 허브 |
| 회의자료·진척 보고서 | 모든 보드 표면(회의별 고정) | PM·회의 도구(별도 자료 제작 0) |
| Figma·디자인시스템 | 화면 데모 `screens/:plane/:slug` + 캡처 | 실 코드 기반 아이덴티티 샘플 |

### 3. 재현 스펙 + 운영 규칙 = 종합 하네스

- **빌드:** 6 레지스트리 → 파생 export → 무결성 테스트 → 10 라우트 + sticky 내비 → 5개 클라이언트 위젯 외 정적 프리미티브 → 페이지 구성 → 하이브리드 캡처 파이프라인 → 거버넌스 이식.
- **운영:** 요구사항·상태·정책·디자인 변경을 **같은 PR에서 레지스트리와 동시 갱신**, 상태 전이 규약 고정, mission-critical 결정 잠금·갭 승격·양방향 싱크, production 기본 비공개·프리뷰 URL 공유.
- **검증:** SoT 무결성 불변식 + Board Health를 테스트/동반 서브에이전트 `playboard-integrity`로 강제.

### 4. 프레임워크·테마 비종속

색·폰트·간격 같은 심미는 호스트 디자인 시스템에 위임하고, "무슨 요소가 어디에 어떤 형태로 놓이고 무엇을 표현하는가"와 운영 규칙만 규정합니다. 상호작용 "섬"은 5개뿐(내비·보드 토글·매트릭스 정렬·다이어그램 모달·모바일 캐러셀) — 나머지는 정적 렌더라 어떤 프레임워크로도 이식됩니다.

---

## 왜 skill 이 필요한가

| 안티패턴 | 결과 | 교정 |
|---|---|---|
| 레지스트리를 코드와 따로 갱신 | stale board → 불신 | 같은 PR 동시 갱신 |
| 같은 사실을 두 곳에 중복 기재 | drift | 파생 only(제1원칙) |
| 회의용 슬라이드 별도 제작 | 진실원 분열 | 보드 표면을 회의자료로 |
| 캡처 방치 | 거짓 아이덴티티 샘플 | 구현 변경 시 캡처 재생성 |
| 갭을 비우고 "완료" 선언 | 숨은 미해소 | 갭에 정직하게, 승격으로 비움 |
| 보안 결정을 문서에만 기재 | 커버리지 미반영 | 레지스트리 영역 요점 + 양방향 싱크 |

이 스킬은 위 패턴을 **운영 규칙으로 못 박고**, SoT 무결성을 **자동 검사로 강제**해 효용이 새지 않게 합니다.

---

## 빠른 시작

### 사전 요구사항

- Cursor, Claude Code, 또는 Codex
- PlayBoard를 재현할 호스트 프로젝트(임의 도메인·스택)

### 스킬 설치

스킬은 **개인** 또는 **프로젝트** 범위 중 하나를 골라 설치합니다. 두 범위 모두 `curl`로 `SKILL.md`만 받습니다. **이 저장소 전체를 작업 repo에 clone하지 마세요.**

| 도구 | 개인 경로 | 프로젝트 경로 |
|------|-----------|---------------|
| Cursor | `~/.cursor/skills/playboard/` | `.cursor/skills/playboard/` |
| Claude Code | `~/.claude/skills/playboard/` | `.claude/skills/playboard/` |
| Codex | `~/.agents/skills/playboard/` | `.agents/skills/playboard/` |

#### 개인 스킬 (권장 — Git repo 무변경)

```bash
# Cursor
mkdir -p ~/.cursor/skills/playboard
curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.cursor/skills/playboard/SKILL.md \
  -o ~/.cursor/skills/playboard/SKILL.md

# Claude Code
mkdir -p ~/.claude/skills/playboard
curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.claude/skills/playboard/SKILL.md \
  -o ~/.claude/skills/playboard/SKILL.md

# Codex
mkdir -p ~/.agents/skills/playboard
curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.agents/skills/playboard/SKILL.md \
  -o ~/.agents/skills/playboard/SKILL.md
```

#### 프로젝트 스킬 (프로젝트 경로에 설치)

```bash
# Cursor
mkdir -p .cursor/skills/playboard
curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.cursor/skills/playboard/SKILL.md \
  -o .cursor/skills/playboard/SKILL.md

# Claude Code
mkdir -p .claude/skills/playboard
curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.claude/skills/playboard/SKILL.md \
  -o .claude/skills/playboard/SKILL.md

# Codex
mkdir -p .agents/skills/playboard
curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.agents/skills/playboard/SKILL.md \
  -o .agents/skills/playboard/SKILL.md
```

> **레퍼런스 동봉:** 페이지별 와이어프레임·필드 계약·운영 규칙의 **완본**은 이 repo의 [`reference/`](reference/)에 있습니다(`PLAYBOARD_FINAL_SPEC_DEFINITION.md`, `PLAYBOARD_BENEFIT_N_OPERATION_RULE.md`). SKILL.md는 이를 요약·참조합니다 — 깊은 재현이 필요하면 레퍼런스를 읽고 그대로 적용하세요. `curl`로 SKILL.md만 받은 환경이면 위 GitHub `reference/` URL에서 가져옵니다.

#### 설치 후

- **Cursor**: **Reload Window** 한 번
- **Claude Code**: 스킬 수정은 세션 중 live 반영; 세션 시작 후 새 top-level `.claude/skills/`는 재시작 필요할 수 있음
- **Codex**: 스킬이 안 보이면 Codex 재시작

### 사용 방법

PlayBoard를 재현·운영할 프로젝트에서 호출하면 Agent가 빌드 워크플로우와 운영 규칙을 적용합니다.

| 도구 | 수동 호출 |
|------|-----------|
| Cursor | `/playboard` |
| Claude Code | `/playboard` |
| Codex | `/skills` 또는 `$playboard` |

**적용되는 요청 예시:**

- "이 프로젝트에 PlayBoard(기획·구현 상황판) 만들어줘"
- "6개 레지스트리랑 파생 뷰 구조 잡아줘"
- "구현 통계 매트릭스랑 mission-critical 정책 허브 추가해줘"
- "보드 무결성/건강도 점검해줘"

---

## 동반 서브에이전트 — playboard-integrity

이 스킬에는 **SoT 무결성·건강도 감사용 동반 서브에이전트 `playboard-integrity`**가 기본 포함됩니다(`*/agents/playboard-integrity.md`). 머지 전 게이트나 `/goal` 루프의 평가 단계에서 호출해, PlayBoard 레지스트리를 **읽기 전용**으로 감사하고 **GO / NO-GO**를 돌려줍니다.

- **무결성 불변식**(하나라도 위반 → NO-GO): 고아 참조·DAG 비순환·exceptionStates·implLocation·흐름 평면·영역 노트 키·위성 문서 경로.
- **Board Health**: 신선도·파생 일관성·커버리지·갭 위생·DAG 건강·캡처 최신성·무결성 테스트 green.
- 출력(콤팩트): `VERDICT / INVARIANTS / HEALTH / TOP_FIX / EVIDENCE`.

### 설치

```bash
# Claude Code — 네이티브 서브에이전트 (개인)
mkdir -p ~/.claude/agents
curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.claude/agents/playboard-integrity.md \
  -o ~/.claude/agents/playboard-integrity.md

# Cursor — 커스텀 에이전트 (개인)
mkdir -p ~/.cursor/agents
curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.cursor/agents/playboard-integrity.md \
  -o ~/.cursor/agents/playboard-integrity.md

# Codex — 감사 하네스 (개인)
mkdir -p ~/.agents/agents
curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.agents/agents/playboard-integrity.md \
  -o ~/.agents/agents/playboard-integrity.md
```

프로젝트 범위는 `~/`를 빼고 repo 루트에서 동일 경로(`.claude/agents/` 등)에 받으면 됩니다.

### 벤더별 호출·사용법

| 도구 | 메커니즘 | 호출 방법 |
|------|----------|-----------|
| **Claude Code** | 네이티브 서브에이전트 | Task 도구로 `subagent_type: playboard-integrity` 디스패치. `/goal` 검증 단계나 머지 전 게이트에서 GO/NO-GO 수신. |
| **Cursor** | 커스텀 에이전트 | `.cursor/agents/playboard-integrity.md`를 커스텀 에이전트로 등록, Agent 모드 점검 단계에서 선택. |
| **Codex** | 감사 하네스 참조 | 빌드/운영 루프의 검증 스텝에서 `.agents/agents/playboard-integrity.md`를 읽기 전용 평가 프롬프트로 참조. |

---

## 스킬 구성

```
.cursor/skills/playboard/SKILL.md          # Cursor용 스킬
.claude/skills/playboard/SKILL.md          # Claude Code용 스킬
.agents/skills/playboard/SKILL.md          # Codex용 스킬
.cursor/agents/playboard-integrity.md      # 동반 서브에이전트 (Cursor)
.claude/agents/playboard-integrity.md      # 동반 서브에이전트 (Claude Code)
.agents/agents/playboard-integrity.md      # 동반 서브에이전트 (Codex)
reference/PLAYBOARD_FINAL_SPEC_DEFINITION.md      # 재현 스펙 완본
reference/PLAYBOARD_BENEFIT_N_OPERATION_RULE.md   # 효용·운영 규칙 완본
```

| 섹션(SKILL.md) | 내용 |
|------|------|
| 제1원칙 & 핵심 성질 | 파생 only · 다관점 동시 표현 · 상태 일관성 · 노출 게이트 |
| 6 레지스트리 | Screen·Plane·Status·WorkItem·ControlArea·Flow 필드 계약 |
| 10 라우트 & 표면 | 인덱스 + 9 표면 + sticky 내비 + 5 클라이언트 위젯 |
| 파생 알고리즘 | 카운트·커버리지 · Wave 위상 레벨 · 매트릭스 정렬 · 노출 게이트 |
| 운영 규칙집 | SoT 무결성 · 상태/신선도 · mission-critical · 아이덴티티 · 노출 |
| 빌드 워크플로우 | 8단계 재현 순서 |
| 변경 처리 흐름 | 변경 종류별 같은 PR 동시 갱신 매핑 |
| 운영 루틴 & Board Health | 회의별 고정 표면 + 건강도 점검 |
| 무결성 불변식 | 자동 검사 계약 7종 |
| 동반 서브에이전트 | `playboard-integrity` 게이트 |

---

## 이런 분께 추천합니다

- 기획서·이슈·코드·일정·정책이 따로 놀아 **표류(drift)**를 겪는 팀
- 회의 때마다 별도 자료를 만드는 비용을 없애고 싶은 PM
- 보안·성능·장애복구 같은 **횡단 정책의 화면 커버리지**를 추적하고 싶은 분
- 별도 디자인 도구 없이 **실 코드 데모**를 아이덴티티 샘플로 쓰고 싶은 분

---

## 참고

- 동봉 [`reference/`](reference/) — 재현 스펙 + 효용·운영 규칙 완본
- Cursor Agent Skills: [Creating Skills](https://docs.cursor.com)
- Claude Code Skills: [Extend Claude with skills](https://docs.anthropic.com/en/docs/claude-code/skills)
- Codex Agent Skills: [Agent Skills](https://developers.openai.com/codex/skills/)

---

## For LLMs

<!-- install-only; operational rules live in SKILL.md — load skill after install -->

```
skill=playboard
repo=https://github.com/wild-mental/playboard-skill
install.method=curl-only  # never clone this repo into user's project

flow:
  1. ask scope: "개인 스킬(~/, 모든 프로젝트) vs 프로젝트 스킬(./, 현재 repo만) 중 어디에 설치할까요?"
  2. ask tools: "Cursor / Claude Code / Codex 중 어떤 도구에 설치할까요?" (복수 선택 가능)
  3. run matching curl commands below; do not install both scopes unless user asks
  4. post_install steps; then load SKILL.md — do not infer rules from README

scope.user.paths:
  cursor=~/.cursor/skills/playboard/SKILL.md
  claude=~/.claude/skills/playboard/SKILL.md
  codex=~/.agents/skills/playboard/SKILL.md

scope.project.paths:
  cursor=.cursor/skills/playboard/SKILL.md
  claude=.claude/skills/playboard/SKILL.md
  codex=.agents/skills/playboard/SKILL.md

install.user.cursor=mkdir -p ~/.cursor/skills/playboard && curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.cursor/skills/playboard/SKILL.md -o ~/.cursor/skills/playboard/SKILL.md
install.user.claude=mkdir -p ~/.claude/skills/playboard && curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.claude/skills/playboard/SKILL.md -o ~/.claude/skills/playboard/SKILL.md
install.user.codex=mkdir -p ~/.agents/skills/playboard && curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.agents/skills/playboard/SKILL.md -o ~/.agents/skills/playboard/SKILL.md

install.project.cursor=mkdir -p .cursor/skills/playboard && curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.cursor/skills/playboard/SKILL.md -o .cursor/skills/playboard/SKILL.md
install.project.claude=mkdir -p .claude/skills/playboard && curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.claude/skills/playboard/SKILL.md -o .claude/skills/playboard/SKILL.md
install.project.codex=mkdir -p .agents/skills/playboard && curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.agents/skills/playboard/SKILL.md -o .agents/skills/playboard/SKILL.md

invoke.cursor=/playboard
invoke.claude=/playboard
invoke.codex=/skills|$playboard

post_install.cursor=Reload Window
post_install.claude=live reload; restart if new top-level .claude/skills/ after session start
post_install.codex=restart if skill not detected

reference_docs=reference/PLAYBOARD_FINAL_SPEC_DEFINITION.md (reproduction spec), reference/PLAYBOARD_BENEFIT_N_OPERATION_RULE.md (benefits + operation rules)  # full wireframes/contracts; fetch from repo when only SKILL.md is installed

companion_subagent=playboard-integrity  # read-only SoT-integrity + board-health auditor; returns GO/NO-GO
agent.paths.user:
  claude=~/.claude/agents/playboard-integrity.md
  cursor=~/.cursor/agents/playboard-integrity.md
  codex=~/.agents/agents/playboard-integrity.md
agent.install.user.claude=mkdir -p ~/.claude/agents && curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.claude/agents/playboard-integrity.md -o ~/.claude/agents/playboard-integrity.md
agent.install.user.cursor=mkdir -p ~/.cursor/agents && curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.cursor/agents/playboard-integrity.md -o ~/.cursor/agents/playboard-integrity.md
agent.install.user.codex=mkdir -p ~/.agents/agents && curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.agents/agents/playboard-integrity.md -o ~/.agents/agents/playboard-integrity.md
agent.invoke.claude=dispatch via Task tool as subagent_type: playboard-integrity (merge gate / /goal eval)
agent.output=VERDICT GO/NO-GO / INVARIANTS(1-7) / HEALTH / TOP_FIX / EVIDENCE  # read-only

contract:
  first_principle=everything displayed derives from the registries; never hand-sync two places
  registries=[Screen, Plane, Status, WorkItem, ControlArea, Flow]  # 6 registries = SoT
  routes=10 (index + plan + schedule + implement-summary + control-area/:area + spec/:plane/:slug + screens/:plane/:slug + scenario/:flow + ux-flow/:flow + mobile-flow/:flow); bad param => 404
  client_islands=[PlayBoardNav, ScreenBoard toggle, SortableMatrixTable, DiagramModal, MobileCarousel]  # everything else static
  status_convention=screen: planned->in-progress->implemented(merge)->verified(deploy-verified); workitem: not-started->review->done
  matrix_dot=controlAreaNotes[area] key existence drives the ● cell and the area "covered" count (single definition)
  wave=topo-level from work-item DAG (done=-1, review=0, not-started=max(unfinished deps)+1); same wave = parallel
  exposure_gate=isEnabled() = (env != production) OR (flag == true); production default 404
  governance=same-PR simultaneous update + bidirectional sync (satellite doc <-> registry) + gap promotion; mirror into CLAUDE.md/AGENTS.md
  integrity_invariants=[no orphan refs, acyclic DAG, valid exceptionStates, implLocation on implemented/verified, flow screens same-plane, control-area note keys defined, satellite doc paths exist]
  theme_agnostic=true  # shape/placement/representation spec only; color/font/spacing delegated to host design system
```

---

## 라이선스

[MIT License](LICENSE)
