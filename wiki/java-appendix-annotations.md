---
title: "부록 A. Spring·JPA 애너테이션 모음"
type: synthesis
tags: [java, spring, spring-boot, jpa, hibernate, junit, lombok, annotation, appendix]
sources:
  - wiki/java-study-ch04.md
  - wiki/java-study-ch05.md
  - wiki/java-study-ch06.md
  - wiki/java-study-ch07.md
  - wiki/java-study-ch09.md
  - wiki/guide-java-practice-spring-library.md
  - wiki/guide-java-practice-library-merge.md
  - wiki/guide-java-practice-library-book-search.md
  - wiki/guide-java-practice-layered-quotation.md
  - wiki/guide-java-practice-core.md
  - wiki/concept-jpa-enum-mapping.md
  - wiki/concept-transactional-rollback-policy.md
external:
  - https://docs.spring.io/spring-framework/reference/core/beans/classpath-scanning.html
  - https://docs.spring.io/spring-framework/reference/core/beans/java/basic-concepts.html
  - https://docs.spring.io/spring-framework/reference/core/beans/java/bean-annotation.html
  - https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/autowired-primary.html
  - https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/autowired-qualifiers.html
  - https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/value-annotations.html
  - https://docs.spring.io/spring-framework/reference/core/beans/environment.html
  - https://docs.spring.io/spring-boot/reference/features/external-config.html
  - https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/requestparam.html
  - https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-validation.html
  - https://docs.spring.io/spring-framework/reference/core/validation/beanvalidation.html
  - https://docs.hibernate.org/orm/7.0/introduction/html_single/Hibernate_Introduction.html
  - https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html
  - https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html
  - https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html
  - https://docs.spring.io/spring-framework/reference/integration/scheduling.html
  - https://docs.spring.io/spring-framework/reference/integration/cache/annotations.html
  - https://docs.hibernate.org/validator/9.0/reference/en-US/html_single/
  - https://jakarta.ee/specifications/bean-validation/3.1/jakarta-validation-spec-3.1
  - https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html
  - https://docs.spring.io/spring-framework/reference/testing/annotations/integration-spring/annotation-mockitobean.html
  - https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide
  - https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.4-Release-Notes
  - https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html
  - https://docs.spring.io/spring-boot/maven-plugin/using.html
  - https://docs.spring.io/spring-boot/gradle-plugin/reacting.html
  - https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-6.1-Release-Notes
  - https://docs.spring.io/spring-boot/appendix/dependency-versions/coordinates.html
  - https://docs.junit.org/current/user-guide/
  - https://projectlombok.org/features/Data
  - https://projectlombok.org/features/Builder
  - https://projectlombok.org/features/log
created: 2026-12-04
updated: 2026-12-04
description: Java·Spring 교재에 나오는 Spring·JPA·테스트·Lombok 애너테이션을 용도별 표로 모아 한 줄 설명, 자주 하는 실수, 교재 위치를 함께 보여 주는 빠른 참조 부록입니다.
---

# 부록 A. Spring·JPA 애너테이션 모음

**이 부록을 쓰는 법** — 코드를 읽다가 모르는 애너테이션을 만났을 때, 또는 "이 상황엔 뭘 붙이더라"가 떠오르지 않을 때 펼쳐 봅니다. 용도별 표에서 한 줄 설명과 자주 하는 실수를 먼저 확인하고, 자세한 설명은 "교재 위치" 열의 장·절로 넘어갑니다. 교재에 설명이 없는 항목은 공식 문서로 확인해 새로 적었으며, 출처는 맨 아래 원본 출처에 모았습니다.

| 기준 버전 | 내용 |
|----------|------|
| 언어·프레임워크 | Java 21 · Spring Boot 4.x (Spring Framework 7) · Hibernate 7 · Jakarta Persistence 3.2 · Jakarta Validation 3.1 |
| 테스트 | Spring Boot 4.x가 관리하는 JUnit은 6.x(JUnit Jupiter)입니다. 이 부록에 나오는 Jupiter 애너테이션(`org.junit.jupiter.api.*`)은 JUnit 5와 쓰는 법이 같습니다 |
| 패키지 | 모든 JPA·검증·생명주기 애너테이션은 `jakarta.*` 패키지입니다. `javax.*` 예제는 Boot 2.x 이하 자료입니다 |

"교재 위치"의 `—`는 교재 본문에 설명이 없어 공식 문서로 새로 쓴 항목이라는 뜻입니다.

---

## 1. Bean 등록·주입

