---
title: "부록 B. JPA 문제 모음과 해결"
type: synthesis
tags: [java, spring, jpa, hibernate, transaction, troubleshooting, appendix]
sources: [java-study-ch07, java-study-ch04, guide-java-practice-spring-library, guide-java-practice-library-merge, guide-java-practice-library-book-search, guide-java-practice-layered-quotation, concept-transactional-rollback-policy, concept-jpa-enum-mapping, concept-spring-core]
external:
  - https://docs.hibernate.org/orm/7.4/introduction/html_single/Hibernate_Introduction.html
  - https://docs.hibernate.org/orm/7.4/userguide/html_single/Hibernate_User_Guide.html
  - https://docs.hibernate.org/orm/7.4/whats-new/whats-new.html
  - https://docs.spring.io/spring-boot/reference/data/sql.html
  - https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html
  - https://docs.spring.io/spring-framework/reference/core/aop/proxying.html
  - https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html
  - https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html
  - https://github.com/jakartaee/persistence
created: 2026-12-04
updated: 2026-12-04
description: JPA·Hibernate·Spring 트랜잭션에서 자주 만나는 문제 16가지를 증상(로그 원문)→원인→해결→확인 방법 순서로 정리한 빠른 참조 부록입니다.
---

# 부록 B. JPA 문제 모음과 해결

**이 부록을 쓰는 법** — 로그에 낯선 경고·예외가 찍히거나, 쿼리 수·결과가 예상과 다를 때 펼쳐 봅니다. 먼저 아래 "증상으로 찾기" 표에서 로그 문구나 현상으로 항목을 찾고, 항목 안의 "확인 방법"으로 원인을 확정한 뒤 해결을 고릅니다. 개념을 처음부터 배우는 곳은 교재 본문([[java-study-ch07]])이고, 이 부록은 문제가 난 뒤에 찾는 곳입니다.

**기준 버전** — Spring Boot 4.1(Spring Framework 7, Spring Data JPA 4.x, Hibernate 7.4, Jakarta Persistence 3.2, `jakarta.*` 패키지)입니다. Spring Boot 4.0은 Hibernate 7.2를 씁니다. 두 버전에서 동작이 다른 항목(B-2)은 본문에 따로 표시했습니다. 로그 메시지 원문은 Hibernate 7.4 소스에서 확인한 문구이며, 버전마다 조금씩 다를 수 있습니다.

## 증상으로 찾기

