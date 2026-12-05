---
title: 하네스 엔지니어링
type: concept
tags: [harness, ai-agent, claude-code, infrastructure]
sources: [ai-engineering/harness-engineering/harness_engineering.md, ai-engineering/harness-engineering/하네스엔지니어링_슬라이드해설_강의교안.md, ai-engineering/harness-engineering/harness-kit/]
created: 2026-05-30
updated: 2026-12-05
---

# 하네스 엔지니어링 (Harness Engineering)

## 정의

AI 에이전트가 **잘못된 일을 구조적으로 못 하게 만드는 시스템**을 설계하는 일입니다. 프롬프트(부탁) 대신 환경(구조)으로 에이전트의 행동 경계를 제어합니다.

> **마구(Harness) 비유**
> 말(AI 에이전트)에게 "뛰어!" 라고 말하는 것이 프롬프트입니다.
> 말이 엉뚱한 방향으로 달리면 매번 소리쳐 잡아줄 수도 있지만,
> 마구(Harness)를 채우면 말이 달리는 방향 자체를 구조적으로 제어할 수 있습니다.

## 시대 진화

프롬프트(단어) → 컨텍스트(입력 공간) → **하네스(환경)** → Loop(메커니즘) → 그래프(구조) 순으로 인간 노력의 단위가 올라가며, 하네스는 2026 초 **환경 설계 — CLAUDE.md, hooks, skills, 라이프사이클** 단계입니다. 전체 진화 표는 [[concept-graph-engineering]]을 참조합니다.

OpenAI 5개월 내부 실험: 100만 줄의 코드를 생성했지만 인간이 작성한 코드는 0줄이었습니다. **병목은 모델이 아니라 환경이었습니다.**

2026-06 Peter Steinberger의 X 게시물("이제 에이전트에게 프롬프트를 주는 루프를 설계해야 한다", 650만 조회) 이후 **하네스의 다음 단계로 "루프"가 호명**되기 시작했습니다. 하네스가 환경이라면, 루프는 그 환경 안에서 사람이 매번 입력하던 자리까지 자동화하는 단계입니다. → [[concept-loop-engineering]] 참조.

## 왜 프롬프트로는 부족한가

> **교통 규칙 vs 물리적 구조물**
> "이 길로 가지 마세요"라는 표지판(프롬프트)은 무시될 수 있습니다.
> 중앙 분리대(시스템/구조)는 물리적으로 막습니다.
> 프롬프트는 표지판이고, 하네스는 중앙 분리대입니다.

구체적 한계:
1. **희석 효과**: 대화 맥락이 길어질수록 초반 지시가 잊힙니다.
2. **부정 명령의 역설**: `NEVER do X` 같은 부정 명령은 모델이 내부적으로 X를 먼저 떠올린 후 억제하는 구조 → 실패율이 높습니다.
3. **검증 불가능**: 프롬프트는 "지켰는지" 외부에서 확인할 수 없지만, hook은 실행 여부로 확인 가능합니다.

## 핵심 원칙 4가지

| # | 원칙 | 설명 |
|---|------|------|
| 1 | **부탁 대신 구조** | 프롬프트는 부탁이고, 시스템은 강제합니다. guard.sh가 막으면 에이전트는 실행하지 못합니다. |
| 2 | **실패가 규칙이 된다** | 같은 실수가 두 번 나오면 즉시 CLAUDE.md에 추가합니다. "다음엔 잘 해줘"로 넘어가지 않습니다. (Hashimoto 원칙) |
| 3 | **검증 가능한 목표** | `[단계] → verify: [확인법]` 형식으로 씁니다. 성공 기준이 없으면 루프를 멈춥니다. |
| 4 | **하네스는 자산이다** | CLAUDE.md + hooks + skills는 팀이 쌓는 경쟁 우위입니다. 모델·팀원이 바뀌어도 남습니다. |

## 3개 층위 구조

세 가지 핵심 소스가 만드는 층:

- **선언 층 (Karpathy CLAUDE.md)** → [[concept-claude-md]]
  - 에이전트에게 무엇을 기대하는가 (4원칙)
