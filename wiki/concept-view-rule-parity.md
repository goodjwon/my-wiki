---
title: 상세 권한과 목록 쿼리를 같은 규칙으로 — 조회 범위 이중 구현의 함정
type: concept
tags: [authorization, row-level-security, mybatis, spring, regression-test, e2e-test]
sources:
  - itsm-portal/TECH_NOTES.md
created: 2026-12-12
updated: 2026-12-12
---

# 상세 권한과 목록 쿼리를 같은 규칙으로 — 조회 범위 이중 구현의 함정

## 문제

"이 사용자가 이 건을 볼 수 있나"는 보통 두 곳에서 판정합니다.

| 위치 | 형태 | 예 |
|------|------|----|
| 상세 조회 | 애플리케이션 코드의 함수 | `RequestPolicy.canView(user, request)` |
| 목록·검색 | DB 쿼리의 WHERE 조건 | MyBatis `visible` SQL 조각 |

목록을 코드로 거르면 페이징·건수가 깨지고 느려서, 목록 쪽은 SQL로 다시 쓰게 됩니다. 그러면 **같은 규칙이 두 언어로 두 번 존재**합니다. 한쪽만 고치면 두 가지 버그가 생깁니다.

- 목록에는 없는데 주소(ID)로 열면 보인다 → 정보 노출
- 목록에는 있는데 열면 "찾을 수 없습니다" → 사용자 혼란

## 실제 사례 (IT 업무지원 포털, 2026-12-12)

유지보수 개발자의 조회 범위를 "같은 조직" 기준에서 "담당 시스템이 지정돼 있으면 그 시스템만"으로 좁힐 때, 두 곳을 같이 고쳤습니다.

```java
// 상세: RequestPolicy.canView
return u.has(VENDOR_DEV) && itStage
    && (u.systems().isEmpty() || mySystem)
    && (mine || (!sensitive && assigneeInMyOrg));
```

```xml
<!-- 목록: RequestQueryMapper.xml visible -->
<if test="!systems.isEmpty()">and r.system_id in (...)</if>
```

## 지키는 방법

1. **두 구현을 한 이름으로 묶어 둡니다.** 코드 주석과 설계서에 "canView와 visible은 함께 고친다"를 적고, 회귀 문서의 트리거 표 첫 줄에 둡니다.
2. **테스트는 한 사람·한 건에 대해 두 질문을 같이 합니다.** 상세가 열리는지(200/404)와 목록에 그 건이 있는지. 한쪽만 보는 테스트는 어긋남을 못 잡습니다.
3. **테스트 데이터에 교차점을 만듭니다.** 같은 조직에 다른 시스템 담당, 민감 유형, 상위·하위 조직 같은 조합이 있어야 규칙의 가지가 실행됩니다. 깔끔한 fixture는 이 조합을 피해 가서 버그를 숨겼습니다.
4. 가능하면 한 곳으로 줄입니다. DB 행 수준 보안(PostgreSQL RLS)이나 조회 조건을 한 번만 정의해 상세도 목록 쿼리로 조회하게(`select … where id = ? and <visible>`) 하면 이중 구현이 사라집니다. 대신 DB에 규칙이 묶이고 단위 테스트가 어려워지는 비용이 있습니다.

## 관련 페이지

- [[src-itsm-portal]] — 이 함정을 만난 시스템

## 이 개념을 다룬 글

- ["그 요청 어디까지 됐어요?"를 없애는 사내 ITSM — 요청 한 장으로 완료까지](https://blog.wonslab.dev/2026-12-12-itsm-portal-role-testing/)
