---
title: 멀티 에이전트 — Planner / Coder / Critic
type: concept
tags: [claude-code, harness, multi-agent, agents-md, context-engineering]
sources: [ai-engineering/harness-engineering/harness-kit/module4/, ai-engineering/harness-engineering/하네스엔지니어링_슬라이드해설_강의교안.md]
created: 2026-05-30
updated: 2026-12-05
---

# 멀티 에이전트 — Planner / Coder / Critic

## 정의

하나의 거대한 에이전트 대신 **역할이 분리된 여러 에이전트가 협업**하는 패턴입니다. 단순한 프론트/백 분리가 아니라 **컨텍스트 윈도우 오염 방지**가 목적입니다.

> 컨텍스트 방화벽으로서의 서브에이전트
> 메인 태스크와 무관한 세부 구현은 서브에이전트에 위임,
> 서브에이전트는 결과만 메인으로 반환 (중간 과정 노이즈 차단).

구현은 ① 역할별 새 세션(또는 `/clear`) 수동 전환 ② `.claude/agents/`의 네이티브 서브에이전트 두 방식이 있습니다(실습은 ①, ②는 [[guide-harness-module4]] FAQ).

## 3-tier 컨텍스트 인프라

| 층위 | 파일 | 역할 |
|------|------|------|
| **전역** | `CLAUDE.md` / `AGENTS.md` | 모든 세션이 읽는 헌법 — CLAUDE.md가 있으면 Claude Code는 `AGENTS.md`를 자동 로드하지 않으므로 CLAUDE.md에 `@AGENTS.md` import를 두거나 심링크로 연결함 (2.1.283 실측) |
| **태스크** | 스킬 파일 (`.claude/skills/<이름>/SKILL.md`) | 특정 태스크 유형에만 로드되는 가이드 |
| **세션** | `claude-progress.txt` | 세션 간 인계 메모 |

## 세 역할

### Planner Agent

**역할**: 태스크 분해 및 실행 계획 수립.

책임:
- 사용자 요구사항을 `task-list.md`의 원자 단위 태스크로 분해
- 각 태스크에 복잡도와 verify 기준 명시
- 의존관계 파악 및 순서 결정

출력 형식:
```markdown
## Task: [태스크명]
- ID: TASK-{번호}
- 복잡도: LOW / MEDIUM / HIGH
- 의존: [선행 태스크 ID 또는 없음]
- verify: [검증 방법]
- 구현 범위: [변경될 파일/클래스]
```

**금지**: 직접 코드 작성 금지, 구현 세부사항 가정 금지.

### Coder Agent

**역할**: 단일 태스크 단위 구현.

책임:
- Planner가 분해한 태스크를 하나씩 구현
- 구현 전 CLAUDE.md 체크리스트 확인
- 자기검증 루프 실행 (컴파일 → 테스트 → 보고)
- 완료 후 task-list.md 상태 업데이트

**작업 단위 원칙**:
- 한 번에 하나의 태스크만 처리
- verify 기준 충족 후에만 다음으로 이동
- 컨텍스트 윈도우 80% 이상 사용 시 → Planner 보고 후 세션 인계

**금지**: 태스크 범위를 벗어난 "개선", verify 없는 "완료" 선언.

### Critic Agent

**역할**: 구현 결과 독립적 검증 및 구조적 리뷰.

책임:
- DDD 원칙 관점에서 검토
- 아키텍처 위반 시 CONDITIONAL REJECT
- 보안/성능 이슈 지적

검토 체크리스트:
```
[ ] 레이어 의존 방향 올바른가?
[ ] Entity가 Controller에 노출되지 않았는가?
[ ] Aggregate 경계가 지켜졌는가?
[ ] 테스트가 의미 있는 케이스를 커버하는가?
[ ] N+1 문제가 없는가?
[ ] 트랜잭션 경계가 적절한가?
[ ] 불필요한 코드가 추가되지 않았는가?
```

실습(Node) 변형 체크리스트·verify(`npm test`)는 [[guide-harness-module4]] Step 1을 참조합니다.

판정 형식:
```
APPROVE: 구현이 DDD 원칙과 요구사항을 모두 만족함

CONDITIONAL REJECT: 조건부 거절
  - 문제: [구체적 위반 사항]
  - 수정 요청: [구체적 수정 방법]
  - 재검토 후 APPROVE 가능

REJECT: 근본적 재설계 필요
  - 이유: ...
  - 권장 접근 방법: ...
```

### 2-역할 변형: Advisor–Worker

역할을 판단/실행 둘로만 나눈 변형이 [[concept-advisor-worker]]입니다 (원본 스크립트: [[src-ai-advisor-worker]]). Planner와 Critic을 Advisor 하나로 합치고(작업 분해 + 6항목 브리프 작성 + diff·테스트 직접 재검증), Coder에 해당하는 Worker는 `.claude/agents/*.md` frontmatter의 `tools` 제한으로 재위임을 구조적으로 차단합니다. 역할별로 이종 모델(판단 Fable 5, 구현 Opus 4.8)을 고정하는 점도 특징입니다. 상세 비교표는 해당 페이지 참조.