| 애너테이션 | 한 줄 설명 | 자주 하는 실수 | 교재 위치 |
|-----------|-----------|---------------|----------|
| `@Component` | 컴포넌트 스캔으로 찾아 Bean으로 등록하는 일반 표식 | Bean은 기본 싱글톤이라 가변 필드를 두면 동시성 문제가 생김 | [[java-study-ch06]] 6.0 §3, [[java-study-ch04]] 4.3 실무 연결 포인트 |
| `@Service` · `@Repository` · `@Controller` | `@Component`의 특수화(서비스·영속·표현 계층). 기능은 같고 역할을 드러냄. `@Repository`는 영속 예외를 Spring 예외로 자동 변환하는 표식이기도 함 | 계층과 다른 애너테이션을 붙여 역할이 흐려짐 | [[java-study-ch06]] 6.0 §3 |
| `@Configuration` + `@Bean` | `@Bean` 메서드의 반환값을 Bean으로 등록. 외부 라이브러리 객체처럼 클래스에 애너테이션을 붙일 수 없을 때 사용 | `@Configuration` 없는 클래스(또는 `proxyBeanMethods = false`)에서 `@Bean` 메서드끼리 직접 호출하면 매번 새 객체가 만들어짐 → 의존성은 메서드 파라미터로 받기 | — |
| `@Qualifier("이름")` | 같은 타입 Bean이 여럿일 때 주입 지점에서 하나를 지목 | 생략하면 필드·파라미터 이름이 Bean 이름과 같은 후보를 고르는데, 6.1부터 이 매칭은 `-parameters` 컴파일 옵션이 있어야 동작 | — |
| `@Primary` | 후보가 여럿일 때 기본으로 고를 Bean 지정. 6.2부터는 반대로 "후순위"를 지정하는 `@Fallback`도 있음 | 같은 타입 두 Bean에 모두 `@Primary`를 붙이면 다시 모호해져 주입이 실패 | — |
| `@Value("${키:기본값}")` | 프로퍼티 값 하나를 주입. `:` 뒤가 기본값, `#{...}`는 SpEL | Boot에서는 키가 없고 기본값도 없으면 기동이 실패함. 값이 여러 개로 묶이면 `@ConfigurationProperties`가 나음 | — |
| `@ConfigurationProperties(prefix)` | `prefix.*` 프로퍼티 묶음을 타입 있는 객체(record 권장)에 바인딩 | `@EnableConfigurationProperties(X.class)` 또는 `@ConfigurationPropertiesScan` 없이 클래스만 만들면 Bean이 안 생김. record는 생성자가 하나면 `@ConstructorBinding` 불필요 | [[guide-java-practice-library-book-search]] §2 |
| `@Profile("dev")` | 해당 프로파일이 활성일 때만 Bean·설정 클래스를 등록. `!`·`&`·`\|` 식 지원 | `&`와 `\|`를 괄호 없이 섞으면 잘못된 식. 아무 프로파일도 켜지 않으면 `default` 프로파일만 활성 | — (프로파일 실행: [[guide-java-practice-spring-library]] §2·§9) |
| `@PostConstruct` | 의존성 주입이 끝난 직후 한 번 실행할 초기화 메서드 표시 (`jakarta.annotation.PostConstruct`) | `javax.annotation` import는 Boot 3 이상에서 컴파일되지 않음 | [[java-study-ch04]] 4.3 After |

`@Configuration`의 "full 모드"와 "lite 모드" 차이는 아래 코드 하나로 기억하면 됩니다.

```java
@Configuration // full 모드: dataSource() 호출이 컨테이너를 거쳐 같은 싱글톤을 돌려줌
public class AppConfig {
    @Bean DataSource dataSource() { return new HikariDataSource(); }
    @Bean JdbcTemplate jdbcTemplate() { return new JdbcTemplate(dataSource()); }
}
// @Component나 @Configuration(proxyBeanMethods = false)에 같은 코드를 쓰면 lite 모드 →
// dataSource()가 평범한 메서드 호출이 되어 DataSource가 하나 더 생깁니다.
// lite 모드에서는 jdbcTemplate(DataSource dataSource)처럼 파라미터로 받습니다.
```

---

## 2. 웹 (Spring MVC)

