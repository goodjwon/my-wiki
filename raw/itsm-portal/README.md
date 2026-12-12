# IT 업무지원 포털 (ITSM, GitLab 연계) — 자료 인덱스

> 원본 위치: 비공개 저장소 `itsm-gitlab`(로컬 `~/IdeaProjects/itsm-gitlab`). 조회 기준일 2026-12-12.
> 읽은 원본: README.md, 설계서 `01_ITSM_GitLab_Design.md`(v0.6), docs/(test-cases·people-flow-test·people-regression-scenarios·TRACEABILITY), e2e/(run.sh·*.mjs), portal-api 일부(RequestPolicy·RequestQueryMapper.xml·RequestWorkService·UserAdminService·DepartmentService), `git log`(커밋 57개, 2026-12-09 ~ 2026-12-12).
> **익명화 원칙(2026-12-12 사용자 결정):** 사내 시스템이라 회사·팀·파트·센터·업무 시스템 이름과 실제 인원 이름은 넣지 않는다. 조직은 "영업1팀·영업2팀·전략2파트·고객센터(협력사)·유지보수(협력사)", 업무 시스템은 "업무시스템A·B", 사람은 역할(요청자·부서장·IT 담당자·현장관리인·유지보수 개발자)로 쓴다.

현업이 IT에 업무를 요청하고 진행을 추적하는 포털. IT는 기존 GitLab에서 일하고, 포털은 GitLab Issue·라벨·Webhook으로 상태를 맞춘다. 폐쇄망 운영이 전제라 npm을 쓸 수 없어 화면은 Thymeleaf + 표준 JS다.

| 파일 | 내용 |
|---|---|
| `TIMELINE.md` | git log 기반 날짜별 사실(설계서 v0.1 → v0.6, 4일) |
| `TECH_NOTES.md` | 구조·조회 범위 규칙·승인선·조직 계층·테스트 체계·발견한 버그의 사실 요약 |

## 상태

- 실제 GitLab 연동은 하지 않았다. GitLab 연계는 전부 Mock GitLab과 시뮬레이션 기준(연계 대상이 정해진 뒤 통합 검증).
- 2026-12-12 기준 자동 테스트(MockMvc + 단위) 121건, 화면 테스트 191건(가상 사용자 4묶음 149 + 실제 조직 인원 2묶음 42) 모두 통과. 묶음별 수는 TECH_NOTES 6절.