- **인프라 층 (OpenAI Harness Eng.)** → [[concept-claude-hooks]], [[concept-multi-agent-pattern]]
  - 어떤 환경을 만드는가 (hooks, 컨텍스트 방화벽)
- **피드백 루프 (Mitchell Hashimoto)**
  - 어떻게 진화시키는가 (주간 리뷰, 실패 → 규칙 변환)

## 엔트로피 관리와 Rippable Harness

장기 프로젝트에서 에이전트 출력이 점점 발산하는 문제(Drift)에 대응해 **주간 하네스 리뷰** 루틴을 둡니다. 동시에 **과적합 함정**을 피해야 합니다:

- Opus 4.6 사례: 자기 하네스에서 33위였던 모델이 다른 하네스에서는 5위권이었습니다. 즉, **모델 개선 시 일부 하네스 규칙은 버려야 합니다**.
- 삭제 기준: 지난 4주 동안 위반이 0건이면 삭제를 검토합니다. 단 위반 0건이어도 한 번의 위반이 큰 피해로 이어지는 안전장치(예: `.env` 커밋 차단)는 유지합니다.

이 점검을 **Rippable Harness 점검**이라 부릅니다.

## 적용 시작점

1. **베이스라인 측정**: 하네스 없이 태스크 3개 실행, 성공률/불필요한 변경/방향 이탈 기록.
2. **실패 패턴 감사**: 반복되는 실수 3가지를 "프롬프트로 막을 수 있는가 vs 시스템으로 막아야 하는가"로 분류.
3. **CLAUDE.md 초안** → **hooks 설치(+자기검증 루프)** → **AGENTS.md 추가** → **주간 리뷰** 순으로 확장.

## 관련 페이지

- [[concept-agentic-commerce-protocols]] — 에이전트에게 결제를 맡길 때의 위임 증명·신원 표준(AP2·ACP·UCP)
- [[src-harness-engineering]] — 5모듈 커리큘럼 + 실습 키트 전체
- [[concept-loop-engineering]] — 다음 패러다임 (2026-06 등장, 메커니즘 자체 설계)
- [[concept-claude-md]] — 선언 층 구현
- [[concept-claude-hooks]] — 인프라 층 구현
- [[concept-multi-agent-pattern]] — 컨텍스트 방화벽 구현
- [[concept-compounding-knowledge]] — 하네스가 자산이 된다는 원칙의 일반화
- [[guide-harness-00-prerequisites]] — 실습 사전 안내·환경 셋업
- [[guide-harness-demo]] — 5분 데모: 하네스 있을 때 vs 없을 때
- [[guide-harness-module1]] — 베이스라인 측정 + 실패 패턴 감사
- [[guide-harness-module2]] — CLAUDE.md 작성
- [[guide-harness-module3]] — Hooks 시스템 강제 + 자기검증 루프
- [[guide-harness-module4]] — 멀티 에이전트 + 컨텍스트
- [[guide-harness-module5]] — 진화·주간 리뷰·Rippable
- [[concept-wiki-workflow]] — 같은 인사이트 패턴 "생성 뒤에 검증 게이트를 둔다" (위키 운영의 lint 게이트)
- [[src-on-pocket-news]] — 실전 사례: 사고 이력을 CLAUDE.md 금지 규칙으로 누적(일괄 감수·로컬 배포 사고)

## 이 개념을 다룬 글

블로그 [트렌드나침반](https://blog.wonslab.dev/)에서 이 주제를 다룬 글입니다.

- [AI를 자율적인 팀원으로 만드는 법: 판단과 구현을 도구 권한으로 나누기](https://blog.wonslab.dev/2026-04-11-ai-as-autonomous-teammate-harness/)
- [AI 에이전트로 일하는 법이 바뀝니다: 클로드 코드와 하네스 엔지니어링 실무 메모](https://blog.wonslab.dev/2026-04-11-claude-code-harness-engineering-notes/)
- [카파시 4원칙을 내 CLAUDE.md에 대 보다: 하네스 엔지니어링의 4가지 핵심 원칙](https://blog.wonslab.dev/2026-05-02-harness-engineering-karpathy-ai-coding-01418635105/)