| 애너테이션 | 한 줄 설명 | 자주 하는 실수 | 교재 위치 |
|-----------|-----------|---------------|----------|
| `@RestController` | `@Controller` + `@ResponseBody`. 반환값을 뷰 이름이 아니라 응답 본문(JSON)으로 씀 | `@Controller`만 붙이고 객체를 반환하면 뷰를 찾다가 실패 | [[guide-java-practice-spring-library]] §8 |
| `@RequestMapping` · `@GetMapping` · `@PostMapping` · `@PutMapping` · `@PatchMapping` · `@DeleteMapping` | URL·HTTP 메서드를 핸들러 메서드에 연결. 클래스의 `@RequestMapping`은 공통 경로 | 클래스·메서드 경로를 중복해 `/api/books/api/books`가 됨 | [[guide-java-practice-spring-library]] §8 |
| `@PathVariable` | 경로 조각 `/books/{id}`를 파라미터로 받음 | 이름을 생략하면 파라미터 이름으로 매칭하는데, 6.1부터 `-parameters` 컴파일 옵션이 필요(Boot의 Maven parent·Gradle 플러그인은 기본으로 켬) | [[guide-java-practice-spring-library]] §8 |
| `@RequestParam` | 쿼리 문자열 `?query=`·폼 값을 받음. 기본은 필수 | 선택 값인데 `required = false`·`Optional`·`defaultValue`를 안 줘서 400. `required = false`에 `int` 같은 기본형을 쓰면 값이 없을 때 넣을 수 없음 | [[guide-java-practice-library-book-search]] §2 |
| `@RequestBody` | 요청 본문(JSON)을 객체로 역직렬화 | GET 요청에 본문을 기대함. 검증하려면 `@Valid`를 같이 붙여야 함 | [[guide-java-practice-spring-library]] §8 |
| `@Valid` (`jakarta.validation`) | `@RequestBody` 객체의 필드 제약을 검사. 중첩 객체로 검증을 전파 | 실패 시 예외는 `MethodArgumentNotValidException` — 전역 핸들러에서 400으로 바꿔야 응답이 깔끔함 | [[guide-java-practice-spring-library]] §8 |
| `@Validated` (Spring) | 검증 그룹 지정, 또는 클래스에 붙여 서비스 메서드 파라미터·반환값을 AOP로 검증 | 컨트롤러 클래스에 붙이면 6.1의 MVC 내장 메서드 검증 대신 AOP 검증이 적용됨 → 공식 문서는 컨트롤러에서는 떼라고 안내 | — |
| `@ExceptionHandler(X.class)` | 지정 예외를 잡아 응답으로 바꾸는 메서드 표시 | 컨트롤러 안에 두면 그 컨트롤러에만 적용됨 | [[java-study-ch05]] 5.2, [[guide-java-practice-spring-library]] §8 |
| `@RestControllerAdvice` | 모든 컨트롤러의 `@ExceptionHandler`를 한곳에 모으는 전역 핸들러 (`@ControllerAdvice` + `@ResponseBody`) | 예외별 핸들러가 없으면 기본 오류 응답(500)이 나감 | [[guide-java-practice-spring-library]] §8 |

컨트롤러에서 검증 예외가 두 종류로 갈리는 지점도 알아 두면 좋습니다.

| 선언 형태 | 적용되는 검증 | 실패 예외 |
|----------|-------------|----------|
| `@Valid @RequestBody BookRequest req` | 객체 하나를 개별 검증 | `MethodArgumentNotValidException` |
| `@RequestParam @Min(1) int page`처럼 파라미터에 제약을 직접 붙임 | 메서드 검증(6.1 MVC 내장) | `HandlerMethodValidationException` |

---

## 3. JPA 매핑 (Jakarta Persistence · Hibernate)

