---
title: "부록 C. 자주 쓰는 Java·Spring 라이브러리"
type: synthesis
tags: [java, spring, spring-boot, library, dependency, reference, appendix]
sources:
  - wiki/java-study-ch01.md
  - wiki/java-study-ch05.md
  - wiki/java-study-ch06.md
  - wiki/java-study-ch07.md
  - wiki/java-study-ch08.md
  - wiki/java-study-ch09.md
  - wiki/guide-java-practice-library-book-search.md
  - wiki/guide-java-practice-layered-quotation.md
  - wiki/guide-java-practice-spring-library.md
  - wiki/guide-java-book-study-lab.md
external:
  - https://docs.spring.io/spring-boot/4.1/appendix/dependency-versions/coordinates.html
  - https://docs.spring.io/spring-boot/appendix/dependency-versions/coordinates.html
  - https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide
  - https://docs.spring.io/spring-framework/reference/integration/rest-clients.html
  - https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/client/RestTemplate.html
  - https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.0
  - https://github.com/OpenFeign/querydsl
created: 2026-12-04
updated: 2026-12-04
description: "분야별로 1순위 라이브러리와 대안, 언제 쓰고 언제 피하는지, Spring Boot 4 기준 Gradle 의존성 한 줄과 최소 예제를 모은 빠른 참조 부록입니다."
---

# 부록 C. 자주 쓰는 Java·Spring 라이브러리

**이 부록을 쓰는 법**: "이 일에는 무엇을 넣지?"가 떠오를 때 맨 앞 "분야별 한눈에" 표에서 1순위를 고르고, 해당 절에서 의존성 한 줄과 최소 예제를 복사합니다. 교재 본문에서 자세히 다룬 라이브러리는 요약만 두고 해당 장·절로 안내합니다. 버전과 상태(유지보수·폐기 예정)는 **2026-12-04에 공식 문서·공식 저장소·Maven Central로 확인한 값**이며, 시간이 지나면 바뀌므로 도입 전에 각 절의 공식 링크를 한 번 더 확인합니다.

**기준 환경**: Java 21 · Spring Boot 4.1(Spring Framework 7.0) · Gradle(Groovy DSL). 교재 실습은 Maven이 기본이지만, 이 부록은 좌표를 한 줄로 보여 주려고 Gradle 표기를 씁니다. Maven으로 옮길 때는 `group:artifact:version`을 `<groupId>`·`<artifactId>`·`<version>`으로 나눠 적습니다.