### Critic 패턴 변형: 모델 교차 검증

OpenAI 사례에서는 **Claude + Codex가 3라운드 토론** 후 CONDITIONAL REJECT 권한을 부여하는 패턴이 등장합니다. 단일 모델의 자기검증보다 모델 간 교차 검증이 더 강력합니다.

> **Loop 엔지니어링 관점**: Critic의 `CONDITIONAL REJECT` / `REJECT`가 [[concept-loop-engineering]]에서 말하는 **"루프 안의 거부 신호"** 의 또 다른 구현입니다. Hooks(back-pressure)가 코드·테스트 수준의 거부라면, Critic은 구조·설계 수준의 거부입니다. 두 신호가 모두 있어야 루프가 메아리방이 되지 않습니다.

## AGENTS.md — 모델 불가지론적 표준

`CLAUDE.md`는 Claude Code 전용이지만 `AGENTS.md`는 Claude/Codex/Gemini 등 어떤 모델이든 읽을 수 있는 공용 표준. 멀티 모델 환경(예: Coder는 Claude, Critic은 Codex)에서 필수. 단 Claude Code는 `CLAUDE.md`가 있는 디렉터리에서 `AGENTS.md`를 자동 로드하지 않으므로(없을 때만 대신 읽음 — 2.1.283 실측), 함께 쓰려면 CLAUDE.md에 `@AGENTS.md` import를 두거나 심링크로 연결해야 합니다.

→ 한 프로젝트만 쓴다면 `CLAUDE.md` 우선. 멀티 모델이면 `AGENTS.md` 병용 ([[concept-claude-md]] 참조).

## 세션 인계 프로토콜

### 새 세션 시작 시
```bash
1. cat AGENTS.md            # 역할 재확인
2. cat claude-progress.txt  # 현재 상태 파악
3. git log --oneline -5     # 최근 커밋 확인
4. cat task-list.md         # 남은 태스크 확인
5. ./gradlew test -q        # 현재 테스트 상태 확인
```

### 세션 종료 시
```bash
1. claude-progress.txt 업데이트
2. task-list.md 현재 태스크 상태 업데이트
3. 미완료 태스크가 있으면 "중단 지점" 명시
4. 다음 세션을 위한 컨텍스트 메모 작성
```

이 종료 절차는 [[concept-claude-hooks]]의 hook으로 자동화 가능. 단 Stop hook은 세션 종료가 아니라 Claude가 응답을 마칠 때마다 실행되며, 세션 종료 시점에 한 번만 돌리려면 SessionEnd hook을 씁니다.

목표: 새 컨텍스트 윈도우에서 **5초 안에 현재 상태 파악**.

## 컨텍스트 소진 기준

- 컨텍스트 80% 이상 사용 → 현재 태스크 완료 후 새 세션
- 컨텍스트 90% 이상 사용 → 즉시 progress 저장 후 세션 종료

## 관련 페이지

- [[concept-agentic-commerce-protocols]] — 에이전트에게 결제를 맡길 때의 위임 증명·신원 표준(AP2·ACP·UCP)
- [[concept-harness-engineering]] — 상위 개념
- [[concept-loop-engineering]] — Critic의 REJECT가 "루프 안의 거부 신호" 구현임을 다룸
- [[concept-claude-md]] — AGENTS.md / CLAUDE.md 비교
- [[concept-claude-hooks]] — 세션 인계 자동화 (Stop hook)
- [[src-harness-engineering]] — Module 04 전체 자료
- [[concept-advisor-worker]] — 2-역할(Advisor–Worker) 변형 패턴, 역할별 이종 모델 배치
- [[src-ai-advisor-worker]] — Advisor–Worker 원본 스크립트
- [[concept-graph-engineering]] — 역할 분할(Planner/Coder/Critic)을 노드·엣지 형식으로 명시하는 다음 단계
- [[guide-harness-module4]] — Planner/Coder/Critic 실습(Node)
- [[guide-harness-module5]] — 주간 리뷰·Rippable 실습
- [[src-workout-history-launch]] — 실전 적용: 병렬 세션 재구현 충돌을 diff로 이식한 6역할 운용 사례

## 이 개념을 다룬 글

블로그 [트렌드나침반](https://blog.wonslab.dev/)에서 이 주제를 다룬 글입니다.

- [커서(Cursor) 대신 클로드 코드를 쓰는 이유: 여섯 저장소의 설정 파일과 커밋 기록으로 본 선택](https://blog.wonslab.dev/2025-12-23-cursor-1-ai/)
- [안드레이 카파시 + 하네스 멀티 에이전트 = 이제 무적입니다 (v2.1)](https://blog.wonslab.dev/2026-07-05-karpathy-harness-multi-agent/)