| 애너테이션 | 한 줄 설명 | 자주 하는 실수 | 교재 위치 |
|-----------|-----------|---------------|----------|
| `@Entity` | 테이블과 매핑되는 영속 클래스 표시 | 인자 없는 생성자가 없음(JPA 규칙상 `public` 또는 `protected`). Lombok `@Data`를 붙임(→ 8절) | [[guide-java-practice-spring-library]] §4, [[guide-java-querydsl-deep-dive]] 1절 |
| `@Table(name, uniqueConstraints)` | 매핑할 테이블 이름·유니크 제약 지정 | 예약어 테이블명(`order`, `user`)을 그대로 써서 DDL 실패 | [[guide-java-querydsl-deep-dive]] 1절 |
| `@Id` | 기본 키 필드 | — | [[guide-java-practice-spring-library]] §4 |
| `@GeneratedValue(strategy)` | 키 생성 전략. 생략하면 `AUTO`(Hibernate가 식별자 타입·DB 기능을 보고 선택) | MySQL 자동 증가 컬럼을 기대하면서 전략을 안 적음 → `IDENTITY`를 명시 | [[guide-java-practice-spring-library]] §4 |
| `@Column(name, nullable, length, unique)` | 컬럼 이름·제약 지정 | `nullable = false`는 스키마 생성에만 영향, 저장 전에 검사하지 않음. 문자열 기본 길이는 `VARCHAR(255)` ([[concept-varchar-length-prefix]]) | — |
| `@Enumerated(EnumType.STRING)` | enum을 이름 문자열로 저장 | 생략하면 기본값 `ORDINAL`(순서 번호) → 상수 순서를 바꾸면 기존 데이터 뜻이 뒤바뀜 | [[concept-jpa-enum-mapping]], [[guide-java-practice-spring-library]] §4 |
| `@ManyToOne(fetch = LAZY)` + `@JoinColumn(name)` | N:1 연관. FK를 가진 쪽(연관관계의 주인)이며 `@JoinColumn`으로 FK 컬럼 지정 | `@ManyToOne` 기본 fetch는 `EAGER` → 거의 항상 `LAZY`를 명시 | [[guide-java-practice-spring-library]] §4, [[guide-java-querydsl-deep-dive]] 1절 |
| `@OneToMany(mappedBy = "필드")` | 1:N 연관의 반대편(주인이 아닌 쪽). 기본 fetch는 `LAZY` | `mappedBy`를 빼면 별도 조인 테이블이 생김. 주인 아닌 쪽 컬렉션만 바꾸면 FK가 갱신되지 않음 — 주인(`@ManyToOne` 쪽)을 바꿔야 함 | — ([[concept-aggregate-boundary]]) |
| `@Embeddable` / `@Embedded` | 여러 컬럼을 묶는 값 객체(주소·금액)를 정의/사용 | 값 객체에 `@Entity`를 붙임 — 값 객체는 `@Embeddable` | — |
| `@MappedSuperclass` | 공통 매핑 필드(`createdAt` 등)를 물려주는 부모 클래스. 자체 테이블 없음 | 부모로 조회·연관을 걸려고 함 — 엔티티가 아니라서 불가 | — |
| `@Version` | 낙관적 락용 버전 필드. UPDATE·DELETE의 WHERE에 버전 검사가 붙음 | 버전 불일치 시 `OptimisticLockException` — 재시도·안내 처리를 빼먹음 | — (도전 과제: [[guide-java-practice-spring-library]] 도전 과제 5) |

연관관계 기본 fetch는 외워 둘 가치가 있습니다.

| 연관 | JPA 기본 fetch | 실무 권장 |
|------|--------------|----------|
| `@ManyToOne` · `@OneToOne` | `EAGER` | `LAZY` 명시, 필요할 때만 `@EntityGraph`·fetch join |
| `@OneToMany` · `@ManyToMany` | `LAZY` | 기본값 유지 |

---

## 4. 조회 (Spring Data JPA · Querydsl)

| 애너테이션 | 한 줄 설명 | 자주 하는 실수 | 교재 위치 |
|-----------|-----------|---------------|----------|
| `@Query("JPQL")` | 리포지토리 메서드에 쿼리를 직접 지정. `nativeQuery = true`(또는 `@NativeQuery`)면 SQL | UPDATE·DELETE 쿼리에 `@Modifying`을 안 붙임. 조건이 화면 입력마다 바뀌면 Querydsl이 나음 | [[java-study-ch07]] 7.7 |
| `@Param("이름")` | `:이름` 바인딩 파라미터에 이름 부여 | `-parameters`로 컴파일하면 생략 가능. 빌드 설정을 바꿔 옵션이 빠지면 바인딩 실패 | — |
| `@EntityGraph(attributePaths = "book")` | 이 메서드에 한해 연관을 조인으로 함께 읽음 — N+1 방지 | 엔티티의 `fetch = LAZY`를 `EAGER`로 바꿔 해결하려 함(모든 조회에 영향) | [[guide-java-practice-library-merge]] §2 |
| `@QueryProjection` | DTO 생성자에 붙여 Q타입 생성자(`new QMemberDto(...)`)를 만들어 타입 안전한 DTO 조회 | DTO가 Querydsl에 의존하게 됨. APT 설정이 빠지면 Q타입이 생성되지 않음 | [[guide-java-querydsl-deep-dive]] 3절 §5, 1절 |

---

## 5. 트랜잭션·AOP·비동기·캐시