| 증상 (로그·예외·현상) | 항목 |
|----------------------|------|
| 목록 1번 조회했는데 `select`가 행 수만큼 더 나감 | [B-1. N+1 쿼리](#b1) |
| `HHH90003004: firstResult/maxResults specified with collection fetch; applying in memory` | [B-2. fetch join + 페이징](#b2) |
| `MultipleBagFetchException: cannot simultaneously fetch multiple bags` | [B-3. MultipleBagFetchException](#b3) |
| `LazyInitializationException: Could not initialize proxy [...] - no session` / `Cannot lazily initialize collection of role ...` | [B-4. LazyInitializationException](#b4) |
| 기동 로그에 `spring.jpa.open-in-view is enabled by default` 경고 | [B-5. OSIV](#b5) |
| `save()`를 안 불렀는데 UPDATE가 나감 / 같은 ID 조회가 두 번째부터 쿼리 없음 | [B-6. 영속성 컨텍스트·변경 감지](#b6) |
| 양방향 연관에서 컬렉션에 add 했는데 FK가 저장 안 됨 | [B-7. 연관관계 주인과 mappedBy](#b7) |
| 자식 하나 지웠는데 부모·형제까지 삭제됨 / 컬렉션에서 뺐는데 행이 남음 | [B-8. cascade·orphanRemoval 오용](#b8) |
| `@Transactional`을 붙였는데 롤백·새 트랜잭션이 안 먹음 (같은 클래스 안에서 호출) | [B-9. @Transactional 자기 호출](#b9) |
| 예외가 났는데 DB에 데이터가 커밋됨 (체크 예외) | [B-10. 롤백 정책](#b10) |
| `readOnly = true` 메서드에서 엔티티를 바꿨는데 반영 안 됨 | [B-11. readOnly 트랜잭션](#b11) |
| DB의 상태 컬럼이 `0`, `1` 숫자 / enum 순서를 바꾼 뒤 데이터 의미가 뒤바뀜 | [B-12. Enum ordinal 저장](#b12) |
| `Set`에 넣은 엔티티를 못 찾음 / 프록시와 원본이 `equals`에서 false | [B-13. equals·hashCode와 프록시](#b13) |
| N+1을 일일이 fetch join으로 막기 어렵다 (컬렉션 여러 개·깊은 그래프) | [B-14. default_batch_fetch_size·@BatchSize](#b14) |
| 벌크 UPDATE 뒤 같은 트랜잭션에서 조회한 엔티티 값이 옛날 값 | [B-15. 벌크 연산 후 불일치](#b15) |
| `ObjectOptimisticLockingFailureException` / `Row was already updated or deleted by another transaction` | [B-16. 낙관적 락 충돌](#b16) |

## 공통 확인 도구

여러 항목에서 "확인 방법"으로 같은 도구를 씁니다. 먼저 한 번 소개합니다.

**SQL 로그** — `spring.jpa.show-sql: true`는 SQL을 표준 출력으로 바로 찍습니다. 로그 레벨·파일 출력을 다루려면 Hibernate 공식 문서가 안내하는 로그 카테고리를 쓰는 편이 낫습니다. 아래 설정은 실행 SQL과 바인딩 값을 함께 보여 줍니다:

```yaml
logging:
  level:
    org.hibernate.SQL: debug              # 실행 SQL
    org.hibernate.orm.jdbc.bind: trace    # ? 자리에 들어간 값 (Hibernate 6 이상 카테고리명)
spring:
  jpa:
    properties:
      hibernate.format_sql: true          # SQL 줄바꿈 정렬
```

**통계(Statistics)** — `hibernate.generate_statistics=true`로 켜면 `SessionFactory`의 `Statistics` 객체에서 실행 문장 수·엔티티 로드 수를 읽을 수 있습니다. 쿼리 수를 테스트로 고정할 때 씁니다. 세션 단위 요약 로그는 Hibernate 7.4 기준 `org.hibernate.session.metrics` 카테고리를 DEBUG로 올리면 세션이 닫힐 때 `Logging session metrics: ... executing N JDBC statements` 형태로 찍힙니다(카테고리 이름은 Hibernate 버전마다 달랐으므로 다른 버전에서는 확인이 필요합니다).

**쿼리 수 고정 테스트** — 아래 참고 코드는 "대출 목록 조회 + 도서 제목 읽기"가 SQL 1번으로 끝나는지 검사합니다. 데이터를 넣은 뒤 `flush()`·`clear()`로 영속성 컨텍스트를 비워야 1차 캐시가 결과를 가리지 않습니다(B-6):

```java
@DataJpaTest(properties = "spring.jpa.properties.hibernate.generate_statistics=true")
class LoanQueryCountTest {

    @Autowired LoanRepository loanRepository;
    @Autowired EntityManagerFactory emf;
    @Autowired TestEntityManager em;

    @Test
    void 회원별_대출목록은_SQL_1번() {
        // given: 회원 1명, 도서·대출 3건 저장 (생략)
        em.flush();
        em.clear();                                   // 1차 캐시 비우기
        Statistics stats = emf.unwrap(SessionFactory.class).getStatistics();
        stats.clear();

        loanRepository.findByMemberIdOrderByIdDesc(memberId)
                .forEach(loan -> loan.getBook().getTitle());   // 지연 로딩 유발

        assertThat(stats.getPrepareStatementCount()).isEqualTo(1);
    }
}
```

Spring Boot 4에서 `@DataJpaTest`는 `org.springframework.boot.data.jpa.test.autoconfigure` 패키지로 옮겨졌습니다(Boot 3.x는 `org.springframework.boot.test.autoconfigure.orm.jpa`). `TestEntityManager`는 `org.springframework.boot.jpa.test.autoconfigure` 패키지입니다.

---

## B-1. N+1 쿼리 {#b1}

| 구분 | 내용 |
|------|------|
| 증상 | 예외는 없습니다. SQL 로그에 목록 조회 `select ... from loan` 1번 뒤에 `select ... from book where id=?`가 행 수(N)만큼 반복됩니다. 데이터가 늘수록 느려집니다. |
| 원인 | 목록을 1번 읽은 뒤, 각 행의 지연 로딩 연관을 접근할 때마다 쿼리가 1번씩 나갑니다. Hibernate 문서는 이것을 "Java 데이터 접근 성능 문제의 가장 흔한 원인"이라고 부르고, Hibernate의 버그가 아니라 어떤 데이터가 필요한지 아는 개발자만 풀 수 있는 문제라고 설명합니다. `@ManyToOne` 기본값 EAGER도 N+1의 원인이 됩니다(아래 부기). |
| 확인 | SQL 로그에서 같은 모양의 `where id=?` 반복을 셉니다. 테스트로 고정하려면 위 "쿼리 수 고정 테스트"를 씁니다. |

**해결 — 언제 무엇을**:

| 선택지 | 언제 | 비고 |
|--------|------|------|
| `join fetch` (JPQL) | 상세 조회, 연관이 반드시 필요한 조회 | Hibernate 문서의 기본 권장: "거의 항상 outer join fetching" |
| `@EntityGraph(attributePaths = "book")` | Spring Data 메서드 이름 쿼리에 연관만 추가할 때 | 엔티티의 `fetch = LAZY`는 그대로 두고 이 메서드만 조인 |
| DTO projection | 목록 API (일부 필드만 필요) | 엔티티를 안 읽으므로 지연 로딩 자체가 없음 |
| 배치 페치 (B-14) | 컬렉션이 여럿이라 조인하면 곱집합이 커질 때 | Hibernate 문서: "완화할 뿐 해결은 아님" |

```java
// 메서드 이름 쿼리 + 연관 한 개만 조인
@EntityGraph(attributePaths = "book")
List<Loan> findByMemberIdOrderByIdDesc(Long memberId);

// JPQL로 직접
@Query("select l from Loan l join fetch l.member join fetch l.book")
List<Loan> findAllWithMemberAndBook();
```

**부기 — fetch 기본값**: Jakarta Persistence 3.2 기준 `@ManyToOne`·`@OneToOne`의 기본값은 `EAGER`, `@OneToMany`·`@ManyToMany`는 `LAZY`입니다. Hibernate 문서는 `@ManyToOne` EAGER 기본값을 "JPA의 매우 불행한 오기능"이라 부르며 모든 연관에 `fetch = LAZY`를 명시하고, 필요한 곳에서만 join fetch·엔티티 그래프로 즉시 로딩하라고 권합니다. 개발 중인 Jakarta Persistence 4.0은 `FetchType.DEFAULT`를 새로 두어 이 기본값을 바꿀 길을 열고 있습니다.

| 교재·실습 | 위치 |
|----------|------|
| N+1 첫 정의 | [[java-study-ch07]] 7.5 "왜 SQL 기본기가 먼저 필요한가" |
| ORM 연결 목록·페치 조인 소개 | [[java-study-ch07]] 7.6 "ORM과 연결해서 보기", [[guide-java-querydsl-deep-dive]] 2절 페치 조인 |
| fetch join 메서드 비교 | [[guide-java-querydsl-deep-dive]] 7절 (`findAllWithMemberAndBook`) |
| N+1은 조회 전략 문제 | [[java-study-ch07]] 7.8 "8. N+1은 Querydsl 문법 문제가 아닙니다" |
| `@EntityGraph` 실습·로그 비교 도전 과제 | [[guide-java-practice-library-merge]] 2장, 도전 과제 1 |

## B-2. fetch join + 페이징 {#b2}

| 구분 | 내용 |
|------|------|
| 증상 | 컬렉션 fetch join 쿼리에 `Pageable`·`setMaxResults()`를 걸면 경고 `HHH90003004: firstResult/maxResults specified with collection fetch; applying in memory`가 찍히고, SQL에 `limit`/`offset`이 없습니다. 데이터가 많으면 메모리 사용량이 급증합니다. |
| 원인 | 컬렉션을 조인하면 부모 1건이 자식 수만큼 행으로 불어나므로, SQL `limit`을 그대로 걸면 부모 기준 페이지가 맞지 않습니다. 그래서 Hibernate 6 ~ 7.3은 전체 결과를 읽은 뒤 JVM 메모리에서 잘랐습니다. |
| 확인 | 경고 로그 + SQL에 `limit`/`fetch first`가 빠졌는지 확인합니다. 개발·테스트에서 `hibernate.query.fail_on_pagination_over_collection_fetch=true`를 켜면 경고 대신 예외가 나서 놓치지 않습니다(기본값 false). |

**버전별 동작 — Boot 4.0과 4.1이 다릅니다**:

| 버전 | 컬렉션 fetch join + 페이징 |
|------|--------------------------|
| Spring Boot 4.0 (Hibernate 7.2) | 메모리 페이징 + `HHH90003004` 경고 (Hibernate 6과 같음) |
| Spring Boot 4.1 (Hibernate 7.4) | 서브쿼리 안의 limit/offset을 지원하는 DB(Sybase ASE를 뺀 지원 DB 전부)에서는 DB에서 제대로 페이징합니다. `getResultStream()`·`scroll()`과의 조합도 안전해졌습니다. 옛 동작은 쿼리 힌트 `org.hibernate.limitInMemory`로 되돌릴 수 있습니다. |

**해결 — 언제 무엇을**:

| 선택지 | 언제 |
|--------|------|
| 목록은 DTO projection + 필요한 조인만 | 목록 API의 기본값 (교재 7.8 권장과 같음) |
| 부모만 페이징 조회 → 컬렉션은 배치 페치(B-14) | Boot 4.0 이하, 또는 컬렉션이 커서 조인 행 폭증이 부담될 때 |
| 부모 ID만 페이징 조회 → `where id in :ids` + fetch join 2차 쿼리 | 정렬·페이지가 정확해야 하고 컬렉션도 한 번에 필요할 때 |
| Hibernate 7.4의 DB 페이징 그대로 사용 | Boot 4.1 이상이고 SQL 로그에서 `limit`이 들어간 것을 확인했을 때 |

Spring Data JPA에서 fetch join JPQL에 `Page<T>`를 반환하면 count 쿼리를 자동 생성할 때 fetch join이 걸림돌이 되므로 `countQuery`를 따로 적는 편이 안전합니다. Hibernate 6부터는 join fetch로 생긴 중복 엔티티를 메모리에서 자동 제거하므로, 중복 제거 목적으로 `distinct`를 붙일 필요가 없습니다(Hibernate 사용자 가이드).

| 교재·실습 | 위치 |
|----------|------|
| fetch join과 페이징 충돌 언급 | [[java-study-ch07]] 7.6 "ORM과 연결해서 보기", [[guide-java-querydsl-deep-dive]] 2절 |
| 상세·목록 구분, 목록은 DTO | [[java-study-ch07]] 7.8 "5. fetch join은 상세 조회와 목록 조회를 구분해서 씁니다", "6.", "자주 하는 실수" |

## B-3. MultipleBagFetchException {#b3}

| 구분 | 내용 |
|------|------|
| 증상 | 기동 시(Spring Data 쿼리 검증) 또는 쿼리 실행 시 `org.hibernate.loader.MultipleBagFetchException: cannot simultaneously fetch multiple bags: [Post.comments, Post.tags]`. JPA API를 거치면 `IllegalArgumentException` 등으로 한 번 감싸져 나올 수 있습니다. |
| 원인 | 한 쿼리에서 **bag** 두 개 이상을 동시에 fetch join했습니다. bag은 순서 컬럼(`@OrderColumn`) 없는 `List`·`Collection` 매핑입니다. 두 컬렉션을 한 번에 조인하면 곱집합 행이 생기는데, 중복을 허용하는 bag은 어느 행이 진짜 원소인지 구분할 수 없어 Hibernate가 거부합니다. |
| 확인 | 예외 메시지의 대괄호 안에 문제 컬렉션 이름이 나옵니다. 엔티티에서 그 필드 타입이 `List`/`Collection`인지 봅니다. |

**해결 — 언제 무엇을**:

| 선택지 | 언제 | 대가 |
|--------|------|------|
| 쿼리를 나눠 컬렉션 하나씩 fetch join | 기본 권장. 같은 트랜잭션 안에서 두 번째 쿼리가 같은 부모 엔티티에 컬렉션을 채움 | 쿼리 2번 |
| 컬렉션 하나 이상을 배치 페치(B-14)로 | 두 번째 컬렉션이 꼭 즉시 필요하지 않을 때 | 지연 로딩이 남음 |
| `List` → `Set` | 원소 순서·중복이 필요 없을 때 | 예외는 사라지지만 곱집합 행은 그대로 (자식 10×10 = 100행). `equals`·`hashCode` 설계가 필요(B-13) |

```java
// 같은 트랜잭션에서 두 번에 나눠 읽기 — 두 번째 쿼리가 같은 Post 인스턴스의 tags를 채운다
List<Post> posts = em.createQuery(
        "select p from Post p left join fetch p.comments where p.id in :ids", Post.class)
        .setParameter("ids", ids).getResultList();
em.createQuery(
        "select p from Post p left join fetch p.tags where p.id in :ids", Post.class)
        .setParameter("ids", ids).getResultList();
```

교재에는 없는 항목입니다. Hibernate 문서의 bag 정의(사용자 가이드 컬렉션 매핑)와 MultipleBagFetchException 소스를 근거로 썼습니다.

## B-4. LazyInitializationException {#b4}

| 구분 | 내용 |
|------|------|
| 증상 | 단일 연관: `org.hibernate.LazyInitializationException: Could not initialize proxy [dev.wonslab.library.domain.Book#1] - no session` (세션이 닫혔으면 `- the owning session was closed`). 컬렉션: `Cannot lazily initialize collection of role 'dev.wonslab...Member.loans' with key '1' (no session or session was closed)` |
| 원인 | 지연 로딩 프록시·컬렉션은 자신을 읽어 온 영속성 컨텍스트가 살아 있을 때만 초기화할 수 있습니다. 트랜잭션(서비스 메서드)이 끝나 컨텍스트가 닫힌 뒤 컨트롤러·뷰·직렬화(Jackson)에서 연관을 건드리면 납니다. OSIV를 끈 프로젝트(B-5)에서 자주 만납니다. |
| 확인 | 스택 트레이스에서 예외가 난 호출 위치가 `@Transactional` 메서드 밖(컨트롤러, `toString`, JSON 변환)인지 봅니다. |

**해결 — 언제 무엇을**:

| 선택지 | 언제 |
|--------|------|
| DTO 변환을 서비스(트랜잭션) 안에서 끝내기 | 기본 권장. 응답에 필요한 값을 트랜잭션 안에서 다 읽고 DTO로 넘김 |
| 필요한 연관을 join fetch·`@EntityGraph`로 미리 읽기 | 그 화면에 연관이 항상 필요할 때 (B-1과 함께 해결) |
| OSIV 켜기 | 권장하지 않음 — 원인을 덮을 뿐이고 B-5의 대가가 따름 |
| 엔티티를 응답으로 직접 반환하지 않기 | Jackson이 지연 연관을 따라가다 나는 경우 |

`hibernate.enable_lazy_load_no_trans`처럼 트랜잭션 밖 지연 로딩을 허용하는 설정도 있지만, 연관마다 임시 세션을 열어 N+1을 숨기므로 이 부록에서는 해결책으로 다루지 않습니다.

| 교재·실습 | 위치 |
|----------|------|
| 대출 응답에서 `LazyInitializationException` | [[guide-java-practice-spring-library]] "자주 나는 에러 → 원인" |

## B-5. OSIV (Open Session/EntityManager In View) {#b5}

| 구분 | 내용 |
|------|------|
| 증상 | 웹 애플리케이션 기동 로그에 `spring.jpa.open-in-view is enabled by default. Therefore, database queries may be performed during view rendering. Explicitly configure spring.jpa.open-in-view to disable this warning` 경고. 켜진 상태에서는 컨트롤러·뷰에서도 지연 로딩 쿼리가 나가고, 요청이 끝날 때까지 DB 커넥션을 붙잡을 수 있습니다. |
| 원인 | Spring Boot는 웹 애플리케이션에서 `OpenEntityManagerInViewInterceptor`를 기본 등록합니다. `spring.jpa.open-in-view` 기본값이 `true`이고, 값을 명시하지 않으면 위 경고를 찍습니다(Boot 4.1 소스 기준 동일). |
| 확인 | 기동 로그의 경고 유무, 컨트롤러 계층 이후에 찍히는 SQL 로그를 봅니다. |

**해결 — 언제 무엇을**:

| 선택 | 언제 |
|------|------|
| `false`로 끄기 | REST API 서버의 권장 기본. 지연 로딩이 서비스 안으로 한정되고, 트랜잭션 경계가 코드에서 드러남. 끈 뒤 나는 B-4는 DTO 변환 위치를 고쳐 해결 |
| `true`를 명시 | 서버 렌더링 뷰에서 지연 로딩을 쓰는 것을 의도적으로 택했을 때. 명시하면 경고가 사라짐 |

```yaml
spring:
  jpa:
    open-in-view: false   # 지연 로딩은 트랜잭션(서비스) 안에서만
```

| 교재·실습 | 위치 |
|----------|------|
| `open-in-view: false` 설정 | [[guide-java-practice-spring-library]] 2장 "설정과 프로파일", [[guide-java-practice-library-book-search]] 설정 |

## B-6. 영속성 컨텍스트·1차 캐시·변경 감지 {#b6}

| 구분 | 내용 |
|------|------|
| 증상 | ① `save()`를 부르지 않았는데 커밋 시점에 UPDATE가 나감 ② 같은 트랜잭션에서 `findById(1L)`을 두 번 불렀는데 SELECT는 1번 ③ 테스트에서 저장 직후 조회하면 쿼리가 안 나가 매핑 오류를 놓침 |
| 원인 | `EntityManager`(Hibernate `Session`)마다 영속성 컨텍스트가 있고, Hibernate 문서는 이것을 "현재 트랜잭션에서 읽은 데이터의 캐시", 곧 1차 캐시라고 설명합니다. 컨텍스트가 관리하는(managed) 엔티티는 flush 때 처음 읽은 상태와 비교되어(자동 변경 감지, automatic dirty checking) 바뀐 필드가 UPDATE로 나갑니다. flush는 커밋 직전과, 결과에 영향을 줄 수 있는 쿼리 실행 직전에 일어납니다(기본 `FlushMode.AUTO`). |
| 확인 | SQL 로그에서 UPDATE가 커밋 시점에 찍히는지 봅니다. 테스트는 `flush()` + `clear()` 뒤에 조회해야 실제 SELECT가 나갑니다. |

**정리 — 언제 무엇이 일어나는가**:

| 상황 | 동작 |
|------|------|
| 트랜잭션 안에서 조회한 엔티티의 필드 변경 | `save()` 없이 flush 때 UPDATE (변경 감지) |
| 같은 컨텍스트에서 같은 ID `find` | 두 번째부터 캐시에서 같은 인스턴스 반환, SELECT 없음 |
| JPQL 쿼리 | 항상 DB에 SQL을 보냄. 결과 행이 이미 컨텍스트에 있으면 기존 인스턴스를 돌려줌 |
| 트랜잭션 밖(준영속) 객체의 변경 | 반영 안 됨. `save()`가 `merge`로 반영 |
| 롤백 | DB만 되돌림. Hibernate는 메모리 속 객체 상태를 되돌리지 않음 |

Spring Data의 `save()`는 새 엔티티면 `persist`, 아니면 `merge`를 부릅니다. 새 엔티티 판정은 non-primitive `@Version` 필드가 있으면 그 값이 `null`인지, 없으면 ID가 `null`인지로 합니다(직접 ID를 할당하는 엔티티는 `Persistable`로 판정을 바꿔야 합니다). 이미 managed인 엔티티에 `save()`를 불러도 해는 없지만 필요도 없습니다.

| 교재·실습 | 위치 |
|----------|------|
| 반납은 `save()` 없이 변경 감지 | [[guide-java-practice-spring-library]] 7장 "서비스 — 업무 규칙 구현" |

교재 본문에는 영속성 컨텍스트 개념 설명이 없습니다. 위 내용은 Hibernate 7 소개서(1.5 Stateful and stateless sessions, 자동 flush 절)와 Spring Data JPA "Saving Entities" 문서로 썼습니다.

## B-7. 연관관계 주인과 mappedBy {#b7}

| 구분 | 내용 |
|------|------|
| 증상 | 양방향 연관에서 `team.getMembers().add(member)`만 했더니 `member.team_id`가 `null`로 저장됨. 또는 같은 트랜잭션 안에서 반대쪽 컬렉션이 비어 보임. |
| 원인 | 양방향 연관은 주인(owning side) 한쪽만 DB를 갱신합니다. Jakarta Persistence 명세상 일대다·다대일 양방향에서는 다(N)쪽, 곧 FK를 가진 `@ManyToOne`이 주인이며, 반대쪽은 `mappedBy`로 주인을 가리킵니다. Hibernate 문서: "연관의 주인이 아닌 쪽에 한 변경은 DB에 절대 동기화되지 않습니다." |
| 확인 | INSERT/UPDATE SQL의 FK 컬럼 값을 봅니다. 매핑에서 `mappedBy`가 어느 쪽에 있는지 봅니다(`@ManyToOne`에는 `mappedBy`를 쓸 수 없습니다). |

**해결** — 주인 쪽을 반드시 세팅하고, 메모리 속 두 객체도 맞추기 위해 양쪽을 함께 바꾸는 편의 메서드를 둡니다. Hibernate 사용자 가이드도 양쪽 동기화를 위해 add/remove 헬퍼 메서드를 두는 것을 좋은 관례로 소개합니다:

```java
@Entity
public class Team {
    @Id @GeneratedValue
    private Long id;

    @OneToMany(mappedBy = "team")              // 주인이 아님 — Member.team이 FK 관리
    private List<Member> members = new ArrayList<>();

    public void addMember(Member member) {     // 편의 메서드: 양쪽을 함께 맞춘다
        members.add(member);
        member.setTeam(this);                  // DB에 반영되는 쪽은 이 줄
    }

    public void removeMember(Member member) {
        members.remove(member);
        member.setTeam(null);
    }
}
```

| 선택 | 언제 |
|------|------|
| 단방향 `@ManyToOne`만 | 기본 출발점. 반대쪽 컬렉션 탐색이 정말 필요할 때만 양방향 추가 |
| 양방향 + 편의 메서드 | 부모에서 자식 컬렉션을 자주 탐색·조작할 때 |
| ID 참조 | 애그리거트 경계를 넘는 연관 ([[concept-id-reference-vs-object-reference]]) |

교재에 없는 항목입니다. 근거는 Jakarta Persistence 3.2 명세 2장(양방향 관계 규칙)과 Hibernate 7 소개서·사용자 가이드입니다.

## B-8. cascade·orphanRemoval 오용 {#b8}

| 구분 | 내용 |
|------|------|
| 증상 | ① 자식(`Loan`)을 지웠더니 부모(`Member`)와 그 회원의 다른 대출까지 삭제됨 ② 컬렉션에서 자식을 뺐는데 행이 DB에 남음 ③ 뺀 자식을 다른 부모에 붙였더니 삭제됨 |
| 원인 | ①은 `@ManyToOne(cascade = CascadeType.REMOVE)`(또는 `ALL`)처럼 자식 → 부모 방향으로 삭제를 전파했기 때문입니다. 명세는 `cascade=REMOVE`를 `@OneToOne`·`@OneToMany`에만 쓰라고 하고, 다른 연관에 쓰면 이식성이 없다고 명시합니다. ②는 `orphanRemoval` 없이 컬렉션에서만 뺐기 때문입니다(연관만 끊김). ③은 `orphanRemoval = true`인 자식은 부모가 "독점 소유"한다는 전제라서, 명세가 고아가 된 엔티티를 다른 관계에 다시 붙이지 말라고 하기 때문입니다. |
| 확인 | 삭제 시점의 DELETE SQL 대상 테이블을 봅니다. 매핑에서 `cascade` 방향(부모 → 자식인지)을 봅니다. |

**해결 — 언제 무엇을**:

| 설정 | 쓸 때 | 쓰지 말 때 |
|------|------|-----------|
| `cascade = PERSIST` (또는 `ALL`) on `@OneToMany` | 자식의 생명주기가 부모에 완전히 속할 때 (주문 → 주문 항목) | 자식이 다른 곳에서도 참조될 때 (회원 → 대출: 대출은 도서도 참조) |
| `orphanRemoval = true` | 컬렉션에서 빼면 곧 삭제여야 하는 독점 자식 | 자식을 다른 부모로 옮기는 경우 |
| `@ManyToOne`에 `cascade` | 거의 없음 | 기본적으로 쓰지 않음 |

```java
// 주문이 주문 항목을 독점 소유 — 저장·삭제를 전파하고, 컬렉션에서 빼면 삭제
@OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
private List<OrderLine> lines = new ArrayList<>();
```

명세상 `orphanRemoval`이 켜진 연관은 부모를 `remove`할 때 자식에게도 삭제가 전파되므로 `cascade=REMOVE`를 따로 적을 필요가 없습니다. 교재에 없는 항목이며, 근거는 Jakarta Persistence 3.2 명세 2장과 Hibernate 7 소개서의 cascade 예시입니다.

## B-9. @Transactional 자기 호출 {#b9}

| 구분 | 내용 |
|------|------|
| 증상 | 같은 클래스의 `@Transactional`(또는 `REQUIRES_NEW`, `readOnly`) 메서드를 내부에서 `this.method()`로 불렀더니 트랜잭션 설정이 적용되지 않음. 예외가 나도 롤백 안 됨, 별도 트랜잭션으로 안 나뉨. 에러 로그는 없습니다. |
| 원인 | Spring 기본 프록시 모드에서는 프록시를 거쳐 들어오는 외부 호출만 가로챕니다. 대상 객체 안에서 자기 메서드를 부르면 프록시가 아니라 `this`를 호출하므로 어드바이스가 실행되지 않습니다(Spring 공식 문서). |
| 확인 | `logging.level.org.springframework.transaction.interceptor: trace`로 트랜잭션 시작 로그(`Getting transaction for [...]`)가 그 메서드에 찍히는지 봅니다. 테스트에서는 `TransactionSynchronizationManager.isActualTransactionActive()`로 확인할 수 있습니다. |

**해결 — 공식 문서의 우선순위대로**:

| 순위 | 선택지 | 비고 |
|------|--------|------|
| 1 | 클래스 분리 — 트랜잭션 메서드를 다른 빈으로 옮겨 주입받아 호출 | Spring 문서가 "가장 덜 침습적인 최선"이라 부름 |
| 2 | 자기 자신 주입(self injection)으로 프록시를 받아 호출 | 순환 참조 구조라 읽기 어려움 |
| 3 | `AopContext.currentProxy()` | 문서가 "강하게 권하지 않음", 최후 수단 |
| 별도 | `TransactionTemplate`(프로그래밍 방식)으로 경계를 코드에 직접 | 메서드 일부만 트랜잭션이 필요할 때 |
| 별도 | AspectJ 모드(`mode = AdviceMode.ASPECTJ`) | 바이트코드 위빙이라 자기 호출 문제가 없음. 빌드 설정 부담 |

```java
// 1순위: 분리 — 기록은 독립 트랜잭션으로 남겨야 하므로 별도 빈으로
@Service
class LoanService {
    private final LoanAuditWriter auditWriter;     // 다른 빈 → 프록시를 거친다

    LoanService(LoanAuditWriter auditWriter) {
        this.auditWriter = auditWriter;
    }

    @Transactional
    public void loan(Long memberId, Long bookId) {
        // ... 대출 처리
        auditWriter.write(memberId, bookId);        // REQUIRES_NEW가 적용됨
    }
}

@Component
class LoanAuditWriter {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void write(Long memberId, Long bookId) { /* ... */ }
}
```

**부기 — 메서드 가시성**: Spring 6.0부터 클래스 기반 프록시에서는 `protected`·package-private 메서드도 트랜잭션이 적용됩니다. 인터페이스 기반 프록시는 여전히 `public`이어야 하고, `private` 메서드는 어느 프록시로도 가로챌 수 없습니다.

| 교재·실습 | 위치 |
|----------|------|
| "내부 자기 호출에는 프록시가 적용되지 않는 경우" (해결책 없음) | [[java-study-ch04]] 4.5 프록시 패턴 "주의할 점" |
| self-invocation 함정과 별도 Bean 분리 | [[concept-spring-core]] "핵심 함정: Self-Invocation" |

## B-10. @Transactional 롤백 정책 {#b10}

| 구분 | 내용 |
|------|------|
| 증상 | 서비스 메서드가 체크 예외(`IOException`, 직접 만든 `extends Exception`)를 던졌는데 그 전까지의 INSERT/UPDATE가 커밋됨. |
| 원인 | Spring 기본 규칙: `RuntimeException`과 `Error`는 롤백, 체크 예외는 롤백하지 않습니다. |
| 확인 | 예외 타입의 상속 계층을 봅니다. 트랜잭션 TRACE 로그에서 `Completing transaction`(커밋)인지 롤백인지 봅니다. |

| 선택지 | 언제 |
|--------|------|
| `@Transactional(rollbackFor = Exception.class)` | 메서드 단위로 체크 예외도 롤백할 때 |
| 업무 예외를 `RuntimeException` 하위로 설계 | 새 코드의 기본 |
| `@EnableTransactionManagement(rollbackOn = RollbackOn.ALL_EXCEPTIONS)` | Spring 6.2부터. 애플리케이션 전체 기본 규칙을 "모든 예외 롤백"으로 바꿀 때 |

상세 배경·메타 애너테이션 방식은 [[concept-transactional-rollback-policy]]에 있습니다.

## B-11. readOnly 트랜잭션 {#b11}

| 구분 | 내용 |
|------|------|
| 증상 | 클래스에 `@Transactional(readOnly = true)`를 붙인 서비스에서 쓰기 메서드에 `@Transactional`을 빠뜨렸더니, 엔티티를 바꿔도 UPDATE가 나가지 않음(예외도 없음). |
| 원인 | Spring의 `HibernateJpaDialect`는 읽기 전용 트랜잭션에서 Hibernate 세션의 flush 모드를 `FlushMode.MANUAL`로 바꾸고(트랜잭션 로컬 `EntityManager`면 `setDefaultReadOnly(true)`까지) flush를 막습니다. 변경 감지가 일어나지 않으니 UPDATE도 없습니다. JDBC 커넥션에도 read-only 플래그가 전달될 수 있습니다. |
| 확인 | 해당 메서드에 실제 적용된 속성을 트랜잭션 TRACE 로그로 봅니다. 메서드 단위 설정이 클래스 단위 설정보다 우선합니다. |

**해결·관례**:

| 관례 | 이유 |
|------|------|
| 클래스에 `@Transactional(readOnly = true)`, 쓰기 메서드에만 `@Transactional` | 조회가 기본, 쓰기가 예외라는 것을 코드 모양으로 드러냄 |
| 쓰기 메서드의 `@Transactional` 누락은 테스트로 잡기 | 변경 후 `flush`·`clear`·재조회로 값이 바뀌었는지 검증 |
| `readOnly`는 `REQUIRED`·`REQUIRES_NEW` 전파에서만 의미 | Spring 문서 속성 표 기준 |

| 교재·실습 | 위치 |
|----------|------|
| 클래스 `readOnly = true` + 쓰기 메서드 `@Transactional` 관례 | [[guide-java-practice-spring-library]] 7장 |
| Command/Query 서비스 분리와 `readOnly` | [[guide-java-practice-layered-quotation]] (MyBatis 기반 예시) |

## B-12. Enum ordinal 저장 {#b12}

| 구분 | 내용 |
|------|------|
| 증상 | DB의 `status` 컬럼에 `0`, `1` 숫자가 저장됨. enum 상수 순서를 바꾸거나 중간에 추가한 뒤 기존 데이터의 의미가 조용히 바뀜. |
| 원인 | `@Enumerated`의 기본값이 `EnumType.ORDINAL`(Jakarta Persistence 3.2)이라 선언 순서 번호가 저장됩니다. `@Enumerated` 자체를 빼먹어도 같은 결과입니다. |
| 확인 | DDL 로그의 컬럼 타입(정수인지)과 저장된 값을 봅니다. |

해결은 `@Enumerated(EnumType.STRING)` + `@Column(length = ...)` 명시입니다. 이름 변경 시 마이그레이션 등 상세는 [[concept-jpa-enum-mapping]]에 있고, 실습의 같은 증상은 [[guide-java-practice-spring-library]] "자주 나는 에러 → 원인"에 있습니다.

## B-13. equals·hashCode와 프록시 {#b13}

| 구분 | 내용 |
|------|------|
| 증상 | ① `HashSet`에 저장 전 엔티티를 넣고 `persist` 했더니 나중에 `contains`가 false ② 지연 로딩 프록시와 실제 엔티티를 `equals`로 비교하면 false ③ `equals` 안에서 상대 필드를 직접 읽었더니 `null` |
| 원인 | ①은 DB가 생성하는 ID를 해시코드에 넣었기 때문입니다. 저장 전에는 ID가 `null`이라 저장 후 해시가 바뀝니다. ②는 `getClass()` 비교 때문입니다. Hibernate 프록시는 엔티티의 하위 클래스라 클래스가 다릅니다. ③은 프록시가 메서드 호출 시점에 초기화되므로 필드를 직접 읽으면 초기화되지 않은 값을 보게 되기 때문입니다. |
| 확인 | `equals`·`hashCode` 구현에서 생성 ID·`getClass()`·필드 직접 접근을 찾습니다. |

**Hibernate 문서의 원칙**:

| 원칙 | 내용 |
|------|------|
| 바뀌는 필드는 해시코드에서 제외 | 필드가 바뀔 때마다 그 엔티티를 담은 컬렉션을 다시 해시해야 함 |
| DB 생성 ID는 해시코드에 넣지 않는 쪽 권장 | 저장 전 해시 컬렉션에 넣지 않도록 극도로 주의해야 함 |
| 자연 키(natural key) 사용 권장 | DB 유니크 제약과 일치하는 불변 필드 조합 (`@NaturalId`) |
| 타입 검사는 `getClass()` 대신 `instanceof` | 프록시(하위 클래스)도 같은 엔티티로 인정 |

```java
@Entity
public class Book {
    @Id @GeneratedValue
    private Long id;

    @NaturalId
    @Column(nullable = false, unique = true)
    private String isbn;

    public String getIsbn() { return isbn; }

    @Override
    public boolean equals(Object other) {
        return other instanceof Book that          // getClass()가 아니라 instanceof
                && isbn.equals(that.getIsbn());    // 상대는 getter로 — 프록시도 초기화됨
    }

    @Override
    public int hashCode() {
        return isbn.hashCode();                    // 자연 키 기준
    }
}
```

자연 키가 없는 엔티티에 Lombok `@EqualsAndHashCode`·`@Data`를 그대로 붙이면 모든 필드(연관 포함)가 들어가 위 원칙을 모두 어기고, 양방향 연관에서는 무한 재귀가 날 수 있습니다. 교재에 없는 항목이며, 근거는 Hibernate 7 소개서 3.26 "equals() and hashCode()"입니다.

## B-14. default_batch_fetch_size·@BatchSize {#b14}

| 구분 | 내용 |
|------|------|
| 증상 | 컬렉션이 여러 개이거나 그래프가 깊어 모든 조회를 fetch join으로 막기 어렵고, 곳곳에서 N+1이 남음. |
| 원인 | 배치 페치·서브셀렉트 페치는 Hibernate 기본값에서 꺼져 있습니다. 기본 상태에서 Hibernate는 `@BatchSize`가 붙은 엔티티·컬렉션에만 배치 페치를 씁니다. |
| 확인 | 켠 뒤 SQL 로그에서 `where id=?` N번이 `where id in (?, ?, ...)`(PostgreSQL은 `= any (?)`) 몇 번으로 바뀌는지 봅니다. |

**해결 — 전역 또는 국소**:

```yaml
spring:
  jpa:
    properties:
      hibernate.default_batch_fetch_size: 50   # 1보다 큰 값이면 배치 페치 활성화 (값은 측정으로 정함)
```

```java
@OneToMany(mappedBy = "member")
@BatchSize(size = 50)                 // org.hibernate.annotations.BatchSize — 이 컬렉션만
private List<Loan> loans = new ArrayList<>();
```

| 선택지 | 언제 |
|--------|------|
| `hibernate.default_batch_fetch_size` | 프로젝트 전체의 N+1 바닥을 낮추는 안전망 |
| `@BatchSize` (엔티티 클래스·컬렉션 필드) | 특정 연관만 |
| `hibernate.use_subselect_fetch` / `@Fetch(FetchMode.SUBSELECT)` | 첫 쿼리를 서브쿼리로 다시 써서 컬렉션을 한 번에 |

Hibernate 문서는 배치 페치가 N+1을 "완화하지만 해결하지는 않는다"고 하고, 진짜 해결은 조인 페치이며 배치 페치는 조인하면 곱집합이 너무 커지는 드문 경우의 최선이라고 설명합니다. 배치 크기에 대한 공식 권장 숫자는 없습니다("1보다 큰 적절한 값"). 교재 7.8은 "배치 크기 최적화 검토"를 한 줄로만 언급합니다.

## B-15. 벌크 연산 후 영속성 컨텍스트 불일치 {#b15}

| 구분 | 내용 |
|------|------|
| 증상 | `@Modifying @Query("update Book b set b.price = b.price * 1.1")` 실행 뒤 같은 트랜잭션에서 `findById`로 읽은 엔티티 가격이 옛날 값. 또는 벌크 UPDATE 전에 바꾼 엔티티 변경이 사라지거나 덮어씀. |
| 원인 | 벌크 UPDATE/DELETE는 DB에 바로 SQL을 보내며 영속성 컨텍스트를 거치지 않습니다. 명세: "영속성 컨텍스트는 벌크 update/delete 결과와 동기화되지 않습니다." 이미 컨텍스트에 있던 엔티티는 옛 값을 유지하고, `find`는 1차 캐시의 옛 인스턴스를 돌려줍니다. 또한 벌크 UPDATE는 낙관적 락 검사를 우회합니다(버전 컬럼 자동 증가 없음). |
| 확인 | 벌크 쿼리 앞뒤로 같은 엔티티를 조회해 값과 SELECT 발생 여부를 봅니다. |

**해결 — 언제 무엇을**:

| 선택지 | 언제 |
|--------|------|
| `@Modifying(clearAutomatically = true)` | 벌크 연산 뒤 같은 트랜잭션에서 엔티티를 다시 읽을 때. 컨텍스트를 비워 재조회 시 DB에서 읽게 함 |
| `@Modifying(flushAutomatically = true)` | 벌크 연산 전에 미반영 변경을 먼저 flush해야 할 때 (clear가 미반영 변경을 버리는 것을 막음) |
| 벌크 연산을 트랜잭션 첫머리에 두거나 별도 트랜잭션으로 | 컨텍스트에 엔티티가 쌓이기 전에 실행 |
| HQL `update versioned` | 벌크 UPDATE에서도 버전 컬럼을 올려야 할 때 (Hibernate 확장) |

```java
@Modifying(flushAutomatically = true, clearAutomatically = true)
@Query("update Book b set b.price = b.price * 1.1 where b.category = :category")
int raisePrice(@Param("category") String category);
```

Spring Data JPA 문서는 미반영 변경까지 버리게 되므로 기본으로는 자동 clear를 하지 않는다고 설명합니다. 두 속성의 기본값은 모두 `false`입니다. 교재에 없는 항목입니다.

## B-16. 낙관적 락 @Version 충돌 {#b16}

| 구분 | 내용 |
|------|------|
| 증상 | 동시에 같은 행을 고치면 나중 커밋에서 `org.springframework.orm.ObjectOptimisticLockingFailureException: Object of class [...Book] with identifier [1]: optimistic locking failed`. 원인 예외로 Hibernate `StaleObjectStateException: Row was already updated or deleted by another transaction for entity [...Book#1]` 또는 `jakarta.persistence.OptimisticLockException`이 붙습니다. |
| 원인 | `@Version` 엔티티의 UPDATE/DELETE에는 `where ... and version=?` 조건이 붙습니다. 다른 트랜잭션이 먼저 버전을 올렸으면 갱신 행이 0이 되고, Hibernate는 현재 세션이 낡은 데이터로 작업 중이라고 판단해 예외를 던집니다. |
| 확인 | SQL 로그의 UPDATE에 `version` 조건이 있는지, 영향 행 수가 0이었는지 봅니다. 통계의 `getOptimisticFailureCount()`로 빈도를 셀 수 있습니다. |

```java
@Entity
public class Book {
    @Id @GeneratedValue
    private Long id;

    @Version
    private Long version;      // 래퍼 타입 — Spring Data가 null이면 새 엔티티로 판정 (B-6)
}
```

**해결 — 언제 무엇을**:

| 선택지 | 언제 |
|--------|------|
| 사용자에게 충돌 알리고 다시 시도하게 함 (HTTP 409) | 사람이 편집하는 화면 — 덮어쓰기 대신 최신 값을 보여 줌 |
| 트랜잭션 전체를 재시도 | 자동 처리 가능한 짧은 갱신 (재고 차감 등). 재시도는 **트랜잭션 밖**에서 새 트랜잭션으로 해야 함 — 실패한 세션은 버려야 하므로 같은 트랜잭션 안 재시도는 무의미 |
| 비관적 락 `@Lock(LockModeType.PESSIMISTIC_WRITE)` | 충돌이 잦아 재시도 비용이 더 클 때 |

Spring Framework 7은 코어에 `@Retryable`(`org.springframework.resilience.annotation`, `@EnableResilientMethods`로 활성화)을 두었습니다. 재시도를 걸 때는 B-9와 같은 이유로 `@Transactional` 메서드를 호출하는 **다른 빈의 메서드**에 붙이는 편이 경계가 분명합니다. 잡을 예외는 Spring 공통 타입 `OptimisticLockingFailureException`(위 예외의 상위 타입)이면 충분합니다. 교재에 없는 항목입니다.

---

## 같은 인사이트 패턴 (위키 내 연결)

이 부록의 항목 상당수는 위키에 누적된 **"기본값과 가정의 함정"** 패턴에 속합니다. 프레임워크의 기본값이 지금 쓰는 맥락에 맞는다고 가정했다가 조용히 데이터·성능 문제가 나는 구조입니다.

| 페이지 | 위험한 기본값·가정 | 결과 | 실무 권장 |
|--------|-------------------|------|----------|
| **이 부록 B-1** | `@ManyToOne`·`@OneToOne` 기본 `EAGER` | 의도치 않은 조인·N+1 | 모든 연관 `fetch = LAZY` + 필요한 곳만 join fetch |
| **이 부록 B-5** | `spring.jpa.open-in-view` 기본 `true` | 뷰에서 쿼리·커넥션 장기 점유, 트랜잭션 경계 흐림 | API 서버는 `false` |
| **이 부록 B-6** | "`save()`를 불러야 저장된다"는 가정 | 의도치 않은 UPDATE | managed 엔티티는 변경 감지로 반영됨을 전제로 설계 |
| **이 부록 B-9** | 애너테이션을 붙이면 항상 적용된다는 가정 | 자기 호출에서 트랜잭션 미적용 | 트랜잭션 메서드는 다른 빈으로 분리 |
| [[concept-transactional-rollback-policy|트랜잭션 롤백]] (B-10) | 모든 예외가 롤백된다는 가정 | 체크 예외에서 커밋 | `rollbackFor` 또는 6.2+ `rollbackOn` |
| [[concept-jpa-enum-mapping|JPA enum 매핑]] (B-12) | `@Enumerated` 기본 `ORDINAL` | enum 순서 변경 시 조용한 데이터 오염 | `EnumType.STRING` |
| [[concept-id-reference-vs-object-reference|애그리거트 참조]] | JPA 객체 참조로 애그리거트 경계 관통 | 트랜잭션 번짐·N+1 | 경계 밖은 ID 참조 |
| [[concept-spring-core|Spring 코어]] (B-9) | 프록시가 모든 호출을 가로챈다는 가정 | self-invocation 시 AOP 우회 | 별도 Bean으로 분리 |
| [[concept-db-connection-pool|DB 커넥션 풀]] | 풀의 커넥션이 계속 유효하다는 가정 | OSIV(B-5)와 겹치면 커넥션 고갈이 더 빨리 옴 | 풀 크기·`maxLifetime` 점검 |

→ 공통 원리: 프레임워크 기본값은 "대부분의 경우" 기준이고, 우리 맥락을 모릅니다. 증상이 조용한 항목(B-6, B-9, B-10, B-12)일수록 기본값을 명시적으로 설정하고 테스트로 고정해 둡니다.

## 빠른 진단 — 지금 내 프로젝트 점검

```bash
# 1) EAGER 연관(명시하지 않은 @ManyToOne/@OneToOne 포함) 찾기
grep -rn -E "@(ManyToOne|OneToOne)(\(|$)" src/main/java | grep -v "LAZY"

# 2) open-in-view를 명시했는지
grep -rn "open-in-view" src/main/resources

# 3) ORDINAL 위험: @Enumerated 없이 쓰인 enum 필드 후보와 STRING 명시 여부
grep -rn "@Enumerated" src/main/java | grep -v "STRING"

# 4) @ManyToOne에 cascade
grep -rn -A1 "@ManyToOne" src/main/java | grep "cascade"

# 5) 벌크 쿼리에 clearAutomatically 누락
grep -rn "@Modifying" src/main/java | grep -v "clearAutomatically"
```

## 원본 출처

- 교재·실습: [[java-study-ch07]] 7.5·7.6·7.8, [[guide-java-querydsl-deep-dive]] 2·7절, [[java-study-ch04]] 4.5, [[guide-java-practice-spring-library]], [[guide-java-practice-library-merge]], [[guide-java-practice-library-book-search]], [[guide-java-practice-layered-quotation]]
- Hibernate 7.4 소개서 (N+1, 배치·서브셀렉트 페치, 연관 기본 fetch, 소유 측, equals/hashCode, 영속성 컨텍스트, 낙관적 락, SQL 로그, 통계): [Hibernate ORM 7.4 Introduction](https://docs.hibernate.org/orm/7.4/introduction/html_single/Hibernate_Introduction.html)
- Hibernate 7.4 사용자 가이드 (bag, 양방향 헬퍼 메서드, join fetch 중복 제거, limit과 fetch join, 벌크 UPDATE/DELETE, `fail_on_pagination_over_collection_fetch`): [Hibernate ORM 7.4 User Guide](https://docs.hibernate.org/orm/7.4/userguide/html_single/Hibernate_User_Guide.html)
- Hibernate 7.4 새 기능 (Limits and Fetch Joins): [What's New in 7.4](https://docs.hibernate.org/orm/7.4/whats-new/whats-new.html)
- Hibernate 소스 (예외·로그 메시지 원문): [hibernate-orm 7.4 — QueryLogging, MultipleBagFetchException, AbstractLazyInitializer, AbstractPersistentCollection, StaleObjectStateException, SessionMetricsLogger](https://github.com/hibernate/hibernate-orm/tree/7.4/hibernate-core/src/main/java/org/hibernate)
- Jakarta Persistence 3.2 (fetch 기본값, `@Enumerated` 기본값, 양방향 규칙, cascade REMOVE·orphanRemoval, 벌크 연산): [jakartaee/persistence 3.2 API·명세](https://github.com/jakartaee/persistence/tree/3.2.1-TCK-RELEASE)
- Spring Boot (OSIV 기본값·경고, Hibernate 버전): [Spring Boot SQL Databases — Open EntityManager in View](https://docs.spring.io/spring-boot/reference/data/sql.html), [spring-boot `JpaBaseConfiguration`](https://github.com/spring-projects/spring-boot/blob/4.1.x/module/spring-boot-jpa/src/main/java/org/springframework/boot/jpa/autoconfigure/JpaBaseConfiguration.java), [spring-boot-dependencies 4.1.x](https://github.com/spring-projects/spring-boot/blob/4.1.x/platform/spring-boot-dependencies/build.gradle)
- Spring Framework (자기 호출, 가시성, 롤백 규칙, `rollbackOn`, readOnly): [Using @Transactional](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html), [Understanding AOP Proxies](https://docs.spring.io/spring-framework/reference/core/aop/proxying.html), [`HibernateJpaDialect` 소스](https://github.com/spring-projects/spring-framework/blob/main/spring-orm/src/main/java/org/springframework/orm/jpa/vendor/HibernateJpaDialect.java), [`@Retryable` 소스](https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/resilience/annotation/Retryable.java)
- Spring Data JPA (`@Modifying`, `@EntityGraph`, `save()` 새 엔티티 판정): [Query Methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html), [Persisting Entities](https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html)

## 관련 페이지

- [[java-study-ch07]] — 데이터 접근과 SQL, N+1·fetch join·페이징의 교재 본문
- [[java-study-ch04]] — 프록시 패턴, `@Transactional`이 프록시로 동작하는 배경
- [[concept-transactional-rollback-policy]] — B-10 롤백 정책 상세
- [[concept-jpa-enum-mapping]] — B-12 enum 매핑 상세
- [[concept-spring-core]] — B-9 self-invocation 함정
- [[concept-id-reference-vs-object-reference]] — 연관을 객체로 둘지 ID로 둘지, N+1과의 관계
- [[entity-querydsl]] — Querydsl의 fetch join·프로젝션
- [[guide-java-practice-spring-library]] — OSIV off·변경 감지·readOnly·LazyInitializationException이 나오는 실습
- [[guide-java-practice-library-merge]] — `@EntityGraph`로 N+1을 막는 실습