**"Boot가 버전 관리"의 뜻**: Spring Boot는 자주 쓰는 라이브러리의 버전을 미리 정해 두고(dependency management), Spring Boot 플러그인을 쓰는 프로젝트에서는 좌표에서 버전을 빼도 그 버전이 들어옵니다. 아래 의존성 줄에 버전이 없으면 Boot 4.1·4.2 두 버전 모두의 관리 목록([공식 표](https://docs.spring.io/spring-boot/4.1/appendix/dependency-versions/coordinates.html))에 있는 라이브러리입니다. 버전이 붙어 있으면 Boot가 관리하지 않으므로 직접 적어야 합니다.

---

## 분야별 한눈에

| 분야 | 1순위 선택 | 대안 | 언제 대안을 고르나 |
|------|-----------|------|------------------|
| HTTP 클라이언트 | `RestClient` (Spring) | `WebClient`, JDK `HttpClient`, OkHttp | 리액티브·스트리밍이면 `WebClient`, Spring 없는 순수 Java면 JDK `HttpClient`, Android·Kotlin 공용 코드면 OkHttp |
| JSON | Jackson 3 (Boot 4 기본) | Gson | Spring 밖의 작은 도구에서 의존성을 최소로 할 때 |
| 객체 매핑 | 직접 작성 (생성자·정적 팩터리) | MapStruct | DTO↔엔티티 변환이 수십 개로 늘어 반복 코드가 부담일 때 |
| 단위 테스트 | JUnit Jupiter + AssertJ | (Hamcrest) | 기존 코드가 Hamcrest로 작성돼 있을 때 |
| 목(mock) | Mockito | 직접 만든 가짜 객체 | 협력 객체가 단순해 가짜 구현이 더 읽기 쉬울 때 |
| 통합 테스트 DB | Testcontainers | H2 인메모리 | Docker가 없거나, SQL 방언 차이가 상관없는 빠른 테스트 |
| 아키텍처 검사 | ArchUnit | (코드 리뷰) | 패키지가 몇 개뿐인 작은 프로젝트 |
| 커넥션 풀 | HikariCP (Boot 기본) | — | 바꿀 일이 거의 없습니다 |
| 스키마 마이그레이션 | Flyway | Liquibase | DB 종류를 가리지 않는 변경 기술(YAML·XML)이나 롤백 기술이 필요할 때 |
| 동적 조회 | Spring Data JPA + Specification | Querydsl(OpenFeign 포크) | 조건 조합·DTO 조회가 많아 타입 안전한 쿼리 코드가 필요할 때 |
| SQL 직접 작성 | MyBatis | Spring `JdbcClient` | 매퍼 XML 없이 SQL 몇 개만 쓸 때 |
| API 문서 | springdoc-openapi | — | — |
| 보일러플레이트 | record (Java 기본) | Lombok | JPA 엔티티처럼 record를 쓸 수 없는 클래스 |
| 범용 유틸 | JDK 표준 API | Apache Commons Lang3, Guava | JDK에 없는 문자열·불변 컬렉션 유틸이 반복해서 필요할 때 |
| 엑셀·워드 | Apache POI | (CSV로 대체) | 서식이 필요 없으면 CSV가 더 단순합니다 |
| 재시도 | Spring Framework 7 `@Retryable` | Resilience4j | 서킷 브레이커·속도 제한·벌크헤드까지 필요할 때 |
| 로컬 캐시 | Caffeine (+ Spring Cache) | — | 여러 서버가 캐시를 공유해야 하면 Redis 같은 외부 캐시 |
| JWT | jjwt | Spring Security OAuth2 Resource Server | 토큰을 직접 발급하지 않고 외부 인가 서버 토큰을 검증만 할 때 |

---

## 1. HTTP 클라이언트

외부 API를 부르는 클라이언트입니다. Spring Framework 7.1 공식 문서는 동기 호출에 `RestClient`, 비동기·스트리밍에 `WebClient`를 권장합니다.

| 이름 | 무엇 | 언제 쓰나 | 쓰지 말 때 | 교재 |
|------|------|----------|-----------|------|
| `RestClient` | Spring의 동기 HTTP 클라이언트(플루언트 API) | Spring MVC 애플리케이션의 일반적인 외부 API 호출 | 수천 개 요청을 동시에 흘려야 하는 리액티브 파이프라인 | [guide-java-practice-library-book-search](guide-java-practice-library-book-search.md) 2·3단계 |
| `WebClient` | Spring의 논블로킹·리액티브 HTTP 클라이언트 | WebFlux 애플리케이션, 응답 스트리밍, 여러 호출을 병렬로 합칠 때 | MVC 앱에서 매번 `.block()`으로 기다릴 거라면 `RestClient`가 단순합니다 | 없음 |
| JDK `HttpClient` | Java 11부터 표준(`java.net.http`)에 든 클라이언트 | Spring이 없는 순수 Java 도구·배치 | Spring 앱에서 직접 쓰기보다 `RestClient`의 하부 엔진(`JdkClientHttpRequestFactory`)으로 쓰는 편이 낫습니다 | 없음 |
| OkHttp | Square의 HTTP 클라이언트(Kotlin 멀티플랫폼) | Android 앱과 공유하는 코드, OkHttp 인터셉터 생태계가 필요할 때 | Spring 서버 앱 — Spring 공식 문서의 `RestClient` 하부 엔진 목록에 OkHttp는 없습니다 | 없음 |
| `RestTemplate` | 옛 템플릿 메서드 방식 동기 클라이언트 | 기존 코드 유지보수만 | 새 코드 전부 | 없음 |

> **`RestTemplate` 상태 (2026-12 확인)**: Spring Framework 7.1 Javadoc에서 `@Deprecated(since = "7.1", forRemoval = true)`이며 "For removal in 8.0"으로 표시돼 있습니다. Spring Boot 4.1은 Framework 7.0.x를 쓰므로 아직 경고가 없지만, Boot 4.2(Framework 7.1)부터 컴파일 경고가 납니다. 공식 문서의 "Migrating to RestClient" 안내를 따라 옮깁니다.

**의존성** — Boot 4부터 HTTP 클라이언트 자동 구성이 웹 스타터에서 분리돼 별도 스타터가 필요합니다(Boot 4.0 마이그레이션 가이드):

```groovy
implementation 'org.springframework.boot:spring-boot-starter-restclient'   // RestClient·RestTemplate·HTTP Service Client
implementation 'org.springframework.boot:spring-boot-starter-webclient'    // WebClient (필요할 때만)
implementation 'com.squareup.okhttp3:okhttp:5.5.1'                         // OkHttp — Boot 관리 밖
// JDK HttpClient는 의존성 없음 (java.net.http 모듈)
```

> **OkHttp를 Maven에서 쓸 때**: OkHttp 5는 Kotlin 멀티플랫폼으로 배포돼, 공식 README에 따르면 Maven에서는 `okhttp` 대신 `okhttp-jvm`을 골라야 합니다(`okhttp`는 Maven에서 빈 아티팩트). Gradle은 자동으로 처리합니다.

**최소 예제** — `RestClient`(Boot가 만들어 주는 `RestClient.Builder` 주입):

```java
@Component
class BookApiClient {
    private final RestClient restClient;

    BookApiClient(RestClient.Builder builder) {
        this.restClient = builder.baseUrl("https://api.example.com").build();
    }

    BookResponse find(String isbn) {
        return restClient.get()
                .uri("/books/{isbn}", isbn)      // 템플릿 변수 → 자동 인코딩
                .retrieve()
                .body(BookResponse.class);
    }
}
```

**최소 예제** — JDK `HttpClient`:

```java
HttpClient client = HttpClient.newHttpClient();
HttpRequest request = HttpRequest.newBuilder(URI.create("https://example.com")).GET().build();
HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
System.out.println(response.statusCode() + " " + response.body());
```

**최소 예제** — OkHttp(공식 README 예제):

```java
OkHttpClient client = new OkHttpClient();
Request request = new Request.Builder().url("https://example.com").build();
try (Response response = client.newCall(request).execute()) {
    System.out.println(response.body().string());
}
```

`RestClient`의 키 관리·타임아웃·실패 변환과 `MockRestServiceServer` 테스트는 [guide-java-practice-library-book-search](guide-java-practice-library-book-search.md) 2~3단계에 끝까지 구현돼 있습니다. Boot 3.x 자료의 `@RestClientTest` import 경로가 Boot 4에서 바뀐 점도 그 페이지의 "자주 나는 에러" 표에 있습니다.

---

## 2. JSON

| 이름 | 무엇 | 언제 쓰나 | 쓰지 말 때 | 교재 |
|------|------|----------|-----------|------|
| Jackson | 자바 객체 ↔ JSON 변환. Spring MVC 요청·응답 변환의 기본값 | Spring 앱이면 사실상 항상 — 이미 들어와 있습니다 | 따로 추가할 일은 거의 없습니다 | [guide-java-practice-io-files](guide-java-practice-io-files.md) 3-1절 |
| Gson | Google의 JSON 라이브러리. 설정이 적고 단독 jar로 가벼움 | Spring 밖의 작은 CLI·라이브러리 | Spring 앱 — Jackson과 두 개를 섞으면 날짜·null 처리 규칙이 갈립니다 | [guide-java-practice-io-files](guide-java-practice-io-files.md) 1절 |

> **Boot 4의 Jackson 3 전환 (2026-12 확인)**: Boot 4.0 마이그레이션 가이드에 따르면 Boot 4는 Jackson 3을 기본 JSON 라이브러리로 씁니다. 바뀌는 점은 다음과 같습니다.

| 항목 | Jackson 2 (Boot 3) | Jackson 3 (Boot 4) |
|------|-------------------|-------------------|
| Maven 그룹·패키지 | `com.fasterxml.jackson.*` | `tools.jackson.*` |
| 애너테이션(`@JsonProperty` 등) | `com.fasterxml.jackson.annotation` | **그대로** — `jackson-annotations`만 옛 그룹 ID 유지 |
| 자동 구성 빈 | `ObjectMapper` | `JsonMapper` |
| 커스터마이저 | `Jackson2ObjectMapperBuilderCustomizer` | `JsonMapperBuilderCustomizer` |
| 예외 | 체크 예외 `JsonProcessingException` | 언체크 예외 `JacksonException` |
| 날짜 직렬화 기본값 | `WRITE_DATES_AS_TIMESTAMPS` = `true` (숫자) | `false` (ISO 문자열) |
| `java.time` 지원 | `jackson-datatype-jsr310` 모듈 추가 | `jackson-databind`에 내장 |
| 최소 Java | 8 | 17 |

Jackson 2 지원은 Boot 4에서 폐기 예정(deprecated) 형태로만 남아 있고(`spring-boot-jackson2` 모듈), 이후 버전에서 제거됩니다. Boot 4.1의 관리 목록에는 Jackson 2(`com.fasterxml.jackson.core`)와 Jackson 3(`tools.jackson.core`)이 함께 있어, Jackson 2를 쓰는 서드파티 라이브러리(예: jjwt-jackson)가 같이 들어와도 패키지가 달라 공존합니다.

**의존성**:

```groovy
// Spring 앱: 웹 스타터에 이미 포함. Jackson만 따로 쓸 때
implementation 'org.springframework.boot:spring-boot-starter-jackson'
implementation 'com.google.code.gson:gson'    // Gson — Boot가 버전 관리
```

**최소 예제** — Jackson 3:

```java
import tools.jackson.databind.json.JsonMapper;

record Book(String title, String author) {}

JsonMapper mapper = JsonMapper.builder().build();
String json = mapper.writeValueAsString(new Book("이펙티브 자바", "조슈아 블로크"));
Book back = mapper.readValue(json, Book.class);   // 실패 시 언체크 JacksonException
```

Spring 빈 안에서는 직접 만들지 말고 Boot가 구성한 `JsonMapper`를 생성자로 주입받아, `application.yml`의 `spring.jackson.*` 설정이 함께 적용되게 합니다.

**최소 예제** — Gson(2.10부터 record 지원):

```java
Gson gson = new Gson();
String json = gson.toJson(new Book("이펙티브 자바", "조슈아 블로크"));
Book back = gson.fromJson(json, Book.class);
```

---

## 3. 객체 매핑 — MapStruct

| 무엇 | 언제 쓰나 | 쓰지 말 때 | 교재 |
|------|----------|-----------|------|
| 애너테이션 프로세서가 컴파일 시점에 매핑 코드를 생성. 리플렉션이 없어 실행이 빠르고, 매핑 누락을 컴파일 경고로 알려 줌. 공식 README가 Java 16+ record 지원을 명시 | DTO↔엔티티 변환이 많고 필드 이름이 대부분 같을 때 | 변환이 몇 개뿐이거나 변환에 업무 규칙이 섞일 때 — 교재 실습처럼 `toEntity()`·`from()` 정적 팩터리로 직접 쓰는 편이 읽기 쉽습니다 | 없음 |

**의존성** — Boot 관리 밖. 2026-12 기준 공식 설치 문서의 안정판은 1.6.3입니다(1.7.0은 Beta):

```groovy
implementation 'org.mapstruct:mapstruct:1.6.3'
annotationProcessor 'org.mapstruct:mapstruct-processor:1.6.3'
```

> **Lombok과 함께 쓸 때**: 공식 레퍼런스에 따르면 Lombok 1.18.16 이후로는 `annotationProcessor 'org.projectlombok:lombok-mapstruct-binding:0.2.0'`을 추가해야 MapStruct가 Lombok이 만든 getter·setter를 봅니다. Maven에서는 `annotationProcessorPaths`에 Lombok·binding·MapStruct 프로세서를 모두 등록합니다.

**최소 예제**:

```java
@Mapper(componentModel = MappingConstants.ComponentModel.SPRING)   // 생성된 구현체가 Spring 빈이 됨
public interface BookMapper {
    @Mapping(target = "writer", source = "author")                  // 이름이 다른 필드만 적음
    BookResponse toResponse(Book book);
}
```

---

## 4. 테스트

Boot 4에서 테스트 쪽은 바뀐 것이 많습니다. 아래 표의 버전 관리 열은 `spring-boot-starter-test`가 끌어오는지 여부입니다.

| 이름 | 무엇 | 언제 쓰나 | 쓰지 말 때 | starter-test 포함 | 교재 |
|------|------|----------|-----------|------------------|------|
| JUnit Jupiter | 테스트 실행·생명주기·단언 프레임워크 | 모든 테스트 | — | 포함 | [java-study-ch09](java-study-ch09.md) 9.2 |
| AssertJ | 플루언트 단언 `assertThat(...)` | 단언이 2개 이상이거나 컬렉션·예외를 검증할 때 | — | 포함 | [guide-java-book-study-lab](guide-java-book-study-lab.md) "기본 도구" |
| Mockito | 목·스파이 객체 | 외부 시스템·느린 협력 객체를 대신할 때 | 값 객체·도메인 규칙 테스트 — 진짜 객체가 더 정확합니다 | 포함 | [java-study-ch09](java-study-ch09.md) 9.1 |
| Testcontainers | 테스트 중에 Docker로 진짜 DB·브로커를 띄움 | 운영과 같은 DB 방언·제약 조건을 검증할 때 | Docker가 없는 CI, 순수 도메인 단위 테스트 | 별도 추가 | 없음 |
| ArchUnit | 패키지·계층 의존 규칙을 테스트 코드로 검사 | 계층·모듈 경계를 자동으로 지키고 싶을 때 | 패키지 몇 개짜리 작은 앱 | 별도 추가 | [guide-java-practice-layered-quotation](guide-java-practice-layered-quotation.md) 8단계 |

> **Boot 4 테스트 변경점 (2026-12 확인)**
>
> - **JUnit 6**: Boot 4.1의 관리 목록은 `org.junit.jupiter:junit-jupiter` **6.0.x**입니다(Boot 4.2는 6.1.x). JUnit 6은 Platform·Jupiter·Vintage 버전 번호를 하나로 합쳤고, 최소 Java 17, JUnit 4 실행용 Vintage 엔진은 폐기 예정입니다. 그룹(`org.junit.jupiter`)과 테스트 작성 방식(Jupiter 모델)은 JUnit 5와 같습니다.
> - **`@MockBean`·`@SpyBean` 제거**: Boot 4에서 제거됐고 `@MockitoBean`·`@MockitoSpyBean`(Spring Framework 제공)을 씁니다. 새 애너테이션은 테스트 클래스 필드에만 쓰고 `@Configuration` 클래스에는 쓸 수 없습니다.
> - **슬라이스 테스트 스타터 분리**: `@WebMvcTest`는 `spring-boot-starter-webmvc-test`, `@RestClientTest`는 `spring-boot-starter-restclient-test`처럼 기술별 테스트 스타터가 생겼고, 이 스타터들은 `spring-boot-starter-test`를 함께 끌어옵니다.
> - **Testcontainers 2.0**: 모든 모듈 이름에 `testcontainers-` 접두사가 붙고(`org.testcontainers:postgresql` → `testcontainers-postgresql`), 컨테이너 클래스가 `org.testcontainers.<모듈>` 패키지로 옮겨졌으며(`org.testcontainers.postgresql.PostgreSQLContainer`), JUnit 4 지원이 제거됐습니다.

**의존성**:

```groovy
testImplementation 'org.springframework.boot:spring-boot-starter-test'           // JUnit Jupiter·AssertJ·Mockito 포함
testImplementation 'org.springframework.boot:spring-boot-testcontainers'         // @ServiceConnection
testImplementation 'org.testcontainers:testcontainers-junit-jupiter'             // Boot가 버전 관리
testImplementation 'org.testcontainers:testcontainers-postgresql'
testImplementation 'com.tngtech.archunit:archunit-junit5:1.5.1'                  // Boot 관리 밖
```

**최소 예제** — AssertJ와 Mockito:

```java
@ExtendWith(MockitoExtension.class)
class LoanServiceTest {
    @Mock BookRepository bookRepository;
    @InjectMocks LoanService loanService;

    @Test
    void 대출하면_도서가_대출중이_된다() {
        given(bookRepository.findById(1L)).willReturn(Optional.of(new Book(1L, "이펙티브 자바")));

        Loan loan = loanService.loan(1L);

        assertThat(loan.status()).isEqualTo(LoanStatus.LOANED);
        then(bookRepository).should().findById(1L);
    }
}
```

`given`·`then`은 `org.mockito.BDDMockito`, `assertThat`은 `org.assertj.core.api.Assertions`에서 static import합니다.

**최소 예제** — Testcontainers + `@ServiceConnection`(Boot가 컨테이너 주소로 `DataSource`를 자동 연결):

```java
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;
import org.testcontainers.postgresql.PostgreSQLContainer;
import org.springframework.boot.testcontainers.service.connection.ServiceConnection;

@Testcontainers
@SpringBootTest
class BookRepositoryIT {
    @Container
    @ServiceConnection
    static PostgreSQLContainer postgres = new PostgreSQLContainer("postgres:17");

    @Test
    void 저장하고_조회한다() { /* 진짜 PostgreSQL에 대해 실행 */ }
}
```

**최소 예제** — ArchUnit:

```java
@Test
void 도메인은_스프링에_의존하지_않는다() {
    JavaClasses classes = new ClassFileImporter().importPackages("dev.wonslab.quotation");
    noClasses().that().resideInAPackage("..domain..")
            .should().dependOnClassesThat().resideInAPackage("org.springframework..")
            .check(classes);
}
```

컨트롤러 슬라이스 테스트(`@WebMvcTest` + `@MockitoBean` + `MockMvc`)는 [java-study-ch09](java-study-ch09.md) 9.1에, 계층 규칙 ArchUnit 테스트 전체는 [guide-java-practice-layered-quotation](guide-java-practice-layered-quotation.md) 8단계에 있습니다.

---

## 5. 데이터베이스

| 이름 | 무엇 | 언제 쓰나 | 쓰지 말 때 | 교재 |
|------|------|----------|-----------|------|
| HikariCP | JDBC 커넥션 풀. `spring-boot-starter-jdbc`·`data-jpa`의 기본 풀 | 자동으로 들어옵니다 — 설정만 조정 | 다른 풀로 바꿀 이유는 거의 없습니다 | [concept-db-connection-pool](concept-db-connection-pool.md) |
| Flyway | 버전 번호가 붙은 SQL 파일로 스키마 변경을 순서대로 적용 | 운영 DB 스키마를 코드와 함께 관리할 때(`ddl-auto` 대신) | 매번 지우고 다시 만드는 학습용 H2 | 없음 |
| Liquibase | 변경 묶음(changeset)을 YAML·XML·SQL로 기술해 적용 | 여러 DB 종류를 하나의 변경 기술로 지원하거나 롤백 기술이 필요할 때 | SQL 파일만으로 충분한 단일 DB 프로젝트 — Flyway가 단순합니다 | 없음 |
| Querydsl | 엔티티에서 생성한 Q타입으로 타입 안전한 JPQL 작성 | 동적 조건·DTO 프로젝션이 많은 조회 | 단순 CRUD — Spring Data JPA 메서드 쿼리로 충분합니다 | [java-study-ch07](java-study-ch07.md) 7.7~7.8, [guide-java-querydsl-deep-dive](guide-java-querydsl-deep-dive.md) |
| MyBatis | SQL을 XML·애너테이션 매퍼에 직접 쓰고 결과를 객체로 매핑 | 복잡한 SQL·통계 쿼리가 중심이거나 DB 팀이 SQL을 관리할 때 | 엔티티 상태 변경 중심의 도메인 — JPA가 맞습니다 | [guide-java-practice-layered-quotation](guide-java-practice-layered-quotation.md) 3단계 |

> **Querydsl 상태 (2026-12 확인)**: 원 프로젝트(`com.querydsl`, GitHub `querydsl/querydsl`)는 보관(archived) 처리되지는 않았지만, Maven Central의 마지막 릴리스가 **5.1.0(2024-01-29)** 입니다. OpenFeign 조직이 포크(`io.github.openfeign.querydsl`)를 만들어 유지하고 있고, README는 원 프로젝트를 "at best stale"이라고 설명합니다. 포크의 최신 안정판은 **7.7(2026-09-23)** 이고 Hibernate 7.4 기준으로 빌드됩니다. 포크는 Java 패키지(`com.querydsl.*`)와 아티팩트 이름을 그대로 두고 그룹 ID만 바꿨으므로 소스 코드 import는 바꾸지 않아도 됩니다. Boot 4.1·4.2는 원 프로젝트 `com.querydsl` 5.1.0만 버전 관리하고, 포크는 관리하지 않습니다.

**의존성**:

```groovy
// HikariCP: JDBC·JPA 스타터에 포함 — 추가 불필요
implementation 'org.springframework.boot:spring-boot-starter-flyway'        // Boot 4부터 전용 스타터 필요
implementation 'org.flywaydb:flyway-database-postgresql'                   // PostgreSQL·MySQL 등은 DB별 모듈 추가 (MySQL: flyway-mysql)
implementation 'org.springframework.boot:spring-boot-starter-liquibase'     // Liquibase를 고를 때

// Querydsl — OpenFeign 포크 (Boot 관리 밖). apt는 jpa classifier
implementation 'io.github.openfeign.querydsl:querydsl-jpa:7.7'
annotationProcessor 'io.github.openfeign.querydsl:querydsl-apt:7.7:jpa'

implementation 'org.mybatis.spring.boot:mybatis-spring-boot-starter:4.1.0' // MyBatis — Boot 4.1용 (4.0.x는 Boot 4.0용)
```

Boot 4.0 마이그레이션 가이드에 따르면 Boot 3까지는 `flyway-core`·`liquibase-core`만 넣어도 자동 구성됐지만, Boot 4부터는 `spring-boot-starter-flyway`·`spring-boot-starter-liquibase`로 바꿔야 합니다. Flyway는 인메모리·파일 DB만 스타터로 충분하고, 그 밖의 DB는 DB별 모듈이 필요합니다. 교재 [guide-java-querydsl-deep-dive](guide-java-querydsl-deep-dive.md) 1절은 원 프로젝트 좌표(`com.querydsl:...:5.1.0:jakarta`)로 실습합니다. 포크로 옮길 때는 그룹 ID를 바꾸고, `querydsl-jpa`의 `jakarta` classifier를 빼고, `querydsl-apt`의 classifier를 `jpa`로 바꿉니다(포크 6.0부터 Jakarta가 기본).

**최소 예제** — HikariCP 설정(`application.yml`):

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 10
      max-lifetime: 1800000     # 인프라(DB·LB)의 유휴 연결 제한보다 짧게
```

**최소 예제** — Flyway: 기본 위치 `src/main/resources/db/migration/`에 `V<버전>__<이름>.sql` 형식으로 파일을 두면 기동 시 순서대로 적용됩니다.

**파일**: src/main/resources/db/migration/V1__create_book.sql

```sql
CREATE TABLE book (
    id     BIGINT PRIMARY KEY,
    title  VARCHAR(100) NOT NULL
);
```

Liquibase는 기본으로 `db/changelog/db.changelog-master.yaml`을 읽습니다(`spring.liquibase.change-log`로 변경). 두 도구를 쓰면 `spring.jpa.hibernate.ddl-auto`는 `validate`나 `none`으로 두어 Hibernate가 스키마를 따로 바꾸지 않게 합니다.

**최소 예제** — Querydsl(동적 조건, 교재 7.7의 `BooleanExpression` 방식):

```java
List<Book> search(String title) {
    return queryFactory.selectFrom(book)
            .where(titleContains(title))           // null이면 조건에서 빠짐
            .fetch();
}

private BooleanExpression titleContains(String title) {
    return title == null ? null : book.title.contains(title);
}
```

MyBatis 매퍼 XML·동적 SQL·Data/Count SQL 분리는 [guide-java-practice-layered-quotation](guide-java-practice-layered-quotation.md) 3단계에 전체 구현이 있습니다.

---

## 6. API 문서 — springdoc-openapi

| 무엇 | 언제 쓰나 | 쓰지 말 때 | 교재 |
|------|----------|-----------|------|
| 컨트롤러를 읽어 OpenAPI 문서(`/v3/api-docs`)와 Swagger UI(`/swagger-ui.html`)를 자동 생성 | REST API를 프런트엔드·외부 팀과 공유할 때 | 운영 환경에 그대로 노출하는 것 — `springdoc.swagger-ui.enabled=false` 등으로 끕니다 | [guide-java-practice-spring-library](guide-java-practice-spring-library.md) 1단계·9-3 |

**의존성** — Boot 관리 밖. 공식 사이트 기준 **springdoc 3.x가 Boot 4용**, 2.x는 Boot 3용입니다(2026-12 최신 3.2.1):

```groovy
implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:3.2.1'
```

의존성만 넣고 서버를 띄우면 `http://localhost:8080/swagger-ui.html`에서 문서 화면이 열립니다.

---

## 7. 유틸리티

| 이름 | 무엇 | 언제 쓰나 | 쓰지 말 때 | 교재 |
|------|------|----------|-----------|------|
| Lombok | 애너테이션으로 getter·생성자·로거 등 반복 코드를 컴파일 시 생성 | JPA 엔티티(`@Getter`, `@NoArgsConstructor(access = PROTECTED)`), `@Slf4j` 로거, `@RequiredArgsConstructor` 생성자 주입 | DTO·값 객체 — Java record가 언어 기본 기능으로 같은 일을 합니다. 엔티티에 `@Data`·`@Setter`는 피합니다 | [java-study-ch06](java-study-ch06.md) 6.1, [guide-java-querydsl-deep-dive](guide-java-querydsl-deep-dive.md) 1절 |
| Apache Commons Lang3 | `StringUtils`·`ObjectUtils` 등 null 안전 유틸 | `isBlank`·`abbreviate`처럼 JDK에 딱 맞는 메서드가 없는 처리가 반복될 때 | JDK 11+에 있는 기능 — `String.isBlank()`, `Objects.requireNonNullElse()` 등 | [java-study-ch06](java-study-ch06.md) 6.2 |
| Guava | Google의 컬렉션·캐시·문자열 유틸 | `Multimap`·`ImmutableXxx`·`Splitter` 등이 필요할 때 | 불변 리스트는 `List.of()`, 로컬 캐시는 Caffeine(Guava 캐시의 후속, Boot 문서 표현)으로 충분합니다 | [java-study-ch01](java-study-ch01.md) 1.2 |

**의존성**:

```groovy
compileOnly 'org.projectlombok:lombok'                  // Boot가 버전 관리
annotationProcessor 'org.projectlombok:lombok'
implementation 'org.apache.commons:commons-lang3'       // Boot가 버전 관리
implementation 'com.google.guava:guava:33.8.0-jre'       // Boot 관리 밖
```

> **Lombok과 다른 애너테이션 프로세서**: Maven에서 `annotationProcessorPaths`에 Lombok을 명시하면 클래스패스의 프로세서 자동 발견이 꺼집니다. Querydsl·MapStruct 프로세서도 같은 목록에 등록해야 합니다 — [java-study-ch07](java-study-ch07.md) 7.7이 이 함정을 자세히 다룹니다.

**최소 예제** — Lombok으로 쓴 JPA 엔티티:

```java
@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)   // JPA용 기본 생성자, 외부 사용은 막음
public class Book {
    @Id @GeneratedValue
    private Long id;
    private String title;

    public Book(String title) { this.title = title; }
}
```

**최소 예제** — Commons Lang3:

```java
StringUtils.isBlank("  ");                 // true (null도 true)
StringUtils.abbreviate("이펙티브 자바 3판", 8);   // "이펙티브 ..." 형태로 줄임
```

---

## 8. 파일·문서 — Apache POI

| 무엇 | 언제 쓰나 | 쓰지 말 때 | 교재 |
|------|----------|-----------|------|
| 엑셀(`.xlsx`·`.xls`)·워드·파워포인트 파일 읽기·쓰기 | 업무 담당자가 엑셀로 주고받는 업로드·다운로드 | 서식 없는 표 데이터 — CSV가 더 단순하고 빠릅니다. 수십만 행 쓰기는 일반 `XSSFWorkbook` 대신 스트리밍용 `SXSSFWorkbook`을 씁니다 | [java-study-ch05](java-study-ch05.md) 5.4, [guide-java-practice-io-files](guide-java-practice-io-files.md) 3-1절 |

**의존성** — Boot 관리 밖:

```groovy
implementation 'org.apache.poi:poi-ooxml:6.0.0'   // .xlsx 등 OOXML. Java 17 이상
```

> **POI 6.0.0 (2026-10-22)**: 공식 변경 기록에 따르면 최소 Java 버전이 17로 올랐고(5.x는 Java 8), 수식 셀의 `DataFormatter`가 기본으로 캐시된 값을 쓰도록 바뀌었으며, 일부 폐기 메서드가 제거됐습니다. Java 8 환경이면 5.x에 머뭅니다. 실행 시 Log4j2 구현이 없다는 경고가 찍히는 현상은 [guide-java-practice-io-files](guide-java-practice-io-files.md) 3-1절에 설명돼 있습니다.

**최소 예제**:

```java
try (Workbook wb = new XSSFWorkbook(); OutputStream out = Files.newOutputStream(Path.of("books.xlsx"))) {
    Sheet sheet = wb.createSheet("도서");
    Row row = sheet.createRow(0);
    row.createCell(0).setCellValue("제목");
    row.createCell(1).setCellValue("저자");
    wb.write(out);
}
```

---

## 9. 회복성·캐시

| 이름 | 무엇 | 언제 쓰나 | 쓰지 말 때 | 교재 |
|------|------|----------|-----------|------|
| Spring Framework `@Retryable` | Framework 7.0부터 코어에 든 재시도·동시 실행 제한(`@ConcurrencyLimit`) | 일시적 실패에 대한 단순 재시도 | 서킷 브레이커·속도 제한이 필요하면 Resilience4j | 없음 |
| Resilience4j | 서킷 브레이커·재시도·속도 제한·벌크헤드·타임 리미터 | 외부 API가 장애일 때 호출을 끊고 대체 응답을 줘야 할 때 | 재시도 한 가지만 필요할 때 — Spring 기본 기능으로 충분합니다 | 없음 |
| Caffeine | 고성능 로컬(JVM 안) 캐시. Spring Cache의 구현체로 자동 구성 | 같은 외부 호출·조회 결과를 몇 분간 재사용할 때 | 여러 서버 인스턴스가 같은 캐시를 봐야 할 때 — Redis 같은 외부 캐시 | [guide-java-practice-library-book-search](guide-java-practice-library-book-search.md) 도전 과제 5 |

> **Spring Retry**: Boot 4.0 마이그레이션 가이드에 따르면 Boot 4는 Spring Retry의 버전 관리를 중단했고, Spring Framework의 재시도 기능으로 옮기기를 권합니다.

**의존성**:

```groovy
// @Retryable: spring-context에 포함 — 추가 불필요
implementation 'io.github.resilience4j:resilience4j-spring-boot4:2.4.0'   // Boot 관리 밖. Boot 4 지원은 2.4.0부터
implementation 'org.springframework.boot:spring-boot-starter-aspectj'     // Resilience4j 애너테이션용 AOP (Boot 3의 starter-aop)
implementation 'org.springframework.boot:spring-boot-starter-cache'
implementation 'com.github.ben-manes.caffeine:caffeine'                  // Boot가 버전 관리
```

**최소 예제** — Spring Framework 7 `@Retryable`(설정 클래스에 `@EnableResilientMethods` 필요):

```java
@Configuration
@EnableResilientMethods
class ResilienceConfig {}

@Retryable(includes = HttpServerErrorException.class, maxRetries = 2, delay = 200)
public BookResponse fetch(String isbn) { ... }     // 처음 1회 + 재시도 최대 2회
```

**최소 예제** — Resilience4j 서킷 브레이커(공식 문서 형식):

```java
@CircuitBreaker(name = "kakao", fallbackMethod = "fallback")
public List<ExternalBook> search(String query) { ... }

private List<ExternalBook> fallback(String query, Exception e) {   // 같은 시그니처 + 예외 파라미터
    return List.of();
}
```

```yaml
resilience4j.circuitbreaker:
  instances:
    kakao:
      sliding-window-size: 20
      failure-rate-threshold: 50
      wait-duration-in-open-state: 30s
```

**최소 예제** — Caffeine + Spring Cache(`@EnableCaching`이 있어야 자동 구성됨):

```yaml
spring:
  cache:
    cache-names: "bookSearch"
    caffeine:
      spec: "maximumSize=500,expireAfterWrite=300s"
```

```java
@Cacheable("bookSearch")
public List<ExternalBook> search(String query) { ... }   // 같은 query는 5분간 캐시에서 반환
```

Boot 문서는 `@EnableCaching`을 메인 애플리케이션 클래스에 두면 테스트에서도 캐시가 강제되므로 별도 `@Configuration` 클래스에 두라고 권합니다.

---

## 10. 보안 — jjwt

| 무엇 | 언제 쓰나 | 쓰지 말 때 | 교재 |
|------|----------|-----------|------|
| JWT 생성·서명·검증 라이브러리 | 우리 서버가 로그인 후 토큰을 직접 발급·검증할 때 | 외부 인가 서버(Keycloak·Google 등)가 발급한 토큰을 검증만 할 때 — Spring Security OAuth2 Resource Server가 맞습니다 | [java-study-ch08](java-study-ch08.md) 8.3 |

**의존성** — Boot 관리 밖. 세 아티팩트를 같은 버전으로 맞춥니다(2026-12 최신 0.13.0, 공식 README 형식):

```groovy
implementation 'io.jsonwebtoken:jjwt-api:0.13.0'
runtimeOnly 'io.jsonwebtoken:jjwt-impl:0.13.0'
runtimeOnly 'io.jsonwebtoken:jjwt-jackson:0.13.0'   // JSON 처리. Jackson 2(com.fasterxml)를 끌어옴
```

**최소 예제**(0.12+ API, HS256 키는 32바이트 이상):

```java
SecretKey key = Keys.hmacShaKeyFor(secretBytes);

String token = Jwts.builder()
        .subject("member-1")
        .expiration(new Date(System.currentTimeMillis() + 3_600_000))
        .signWith(key)
        .compact();

String subject = Jwts.parser().verifyWith(key).build()
        .parseSignedClaims(token).getPayload().getSubject();
```

0.11.x 이하의 `setSubject`·`signWith(key, SignatureAlgorithm.HS256)` 방식과 차이, 토큰 발급·검증 흐름 전체는 [java-study-ch08](java-study-ch08.md) 8.3에 있습니다.

---

## 빠른 진단 — 의존성이 안 먹을 때

| 증상 | 원인 | 해결 |
|------|------|------|
| `No qualifying bean of type 'RestClient$Builder'` | Boot 4에서 `spring-boot-starter-restclient` 누락 | 1절 의존성 추가 |
| `package com.fasterxml.jackson.databind does not exist` (Boot 4) | Jackson 3은 `tools.jackson.databind` | import 변경. 애너테이션은 `com.fasterxml.jackson.annotation` 그대로 |
| `@MockBean`을 찾을 수 없음 | Boot 4에서 제거 | `@MockitoBean` |
| Flyway가 기동 시 실행되지 않음 | Boot 4에서 `flyway-core`만 넣음 | `spring-boot-starter-flyway`로 교체 |
| `org.testcontainers:postgresql`을 받지 못함 | Testcontainers 2.0 모듈 이름 변경 | `testcontainers-postgresql` |
| Q타입·MapStruct 구현체가 생성되지 않음 | Maven `annotationProcessorPaths`에 Lombok만 등록 | 프로세서를 모두 같은 목록에 등록 |
| Maven에서 OkHttp 클래스를 못 찾음 | OkHttp 5의 `okhttp`는 Maven에서 빈 아티팩트 | `okhttp-jvm` |
| `RestTemplate` deprecated 경고 | Spring Framework 7.1(Boot 4.2)부터 폐기 예정 | `RestClient`로 이전 |

어떤 버전이 실제로 들어왔는지는 `./gradlew dependencies --configuration runtimeClasspath`(Maven은 `./mvnw dependency:tree`)로 확인합니다.

---

## 원본 출처

**교재(위키 내부)**

- RestClient·MockRestServiceServer: [guide-java-practice-library-book-search](guide-java-practice-library-book-search.md) 2~3단계
- Jackson·Gson·Apache POI: [java-study-ch05](java-study-ch05.md) 5.4, [guide-java-practice-io-files](guide-java-practice-io-files.md) 1·3-1절
- Guava 의존성 추가: [java-study-ch01](java-study-ch01.md) 1.2
- Commons Lang3·Lombok: [java-study-ch06](java-study-ch06.md) 6.1~6.2
- Querydsl: [java-study-ch07](java-study-ch07.md) 7.7~7.8, [guide-java-querydsl-deep-dive](guide-java-querydsl-deep-dive.md)
- jjwt: [java-study-ch08](java-study-ch08.md) 8.3
- JUnit·Mockito·MockMvc: [java-study-ch09](java-study-ch09.md) 9.1~9.2
- AssertJ: [guide-java-book-study-lab](guide-java-book-study-lab.md)
- MyBatis·ArchUnit: [guide-java-practice-layered-quotation](guide-java-practice-layered-quotation.md) 3단계·8단계
- springdoc: [guide-java-practice-spring-library](guide-java-practice-spring-library.md)

**공식 문서·저장소 (2026-12-04 확인)**

- Spring Boot 버전 관리 목록: [4.1](https://docs.spring.io/spring-boot/4.1/appendix/dependency-versions/coordinates.html) · [최신(4.2)](https://docs.spring.io/spring-boot/appendix/dependency-versions/coordinates.html)
- [Spring Boot 4.0 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide) — Jackson 3, 모듈 스타터, `@MockitoBean`, Spring Retry
- [Spring Boot 스타터 목록](https://docs.spring.io/spring-boot/reference/using/build-systems.html) · [데이터 초기화(Flyway·Liquibase)](https://docs.spring.io/spring-boot/how-to/data-initialization.html) · [캐시](https://docs.spring.io/spring-boot/reference/io/caching.html) · [Testcontainers](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html)
- [Spring Framework REST Clients](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html) · [RestTemplate Javadoc](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/client/RestTemplate.html) · [Resilience](https://docs.spring.io/spring-framework/reference/core/resilience.html)
- [Jackson 3.0 Release](https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.0)
- [JUnit 6.0.0 Release Notes](https://docs.junit.org/6.0.0/release-notes/)
- [Testcontainers 2.0.0 Release](https://github.com/testcontainers/testcontainers-java/releases/tag/2.0.0)
- [OkHttp README](https://github.com/square/okhttp)
- [MapStruct 설치](https://mapstruct.org/documentation/installation/) · [MapStruct 레퍼런스](https://mapstruct.org/documentation/stable/reference/html/)
- [OpenFeign Querydsl](https://github.com/OpenFeign/querydsl) · [마이그레이션 가이드](https://github.com/OpenFeign/querydsl/blob/master/docs/migration.md) · [원 프로젝트](https://github.com/querydsl/querydsl)
- [MyBatis Spring Boot Starter](https://github.com/mybatis/spring-boot-starter)
- [springdoc-openapi](https://springdoc.org/)
- [Apache POI 변경 기록](https://poi.apache.org/changes.html)
- [Resilience4j Spring Boot 시작하기](https://resilience4j.readme.io/docs/getting-started-3) · [Resilience4j 릴리스](https://github.com/resilience4j/resilience4j/releases)
- [jjwt README](https://github.com/jwtk/jjwt)
- 최신 버전 번호: Maven Central `maven-metadata.xml` (okhttp 5.5.1, guava 33.8.0-jre, poi-ooxml 6.0.0, resilience4j 2.4.0, springdoc 3.2.1, jjwt 0.13.0, archunit 1.5.1, mybatis-spring-boot-starter 4.1.0, openfeign querydsl 7.7)

## 관련 페이지

- [java-study-ch09](java-study-ch09.md) — 테스트 도구를 실제로 쓰는 장
- [java-study-ch07](java-study-ch07.md) — Querydsl 실습과 애너테이션 프로세서 함정
- [guide-java-practice-library-book-search](guide-java-practice-library-book-search.md) — RestClient·Caffeine을 쓰는 실습 과제
- [guide-java-practice-layered-quotation](guide-java-practice-layered-quotation.md) — MyBatis·ArchUnit 실습 과제
- [entity-querydsl](entity-querydsl.md) — Querydsl 도구 요약
- [entity-spring-boot](entity-spring-boot.md) — Spring Boot 개요
- [concept-db-connection-pool](concept-db-connection-pool.md) — HikariCP 설정의 함정