| 애너테이션 | 한 줄 설명 | 자주 하는 실수 | 교재 위치 |
|-----------|-----------|---------------|----------|
| `@Transactional` | 메서드를 트랜잭션으로 감쌈(프록시 기반) | 같은 클래스 안의 자기 호출에는 적용되지 않음. `private` 메서드는 대상이 아님(6.0부터 클래스 프록시는 `protected`·package-private까지 지원) | [[java-study-ch06]] 6.0 §5, [[java-study-ch04]] 4.5 주의할 점 |
| `@Transactional(readOnly = true)` | 읽기 전용 트랜잭션. 클래스에 붙이고 쓰기 메서드에만 `@Transactional`을 다시 붙이는 관례 | 쓰기 메서드에 다시 붙이는 것을 빼먹음 | [[guide-java-practice-spring-library]] §7 |
| `@Transactional(rollbackFor = X.class)` | 롤백 대상 예외 추가. 기본은 `RuntimeException`·`Error`만 롤백, 체크 예외는 커밋 | 체크 예외를 던졌는데 롤백될 거라 기대함 | [[concept-transactional-rollback-policy]] |
| `@Transactional(propagation = ...)` | 기존 트랜잭션 참여 방식. 기본 `REQUIRED`(있으면 참여, 없으면 생성), `REQUIRES_NEW`는 기존 것을 보류하고 새로 시작 | 이력 저장을 `REQUIRES_NEW`로 분리하면서 같은 클래스에서 호출해 프록시를 안 거침 | — |
| `@Aspect` + `@Around("포인트컷")` | 공통 관심사(어드바이스)와 적용 위치(포인트컷)를 정의 | Boot 4에서 스타터 이름이 `spring-boot-starter-aspectj`로 바뀜(구 `-aop`는 4.x 릴리스가 없음). 포인트컷 패키지 오타 | [[java-study-ch04]] 4.5 After |
| `@EventListener` | `ApplicationEventPublisher`로 발행된 이벤트를 받는 메서드 | 기본은 동기 실행 — `publishEvent()`가 모든 리스너가 끝날 때까지 기다리고, 리스너는 발행자의 트랜잭션 안에서 실행됨. 비동기로 바꾸려면 `@Async`를 함께 붙임 | [[java-study-ch04]] 4.4 |
| `@TransactionalEventListener` | 트랜잭션 단계에 맞춰 이벤트 처리. 기본 phase는 `AFTER_COMMIT` | 진행 중인 트랜잭션이 없으면 리스너가 아예 호출되지 않음(`fallbackExecution = true`로 변경 가능) | — ([[concept-domain-event-eventual-consistency]]) |
| `@Async` | 메서드를 별도 스레드에서 실행. 반환형은 `void` 또는 `Future`/`CompletableFuture` | `@EnableAsync` 누락, 같은 클래스 안 자기 호출(프록시 우회) | [[java-study-ch04]] 4.5 실무 연결 포인트 |
| `@Scheduled(fixedDelay / fixedRate / cron)` | 주기 실행. `fixedDelay`는 이전 실행 종료부터, `fixedRate`는 시작 간격으로 측정. 시간 단위 기본은 밀리초 | `@EnableScheduling` 누락. Spring cron은 **초부터 시작하는 6필드**(`0 0 9 * * MON-FRI`) — 리눅스 crontab 5필드를 그대로 붙여 넣음 | — |
| `@Cacheable("이름")` | 결과를 캐시에 저장하고 같은 키면 메서드를 건너뜀. 키 기본값은 파라미터(하나면 그 값, 여럿이면 `SimpleKey`) | `@EnableCaching` 누락, 자기 호출(프록시 우회). 지우기는 `@CacheEvict` | — (도전 과제: [[guide-java-practice-library-book-search]] 도전 과제 5) |

`@Transactional`·`@Async`·`@Cacheable`은 모두 **프록시를 거친 외부 호출에만** 적용됩니다. 셋 다 "같은 클래스 안에서 부르면 조용히 무시된다"는 함정을 공유합니다.

---

## 6. 검증 (Jakarta Validation 3.1)

| 제약 | 검사 내용 | 자주 하는 실수 | 교재 위치 |
|------|----------|---------------|----------|
| `@NotNull` | `null`이 아님 | 빈 문자열 `""`은 통과 | [[guide-java-practice-layered-quotation]] 요구사항·업무 규칙 |
| `@NotEmpty` | `null`도 빈 값도 아님 (문자열·컬렉션·맵·배열) | 공백만 있는 `"  "`은 통과 | — |
| `@NotBlank` | 문자열이 `null`이 아니고 공백을 뺀 길이가 1 이상 | 문자열 외 타입에 붙임 | [[guide-java-practice-layered-quotation]] 요구사항·업무 규칙 |
| `@Size(min, max)` | 길이·크기가 범위 안(양 끝 포함) | `null`은 통과 — 필수면 `@NotNull`/`@NotBlank`와 함께 | — |
| `@Min` · `@Max` | 숫자가 값 이상/이하 | — | [[guide-java-practice-layered-quotation]] 요구사항·업무 규칙 |
| `@Positive` · `@PositiveOrZero` | 양수 / 0 이상 | `@Positive`에서 0은 실패 | [[guide-java-practice-layered-quotation]] 요구사항·업무 규칙 |
| `@Email` · `@Pattern(regexp)` | 이메일 형식 / 정규식 일치 | `null`은 통과(사양이 null 검사를 별도 제약에 맡김) | — |
| `@Past` · `@Future` (+ `OrPresent`) | 날짜·시각이 과거/미래 | — | — |

제약은 DTO 필드에 붙이고, 컨트롤러 파라미터의 `@Valid`가 검사를 실행합니다(2절). 엔티티 생성자에서도 같은 규칙을 지키게 하는 이중 방어는 [[guide-java-practice-layered-quotation]]의 R1~R4 표를 참고합니다.

---

## 7. 테스트 (Spring Boot Test · JUnit · Mockito)

교재의 유일한 정리 표인 [[java-study-ch09]] 9.1을 출발점으로, Boot 4에서 바뀐 패키지·모듈을 함께 적었습니다.

| 애너테이션 | 한 줄 설명 | 자주 하는 실수 (Boot 4 기준) | 교재 위치 |
|-----------|-----------|---------------|----------|
| `@SpringBootTest` | 애플리케이션 컨텍스트 전체를 띄우는 통합 테스트 | Boot 4부터는 MockMvc를 자동으로 주지 않음 → `@AutoConfigureMockMvc` 필요 | [[java-study-ch09]] 9.1 §3, [[guide-java-practice-spring-library]] §10 |
| `@AutoConfigureMockMvc` | `@SpringBootTest`에서도 `MockMvc`를 주입받게 함. `addFilters = false`로 보안 필터 끔 | Boot 4 패키지는 `org.springframework.boot.webmvc.test.autoconfigure` | [[java-study-ch09]] 9.1, [[guide-java-practice-spring-library]] §10 |
| `@WebMvcTest(X.class)` | 웹 계층 슬라이스. `@Controller`·`@ControllerAdvice`·`Filter`·`WebMvcConfigurer` 등만 스캔 | 일반 `@Component`·`@Service`는 안 뜸 → `@MockitoBean`으로 대체. Boot 4 모듈·스타터는 `spring-boot-webmvc-test` / `spring-boot-starter-webmvc-test` | [[java-study-ch09]] 9.1 §3 |
| `@DataJpaTest` | JPA 슬라이스. `@Entity`·리포지토리만 구성, 기본으로 각 테스트 끝에 롤백 | 임베디드 DB가 클래스패스에 있으면 그것으로 바꿔 띄움. Boot 4 패키지는 `org.springframework.boot.data.jpa.test.autoconfigure` | [[java-study-ch09]] 9.1 §3 |
| `@RestClientTest` | `RestClient.Builder`·JSON 변환기와 `MockRestServiceServer`만 띄우는 슬라이스 | Boot 3 import(`...test.autoconfigure.web.client`)를 그대로 씀. Boot 4 모듈은 `spring-boot-restclient-test` | [[guide-java-practice-library-book-search]] §3 |
| `@MockitoBean` | 컨텍스트의 Bean을 Mockito 목으로 교체(없으면 생성). 패키지 `org.springframework.test.context.bean.override.mockito` | Boot 4에서 `@MockBean`·`@SpyBean`은 제거됨 → `@MockitoBean`·`@MockitoSpyBean`. 테스트 클래스에 선언하며 `@Configuration` 클래스 필드에는 못 씀 | [[java-study-ch09]] 9.1 실무 조합 |
| `@Test` | 테스트 메서드 표시 (`org.junit.jupiter.api.Test`) | JUnit 4의 `org.junit.Test`를 import함 | [[java-study-ch09]] 9.2 §4 |
| `@DisplayName("문장")` | 테스트 결과에 보일 사람이 읽는 이름 | — | [[java-study-ch09]] 9.2 §4 |
| `@BeforeEach` | 각 테스트 직전에 실행할 준비 메서드 | JUnit 4의 `@Before`와 혼동 | [[guide-java-practice-core]] 실행·테스트, [[guide-java-practice-spring-library]] §10 |
| `@ParameterizedTest` + `@ValueSource`·`@CsvSource` | 같은 테스트를 입력값 여러 개로 반복 | `@Test`를 함께 붙이지 않음 — `@ParameterizedTest`가 테스트 표시를 겸함 | — |
| `@ExtendWith(MockitoExtension.class)` | JUnit에 Mockito 확장 등록 — Spring 없이 목 주입 | 이걸 빼면 `@Mock` 필드가 `null` | [[java-study-ch09]] 9.1 실무 조합 |
| `@Mock` / `@InjectMocks` | 가짜 협력 객체 생성 / 그 목들을 생성자로 넣은 테스트 대상 생성 | Spring 컨텍스트 테스트에서 `@Mock`을 씀 → 컨텍스트 Bean 교체는 `@MockitoBean` | [[java-study-ch09]] 9.1 실무 조합 |

---

## 8. Lombok

| 애너테이션 | 한 줄 설명 | 자주 하는 실수 | 교재 위치 |
|-----------|-----------|---------------|----------|
| `@Getter` | 모든 필드의 getter 생성 | 엔티티에 `@Setter`까지 붙여 아무 데서나 상태를 바꾸게 둠 — 변경은 의도가 드러나는 메서드로 | — |
| `@RequiredArgsConstructor` | `final` 필드를 받는 생성자 생성 → 생성자 주입이 한 줄로 끝남 | 필드에 `final`을 빼먹어 주입 대상에서 빠짐 | [[guide-java-querydsl-deep-dive]] 6절 |
| `@Builder` | 빌더 생성. 클래스에 붙이면 package-private 전체 인자 생성자가 함께 생김 | `@NoArgsConstructor`와 클래스 단위 `@Builder`를 같이 쓰면 전체 인자 생성자가 안 생겨 충돌 → 엔티티는 생성자에 `@Builder`. 필드 초기값은 `@Builder.Default` 없이는 무시됨 | — |
| `@Slf4j` | `private static final org.slf4j.Logger log` 필드 생성 | 로그에 비밀값(토큰·키)을 그대로 남김 | — |
| `@Data` | `@Getter`·`@Setter`·`@ToString`·`@EqualsAndHashCode`·`@RequiredArgsConstructor` 묶음 | **엔티티에 쓰지 말 것** — 모든 필드로 `equals`/`hashCode`/`toString`을 만들어 양방향 연관에서 무한 재귀, 지연 로딩 강제 초기화, 컬렉션 안 해시 불일치가 생김. DTO는 `record`가 더 간단 | — |

Lombok은 애너테이션 프로세서라 IDE 설정과 빌드 설정이 모두 필요합니다. IntelliJ 설정은 [[java-study-ch06]] 6.1 §2·§8, Maven `annotationProcessorPaths`와 Querydsl APT를 함께 쓸 때의 함정은 [[guide-java-querydsl-deep-dive]] 1절을 봅니다.

---

## 9. 헷갈리는 짝

| 짝 | 차이 | 고르는 기준 |
|----|------|-----------|
| `@Component` vs `@Bean` | `@Component`는 **클래스**에 붙여 스캔으로 등록, `@Bean`은 `@Configuration` 안 **메서드**의 반환값을 등록 | 내가 만든 클래스 → `@Component` 계열. 외부 라이브러리 객체·조립 로직이 필요한 객체 → `@Bean` |
| `@Controller` vs `@RestController` | `@RestController` = `@Controller` + `@ResponseBody` | JSON API → `@RestController`. 템플릿(뷰) 반환 → `@Controller` |
| `@Valid` vs `@Validated` | `@Valid`는 Jakarta 표준(중첩 검증 전파), `@Validated`는 Spring 확장(검증 그룹, 클래스 단위 메서드 검증) | 요청 본문 검증 → `@Valid`. 그룹 지정·서비스 메서드 검증 → `@Validated`(컨트롤러 클래스에는 붙이지 않기) |
| `@MockBean` → `@MockitoBean` | `@MockBean`(Boot)은 Boot 3.4에서 지원 중단, Boot 4에서 제거. 후속은 Spring Framework의 `@MockitoBean` | Boot 4 코드는 `@MockitoBean`·`@MockitoSpyBean`만 |
| `@Mock` vs `@MockitoBean` | `@Mock`은 순수 Mockito 객체(컨텍스트 없음), `@MockitoBean`은 Spring 컨텍스트의 Bean을 교체 | 단위 테스트 → `@Mock` + `@InjectMocks`. 슬라이스·통합 테스트 → `@MockitoBean` |
| `@EventListener` vs `@TransactionalEventListener` | 전자는 발행 즉시 동기 실행, 후자는 기본적으로 커밋 성공 뒤 실행 | 커밋된 사실에만 반응해야 하는 후속 처리(메일·알림) → `@TransactionalEventListener` |
| `@Primary` vs `@Qualifier` | `@Primary`는 **공급 쪽**에서 기본 후보 지정, `@Qualifier`는 **주입 쪽**에서 특정 Bean 지목 | 대부분 하나를 쓰고 가끔 다른 것 → `@Primary` + 필요한 곳만 `@Qualifier` |
| `@Value` vs `@ConfigurationProperties` | 값 하나 주입 vs 접두사 묶음을 타입 있는 객체로 바인딩 | 설정이 두 개 이상 묶이면 `@ConfigurationProperties` record |
| `@SpringBootTest` vs 슬라이스(`@WebMvcTest`·`@DataJpaTest`) | 전체 컨텍스트 vs 한 계층만 | 실패 원인을 좁히려면 슬라이스, 설정·보안·전체 흐름 확인은 `@SpringBootTest` |
| `fixedDelay` vs `fixedRate` | 이전 실행 **종료**부터 vs 이전 실행 **시작**부터 간격 측정 | 실행 시간이 들쭉날쭉한 작업 → `fixedDelay` |

---

## 원본 출처

- 교재: `wiki/java-study-ch04.md`(4.3·4.4·4.5), `wiki/java-study-ch05.md`(5.2), `wiki/java-study-ch06.md`(6.0·6.1), `wiki/java-study-ch07.md`(7.7), `wiki/guide-java-querydsl-deep-dive.md`(1·3·6절), `wiki/java-study-ch09.md`(9.1·9.2)
- 실습: `wiki/guide-java-practice-spring-library.md`, `wiki/guide-java-practice-library-merge.md`, `wiki/guide-java-practice-library-book-search.md`, `wiki/guide-java-practice-layered-quotation.md`, `wiki/guide-java-practice-core.md`
- Bean 등록·주입: [Classpath Scanning and Managed Components](https://docs.spring.io/spring-framework/reference/core/beans/classpath-scanning.html) · [@Bean and @Configuration 기본 개념(lite 모드)](https://docs.spring.io/spring-framework/reference/core/beans/java/basic-concepts.html) · [Using the @Bean Annotation](https://docs.spring.io/spring-framework/reference/core/beans/java/bean-annotation.html) · [@Primary / @Fallback](https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/autowired-primary.html) · [Qualifiers](https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/autowired-qualifiers.html) · [Using @Value](https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/value-annotations.html) · [Environment Abstraction(@Profile)](https://docs.spring.io/spring-framework/reference/core/beans/environment.html) · [Spring Boot Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)
- 웹·검증: [@RequestParam](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/requestparam.html) · [MVC Validation](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-validation.html) · [Java Bean Validation(Spring)](https://docs.spring.io/spring-framework/reference/core/validation/beanvalidation.html) · [Hibernate Validator 9.0 Reference](https://docs.hibernate.org/validator/9.0/reference/en-US/html_single/) · [Jakarta Validation 3.1 사양](https://jakarta.ee/specifications/bean-validation/3.1/jakarta-validation-spec-3.1)
- `-parameters`: [Spring Framework 6.1 Release Notes](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-6.1-Release-Notes) · [Boot Maven 플러그인(starter-parent)](https://docs.spring.io/spring-boot/maven-plugin/using.html) · [Boot Gradle 플러그인](https://docs.spring.io/spring-boot/gradle-plugin/reacting.html)
- 이벤트: [Standard and Custom Events](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html)
- JPA: [Introduction to Hibernate 7.0](https://docs.hibernate.org/orm/7.0/introduction/html_single/Hibernate_Introduction.html)(fetch 기본값, `mappedBy`, enum 기본값, `@Column` 길이·nullable, `@Version`, `@Embeddable`, `@MappedSuperclass`) · [Spring Data JPA Query Methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)(`@Query`, `@Modifying`, `@Param`, `@EntityGraph`)
- 트랜잭션·비동기·캐시: [Using @Transactional](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html) · [Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html) · [Task Execution and Scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html) · [Declarative Annotation-based Caching](https://docs.spring.io/spring-framework/reference/integration/cache/annotations.html)
- 테스트: [Testing Spring Boot Applications](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html) · [@MockitoBean and @MockitoSpyBean](https://docs.spring.io/spring-framework/reference/testing/annotations/integration-spring/annotation-mockitobean.html) · [Spring Boot 3.4 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.4-Release-Notes)(`@MockBean` 지원 중단) · [Spring Boot 4.0 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide)(`@MockBean` 제거, `@SpringBootTest`의 MockMvc, `spring-boot-starter-aspectj`, 테스트 스타터) · [Managed Dependency Coordinates](https://docs.spring.io/spring-boot/appendix/dependency-versions/coordinates.html) · [JUnit User Guide](https://docs.junit.org/current/user-guide/)
- Lombok: [@Data](https://projectlombok.org/features/Data) · [@Builder](https://projectlombok.org/features/Builder) · [@Log(@Slf4j)](https://projectlombok.org/features/log)

## 관련 페이지

- [[java-study-ch06]] — Bean·DI·AOP 프록시 개념의 본문
- [[java-study-ch09]] — 테스트 슬라이스 전략과 실무 조합
- [[java-study-ch07]] — Querydsl·`@Query`·DTO 프로젝션
- [[concept-spring-core]] — IoC·DI·Bean·AOP·MVC 개념 정리
- [[concept-transactional-rollback-policy]] — `@Transactional` 롤백 기본값의 함정
- [[concept-jpa-enum-mapping]] — `@Enumerated` 기본값 `ORDINAL`의 함정
- [[guide-java-practice-spring-library]] — 이 부록의 웹·JPA·트랜잭션 애너테이션을 한 번에 쓰는 실습
