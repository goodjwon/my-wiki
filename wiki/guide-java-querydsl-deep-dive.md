---
title: "심화 — Querydsl 실전 구성"
type: synthesis
tags: [java, spring, jpa, querydsl, ch07]
sources: [java-study-ch07, java-study/java-study-ch07-데이터접근과SQL.md]
created: 2026-12-04
updated: 2026-12-04
description: "7장 7.7의 Querydsl 요약을 넘어 demo 프로젝트 실습 환경, 문법 전체, 통합 전략, 조회 리포지토리 전체 코드, 페이징 실습을 모은 심화 페이지입니다."
---

# 심화 — Querydsl 실전 구성

> **이 페이지는**: [[java-study-ch07]] 7.7(Querydsl 도입 판단과 기본 사용법)·7.8(조회 전략)을 읽고 Querydsl을 실제 프로젝트에 붙여 보려 할 때 보는 심화 자료입니다. 1절에서 `demo` 프로젝트에 실습 환경을 만들고, 2~4절에서 문법·프로젝션·동적 쿼리를 모두 다룬 뒤, 5~6절에서 Spring Data JPA와의 통합 구조와 조회 리포지토리를, 7절에서 페이징 실습과 자주 나는 에러를 다룹니다.

## 읽는 순서와 붙잡을 질문

#### 권장 읽는 순서

1. `Querydsl 기본 문법` (2절)
1. `Querydsl 프로젝션과 DTO 조회` (3절)
1. `Querydsl 동적 쿼리와 조건 조합` (4절)
1. `Querydsl 조회 리포지토리와 API 설계` (6절)
1. `Spring Data JPA와 Querydsl 통합 전략` (5절)
1. `Querydsl 페이징과 성능 최적화` ([[java-study-ch07]] 7.8, 실습은 7절)
이 순서를 추천하는 이유는 단순합니다. 먼저 문법을 익히고, 그다음 DTO 조회와 동적 조건을 보고, 이후에 구조와 성능으로 확장하는 흐름이 가장 자연스럽기 때문입니다.

#### Querydsl을 공부할 때 계속 붙잡아야 할 질문

- 이 조회는 Querydsl까지 필요한 복잡도인가
- 엔티티 조회가 맞는가, DTO 조회가 맞는가
- 조건 조합이 늘어날 때 코드가 읽히는가
- 페이징과 count 쿼리를 분리해야 하는가
- 이 조회 로직은 어느 계층에 두는 것이 자연스러운가
이 질문이 있어야 Querydsl이 단순 문법 학습을 넘어, 실제 설계 도구로 보이기 시작합니다.

---

## 1. Querydsl 실습 환경 만들기

**🎯 목표**: `demo` 프로젝트에 Querydsl 의존성·실습 엔티티·Q타입 생성까지 실습 환경을 완성한다.

> **실습 프로젝트**: 이 페이지의 Querydsl 실습은 [[java-study-ch06]] **6.1에서 start.spring.io로 만든 `demo` 프로젝트**를 이어서 사용합니다. 아직 없다면 6.1의 생성 명령 한 줄로 먼저 만들고 옵니다(`data-jpa`, `h2` 의존성 포함). 이 절부터 만드는 파일은 모두 `dev.wonslab.demo.ch07` 패키지에 둡니다.

#### 1. 의존성 추가 — pom.xml

Spring Boot 3.x 이상(현재 start.spring.io 생성물은 4.x)은 `javax`가 아니라 `jakarta` 네임스페이스를 쓰므로, Querydsl 좌표에도 **`jakarta` classifier가 필수**입니다. `demo`의 `pom.xml`에서 `<properties>`에 버전 프로퍼티를, `<dependencies>`에 두 좌표를 추가합니다.

**파일**: pom.xml (기존 내용에 추가)

```xml
<properties>
    <!-- 기존 <java.version> 아래에 추가 -->
    <querydsl.version>5.1.0</querydsl.version>
</properties>

<dependencies>
    <!-- 기존 의존성 아래에 추가 -->
    <dependency>
        <groupId>com.querydsl</groupId>
        <artifactId>querydsl-jpa</artifactId>
        <version>${querydsl.version}</version>
        <classifier>jakarta</classifier>
    </dependency>
    <dependency>
        <groupId>com.querydsl</groupId>
        <artifactId>querydsl-apt</artifactId>
        <version>${querydsl.version}</version>
        <classifier>jakarta</classifier>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

의존성만으로는 끝나지 않습니다. 현재 start.spring.io 생성물은 Lombok을 포함하면 `maven-compiler-plugin`에 `annotationProcessorPaths`가 이미 명시되어 있는데, **이 설정이 있으면 classpath의 애너테이션 프로세서 자동 발견이 꺼져서** `querydsl-apt`가 실행되지 않고 Q타입이 생성되지 않습니다. 그래서 `annotationProcessorPaths`에 `querydsl-apt`를 함께 등록하는 것이 **필수 단계**입니다. `<build>`의 `maven-compiler-plugin` 설정에서 기존 Lombok 경로 옆에 추가합니다.

**파일**: pom.xml (`<build>` → `maven-compiler-plugin`의 기존 `annotationProcessorPaths`에 추가)

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <annotationProcessorPaths>
            <!-- 기존 lombok path는 그대로 두고 아래를 추가 -->
            <path>
                <groupId>com.querydsl</groupId>
                <artifactId>querydsl-apt</artifactId>
                <version>${querydsl.version}</version>
                <classifier>jakarta</classifier>
            </path>
            <!-- querydsl-apt가 @Entity를 읽으려면 JPA API도 프로세서 경로에 있어야 함 (버전은 Boot가 관리) -->
            <path>
                <groupId>jakarta.persistence</groupId>
                <artifactId>jakarta.persistence-api</artifactId>
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>
```

> 현재 start.spring.io 생성물(Boot 4.x)은 `annotationProcessorPaths`가 `<executions>`의 `default-compile` 안에 있습니다. 그 목록에 위 두 `<path>`를 추가합니다. `jakarta.persistence-api` 경로가 빠지면 컴파일이 `NoClassDefFoundError: jakarta/persistence/Entity`로 실패합니다.

Lombok 없이 생성해서 `annotationProcessorPaths` 자체가 없는 pom이라면 자동 발견이 살아 있어 이 단계를 건너뛸 수 있지만, 나중에 Lombok을 추가하는 순간 Q타입 생성이 조용히 멈추므로 처음부터 명시해 두는 편이 안전합니다. Gradle 프로젝트라면 아래처럼 씁니다.

```groovy
// build.gradle — Gradle 대안
dependencies {
    implementation 'com.querydsl:querydsl-jpa:5.1.0:jakarta'
    annotationProcessor 'com.querydsl:querydsl-apt:5.1.0:jakarta'
    annotationProcessor 'jakarta.annotation:jakarta.annotation-api'
    annotationProcessor 'jakarta.persistence:jakarta.persistence-api'
}
```

#### 2. 실습용 엔티티 다섯 개

2~7절의 예제가 참조하는 엔티티는 팀(Team)·회원(Member)·도서(Book)·대출(Loan)·주문(Order)입니다. 실습에 필요한 최소 필드만 갖춘 형태로 만듭니다.

**파일**: src/main/java/dev/wonslab/demo/ch07/Team.java

```java
package dev.wonslab.demo.ch07;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Team {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    protected Team() {
    }

    public Team(String name) {
        this.name = name;
    }

    public Long getId() { return id; }
    public String getName() { return name; }
}
```

**파일**: src/main/java/dev/wonslab/demo/ch07/Member.java

```java
package dev.wonslab.demo.ch07;

import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;

@Entity
public class Member {

    public enum MembershipType { REGULAR, PREMIUM }

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String username;

    private int age;

    @Enumerated(EnumType.STRING)
    private MembershipType membershipType = MembershipType.REGULAR;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "team_id")
    private Team team;

    protected Member() {
    }

    public Member(String username, int age, Team team) {
        this.username = username;
        this.age = age;
        this.team = team;
    }

    public Long getId() { return id; }
    public String getUsername() { return username; }
    public int getAge() { return age; }
    public MembershipType getMembershipType() { return membershipType; }
    public Team getTeam() { return team; }
}
```

> `@Enumerated(EnumType.STRING)`을 쓰는 이유(기본값 `ORDINAL`이 enum 순서 변경에 깨지는 문제)는 [[concept-jpa-enum-mapping]]에 정리했습니다.

**파일**: src/main/java/dev/wonslab/demo/ch07/Book.java

```java
package dev.wonslab.demo.ch07;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Book {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;

    protected Book() {
    }

    public Book(String title) {
        this.title = title;
    }

    public Long getId() { return id; }
    public String getTitle() { return title; }
}
```

**파일**: src/main/java/dev/wonslab/demo/ch07/Loan.java

```java
package dev.wonslab.demo.ch07;

import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import java.time.LocalDate;

@Entity
public class Loan {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "member_id")
    private Member member;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "book_id")
    private Book book;

    private LocalDate loanDate;

    private LocalDate returnDate; // null이면 미반납

    protected Loan() {
    }

    public Loan(Member member, Book book, LocalDate loanDate) {
        this.member = member;
        this.book = book;
        this.loanDate = loanDate;
    }

    public Long getId() { return id; }
    public Member getMember() { return member; }
    public Book getBook() { return book; }
    public LocalDate getLoanDate() { return loanDate; }
    public LocalDate getReturnDate() { return returnDate; }
}
```

**파일**: src/main/java/dev/wonslab/demo/ch07/Order.java

```java
package dev.wonslab.demo.ch07;

import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "orders") // ORDER는 SQL 예약어라 테이블명을 따로 지정합니다
public class Order {

    public enum OrderStatus { CREATED, PAID, CANCELLED }

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Enumerated(EnumType.STRING)
    private OrderStatus status;

    protected Order() {
    }

    public Order(OrderStatus status) {
        this.status = status;
    }

    public Long getId() { return id; }
    public OrderStatus getStatus() { return status; }
}
```

#### 3. JPAQueryFactory 빈 설정

Querydsl 쿼리의 중심 객체인 `JPAQueryFactory`를 빈으로 등록합니다. 조회 리포지토리들은 이 빈을 주입받아 사용합니다.

**파일**: src/main/java/dev/wonslab/demo/ch07/QuerydslConfig.java

```java
package dev.wonslab.demo.ch07;

import com.querydsl.jpa.impl.JPAQueryFactory;
import jakarta.persistence.EntityManager;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class QuerydslConfig {

    @Bean
    public JPAQueryFactory jpaQueryFactory(EntityManager em) {
        return new JPAQueryFactory(em);
    }
}
```

#### 4. Q타입 생성 확인

컴파일을 돌리면 `@Entity`마다 Q타입이 생성됩니다.

```bash
cd demo
./mvnw compile
ls target/generated-sources/annotations/dev/wonslab/demo/ch07
```

```text
예상 결과
QBook.java  QLoan.java  QMember.java  QOrder.java  QTeam.java
마지막에 BUILD SUCCESS가 출력된다.
```

IntelliJ에서 Q타입에 빨간 줄이 뜨면 Maven 새로고침 후 `target/generated-sources/annotations`가 소스 루트로 잡혔는지 확인합니다. Q타입이 아예 안 생기면 7절의 "자주 나는 에러 → 원인 확인" 표를 참고합니다.

> **체인 예시 실행법**: 2~7절에 나오는 `queryFactory.selectFrom(...)` 체인 예시들은 그 자체로 실행하는 파일이 아니라 **발췌 스니펫**입니다. 위 실습 환경의 조회 리포지토리 메서드 안에 넣어 실행합니다 — 완성형 틀은 6절의 `MemberQueryRepositoryImpl`입니다.

> 위 엔티티에 쓴 `@Entity`·`@Id`·`@ManyToOne` 등 JPA 애너테이션의 역할은 [[java-appendix-annotations|부록 A — 애너테이션 빠른 참조]] 3절(JPA 매핑)·4절(조회)에서 한눈에 볼 수 있습니다.

---

## 2. Querydsl 기본 문법

**🎯 목표**: Querydsl 기본 문법으로 타입 안전 쿼리를 짠다.

#### 개요

이 문서는 Querydsl을 처음 접하는 개발자를 위해 **가장 자주 쓰는 기본 문법**을 정리한 자료입니다. 여기서 중요한 것은 문법을 외우는 것이 아니라, JPQL과 비교했을 때 Querydsl이 왜 읽기 쉬운지 체감하는 것입니다. 이 절부터 나오는 `queryFactory` 체인 예시는 발췌 스니펫이라, 1절 실습 환경의 조회 리포지토리 메서드 안에 넣어 실행합니다.

#### 왜 중요한가

Querydsl은 문법이 어렵다기보다, 처음에 Q 타입과 메서드 체인 형태가 낯설게 느껴집니다. 기본 문법만 익숙해지면 이후의 DTO 조회, 동적 쿼리, 페이징도 같은 패턴으로 읽히기 시작합니다.

중요한 점은 Querydsl이 SQL을 없애는 도구가 아니라, **조회 구조를 타입 안전한 코드로 표현하는 도구**라는 점입니다. 그래서 기본 문법 단계에서는 `select`, `where`, `join`, `orderBy`, `offset`, `limit`이 SQL과 어떻게 대응되는지만 정확히 잡아도 충분합니다.

#### 실습 기준: Querydsl 도입 전의 조회 코드

Querydsl 문법을 배우기 전에, 같은 조회가 Spring Data JPA + JPQL 문자열로는 어떤 모습인지 비교 기준을 `demo`에 만들어 둡니다(1절 실습 환경이 먼저 필요합니다). 참고로 실무 저장소도 아직 Querydsl 없이 이 방식이 중심입니다.

**파일**: src/main/java/dev/wonslab/demo/ch07/LoanRepository.java

```java
package dev.wonslab.demo.ch07;

import java.util.List;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.JpaSpecificationExecutor;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

public interface LoanRepository extends JpaRepository<Loan, Long>, JpaSpecificationExecutor<Loan> {

    // 특정 회원의 미반납 대출 — Querydsl 도입 전의 JPQL 문자열 방식
    @Query("SELECT l FROM Loan l WHERE l.member.id = :memberId AND l.returnDate IS NULL ORDER BY l.loanDate DESC")
    List<Loan> findByMemberIdAndReturnDateIsNull(@Param("memberId") Long memberId);

    // 회원·도서를 한 번에 읽는 fetch join — 7절 페이징 실습에서 다시 씁니다
    @Query("SELECT l FROM Loan l JOIN FETCH l.member JOIN FETCH l.book")
    List<Loan> findAllWithMemberAndBook();
}
```

```bash
./mvnw compile
```

```text
예상 결과
BUILD SUCCESS와 함께 특정 회원의 미반납 대출을 대출일 역순으로 돌려주는 조회가 demo에 생긴다.
Querydsl을 도입하면 같은 의도를 selectFrom, where, orderBy 체인으로 옮겨 적는다고 이해하면 된다.
```

#### 1. JPQL과 Querydsl 비교

성인 회원만 조회하는 같은 쿼리를 두 방식으로 나란히 봅니다. 먼저 JPQL 문자열 방식입니다.

```java
List<Member> members = em.createQuery(
        "select m from Member m where m.age > 18", Member.class)
    .getResultList();
```

같은 조회를 Querydsl로 옮기면 문자열이 사라지고 메서드 체인이 됩니다.

```java
QMember member = QMember.member;

List<Member> members = queryFactory
        .selectFrom(member)
        .where(member.age.gt(18))
        .fetch();
```

JPQL은 문자열 기반이고, Querydsl은 코드 기반입니다. 이 차이 때문에 오타와 리팩터링 대응성에서 큰 차이가 납니다.

#### 2. 가장 기본이 되는 조회

```java
QMember member = QMember.member;

Member result = queryFactory
        .selectFrom(member)
        .where(member.username.eq("member1"))
        .fetchOne();
```

- `selectFrom(member)`: `select member from Member member`와 비슷한 역할입니다.
- `where(...)`: 조건절입니다.
- `fetchOne()`: 단건 조회입니다.
#### 3. 자주 쓰는 조건식

- `eq()`: 같음
- `ne()`: 다름
- `gt()`, `goe()`: 초과, 이상
- `lt()`, `loe()`: 미만, 이하
- `between()`: 범위 조회
- `contains()`, `startsWith()`: 문자열 검색

```java
.where(member.age.between(20, 30))
.where(member.username.startsWith("mem"))
```

#### 4. 정렬과 페이징

```java
List<Member> result = queryFactory
        .selectFrom(member)
        .orderBy(member.age.desc(), member.username.asc())
        .offset(0)
        .limit(10)
        .fetch();
```

초중급 개발자 입장에서는 이 구문이 SQL의 `order by`, `offset`, `limit`과 거의 그대로 연결된다고 이해하면 됩니다.

#### 5. 조인

```java
QMember member = QMember.member;
QTeam team = QTeam.team;

List<Member> result = queryFactory
        .selectFrom(member)
        .join(member.team, team)
        .where(team.name.eq("teamA"))
        .fetch();
```

조인은 Querydsl을 쓰는 가장 큰 이유 중 하나입니다. 문자열 조인보다 훨씬 구조적으로 읽힙니다.

#### 6. 페치 조인

```java
Member findMember = queryFactory
        .selectFrom(member)
        .join(member.team, team).fetchJoin()
        .where(member.username.eq("member1"))
        .fetchOne();
```

페치 조인은 연관 엔티티를 즉시 함께 읽어와서 N+1 문제를 줄이는 데 도움을 줍니다. 다만 컬렉션 fetch join과 페이지네이션은 함께 사용할 때 주의가 필요합니다.

#### 7. 집계와 그룹화

```java
List<Tuple> result = queryFactory
        .select(team.name, member.age.avg())
        .from(member)
        .join(member.team, team)
        .groupBy(team.name)
        .fetch();
```

그룹화 결과는 `Tuple`로 많이 받지만, 실무에서는 DTO로 매핑하는 편이 더 안전합니다.

#### 8. 서브쿼리와 Case 문

```java
QMember memberSub = new QMember("memberSub");

List<Member> result = queryFactory
        .selectFrom(member)
        .where(member.age.eq(
                JPAExpressions.select(memberSub.age.max())
                        .from(memberSub)
        ))
        .fetch();
```

서브쿼리와 Case 문도 지원하지만, 너무 복잡해지면 Querydsl 자체보다 쿼리 설계가 맞는지 먼저 점검해야 합니다.

#### 자주 하는 실수

- `fetchOne()`을 여러 건 결과에 사용해서 예외를 내는 것
- `Tuple`을 서비스나 컨트롤러까지 그대로 넘기는 것
- Q 타입과 엔티티 타입을 혼동하는 것
#### 공식 문서 기준으로 더 보면 좋은 자료

- [Querydsl GitHub](https://github.com/querydsl/querydsl)
- [Spring Data JPA Reference](https://docs.spring.io/spring-data/jpa/reference/)

### ✏️ Querydsl 기본 문법 직접 해보기

단순 조건 조회를 Querydsl로 작성해 보라.

!!! example "실습 순서"

    1. **파일 생성** — 1절 실습 환경을 갖춘 `demo` 프로젝트에 `src/test/java/dev/wonslab/demo/ch07/LoanQuerydslTest.java`를 만듭니다.
    2. **뼈대 입력** — 아래 뼈대를 그대로 입력합니다.

        ```java
        package dev.wonslab.demo.ch07;

        import static org.assertj.core.api.Assertions.assertThat;

        import com.querydsl.jpa.impl.JPAQueryFactory;
        import jakarta.persistence.EntityManager;
        import org.junit.jupiter.api.Test;
        import org.springframework.beans.factory.annotation.Autowired;
        import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest; // Boot 3.x: org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest

        @DataJpaTest
        class LoanQuerydslTest {

            @Autowired
            EntityManager em;

            @Test
            void 미반납_대출을_조회한다() {
                JPAQueryFactory queryFactory = new JPAQueryFactory(em);
                // 1) Member·Book·Loan 테스트 데이터를 em.persist로 저장
                // 2) queryFactory.selectFrom(QLoan.loan).where(QLoan.loan.returnDate.isNull()).fetch() 로 조회
                // 3) 조회 건수를 assertThat(...).hasSize(...) 로 검증
            }
        }
        ```

    3. **하나씩 구현** — 주석의 과제를 한 항목씩 구현합니다.
    4. **실행·확인** — `./mvnw test -Dtest=LoanQuerydslTest` — 추가할 때마다 다시 실행해 테스트 통과를 확인합니다.

#### 정리

기본 문법 단계에서는 `select`, `where`, `join`, `orderBy`, `offset`, `limit`만 익숙해져도 충분합니다. 이 다섯 축만 잡히면 Querydsl은 갑자기 어렵지 않게 느껴집니다.

#### 한 줄 정리

Querydsl 기본 문법은 **SQL의 핵심 구조를 코드 기반으로 옮긴 형태**라고 이해하면 가장 빠릅니다.

---

## 3. Querydsl 프로젝션과 DTO 조회

**🎯 목표**: 프로젝션·DTO로 필요한 컬럼만 조회한다.

#### 개요

이 문서는 Querydsl에서 **엔티티 대신 DTO로 결과를 조회하는 방법**을 정리한 자료입니다. 실무에서는 엔티티 전체를 그대로 반환하기보다, 화면과 API에 필요한 필드만 조회하는 경우가 훨씬 많습니다.

#### 왜 중요한가

엔티티를 그대로 노출하면 조회 범위가 과해지고, 연관관계 로딩과 직렬화 이슈가 따라오기 쉽습니다. DTO 프로젝션은 조회 결과를 필요한 형태로 제한하는 가장 현실적인 방법입니다.

특히 목록 조회, 검색 결과, 관리자 화면처럼 읽기 전용 응답이 중심인 경우에는 엔티티보다 DTO 조회가 훨씬 자연스러운 경우가 많습니다. 반대로 변경을 위해 엔티티 상태를 다뤄야 하는 명령 흐름에서는 엔티티 조회가 더 적합할 수 있습니다.

#### 현재 저장소에서 먼저 구분할 것

Spring Data JPA 공식 문서만으로도 인터페이스 기반 프로젝션, DTO 생성자 프로젝션, 동적 프로젝션, `Page`/`Slice` 조회가 가능합니다. 따라서 **DTO 조회 = 반드시 Querydsl**은 아닙니다.

참고로 실무 저장소는 Querydsl DTO 프로젝션 없이, 리포지토리에서 엔티티와 스칼라 값을 조회하는 구조가 중심입니다.

**참고 코드** — 실무 저장소의 스칼라 조회 예시입니다. `totalAmount` 같은 임베디드 금액 타입에 기대는 코드라 `demo`에 만드는 실습 파일은 아닙니다.

```java
public interface OrderRepository extends JpaRepository<Order, Long> {

    @Query("SELECT COALESCE(SUM(o.totalAmount.amount - COALESCE(o.discountAmount.amount, 0)), 0) FROM Order o WHERE o.status <> :excludeStatus")
    BigDecimal calculateTotalRevenue(@Param("excludeStatus") OrderStatus excludeStatus);
}
```

```text
예상 결과
주문 엔티티 목록이 아니라 취소 상태를 제외한 총 매출 합계 한 값이 반환된다.
실무 저장소는 이런 스칼라 조회를 Spring Data JPA + JPQL로 처리하고 있다.
```

Querydsl 프로젝션은 조회 모델이 더 복잡해질 때 선택하는 확장 카드로 이해하는 편이 정확합니다.

#### 1. 단일 필드 조회

```java
List<String> result = queryFactory
        .select(member.username)
        .from(member)
        .fetch();
```

이 방식은 가장 단순하지만, 필드가 두 개 이상이면 구조화된 반환 타입이 필요해집니다.

#### 2. Tuple 조회

```java
List<Tuple> result = queryFactory
        .select(member.username, member.age)
        .from(member)
        .fetch();
```

`Tuple`은 Querydsl 내부에서는 편하지만, 서비스 계층 바깥으로 넘기기에는 적합하지 않습니다.

#### 3. DTO 조회 방식

##### `Projections.bean`

```java
List<MemberDto> result = queryFactory
        .select(Projections.bean(MemberDto.class,
                member.username,
                member.age))
        .from(member)
        .fetch();
```

Setter 기반 주입입니다.

##### `Projections.fields`

```java
List<MemberDto> result = queryFactory
        .select(Projections.fields(MemberDto.class,
                member.username,
                member.age))
        .from(member)
        .fetch();
```

필드 직접 주입 방식입니다.

##### `Projections.constructor`

```java
List<MemberDto> result = queryFactory
        .select(Projections.constructor(MemberDto.class,
                member.username,
                member.age))
        .from(member)
        .fetch();
```

생성자 기반이지만, 컴파일 시점에 타입 불일치를 완전히 잡아주지는 못합니다.

#### 4. 필드명이 다를 때

```java
List<UserDto> result = queryFactory
        .select(Projections.fields(UserDto.class,
                member.username.as("name")))
        .from(member)
        .fetch();
```

DTO 필드명과 엔티티 필드명이 다르면 `as()`로 맞춰줘야 합니다.

#### 5. `@QueryProjection`

**참고 코드** — `@QueryProjection`을 붙인 DTO의 형태 예시입니다. 실제로 쓰려면 컴파일 후 생성되는 `QMemberDto`까지 필요합니다.

```java
public class MemberDto {
    private final String username;
    private final int age;

    @QueryProjection
    public MemberDto(String username, int age) {
        this.username = username;
        this.age = age;
    }
}
```

```java
List<MemberDto> result = queryFactory
        .select(new QMemberDto(member.username, member.age))
        .from(member)
        .fetch();
```

이 방식은 타입 안전성이 높지만, DTO가 Querydsl에 의존하게 됩니다.

#### 6. 어떤 방식을 선택할까

- 단순 조회: `fields` 또는 `constructor`
- 타입 안정성 중시: `@QueryProjection`
- 외부 라이브러리 의존 최소화: `constructor`
정답은 하나가 아니라, 팀의 기준과 DTO 관리 방식에 따라 달라집니다.

책 기준으로는 아래처럼 정리해두면 판단이 쉬워집니다.

- 빠르게 읽히는 조회 모델이 필요하다: DTO 프로젝션
- 엔티티 변경이 이어지는 흐름이다: 엔티티 조회
- DTO가 Querydsl 의존을 가져도 괜찮고 컴파일 안정성이 더 중요하다: `@QueryProjection`
- DTO를 순수하게 유지하고 싶다: `constructor` 또는 `fields`
#### 자주 하는 실수

- `Tuple`을 컨트롤러까지 그대로 반환하는 것
- DTO 필드명과 별칭을 맞추지 않는 것
- 엔티티 조회와 DTO 조회의 목적을 혼동하는 것
#### 실무 연결 포인트

목록 API, 검색 결과, 관리자 화면 조회는 대부분 DTO 프로젝션과 잘 맞습니다. 반대로 엔티티 변경을 동반하는 명령 처리에서는 엔티티 조회가 더 자연스러운 경우가 많습니다.

#### 공식 문서 기준으로 더 보면 좋은 자료

- [Querydsl GitHub](https://github.com/querydsl/querydsl)
- [Spring Data JPA Reference](https://docs.spring.io/spring-data/jpa/reference/)

### ✏️ Querydsl 프로젝션과 DTO 조회 직접 해보기

엔티티 전체 대신 DTO 두 필드만 조회하는 Querydsl 쿼리를 작성하라.

!!! example "실습 순서"

    1. **파일 생성** — `demo` 프로젝트에 `src/main/java/dev/wonslab/demo/ch07/LoanSummary.java`를 만듭니다.
    2. **뼈대 입력** — 아래 뼈대를 그대로 입력합니다.

        ```java
        package dev.wonslab.demo.ch07;

        import java.time.LocalDate;

        public record LoanSummary(Long id, LocalDate loanDate) {
            // 1) Projections.constructor(LoanSummary.class, loan.id, loan.loanDate) 와 필드 순서·타입을 맞춘다
        }
        ```

    3. **수정** — 2절에서 만든 `LoanQuerydslTest.java`에 `Projections.constructor(LoanSummary.class, ...)`로 두 필드만 조회하는 테스트 메서드를 추가합니다.
    4. **재실행** — `./mvnw test -Dtest=LoanQuerydslTest` — 새 테스트까지 통과하는지 확인합니다.

#### 정리

DTO 조회는 Querydsl의 실전 활용에서 매우 중요한 축입니다. 조회 모델과 도메인 모델을 분리하면 API와 화면 요구사항에 더 유연하게 대응할 수 있습니다.

#### 한 줄 정리

Querydsl 프로젝션은 **필요한 데이터만 안전하게 조회해 DTO로 반환하기 위한 핵심 기법**입니다.

---

## 4. Querydsl 동적 쿼리와 조건 조합

**🎯 목표**: 동적 쿼리와 조건 조합을 구현한다.

### 개요
이 문서는 Querydsl에서 **동적 쿼리를 어떻게 읽기 좋게 구성할 것인가**를 정리한 자료입니다. 실제 검색 API는 조건이 고정되어 있지 않기 때문에, Querydsl의 진짜 가치는 동적 조건 조합에서 더 크게 드러납니다.

### 왜 중요한가
단순 조회는 JPA 메서드 쿼리로도 충분할 때가 많습니다. 하지만 조건이 늘어나고, 일부 조건만 선택적으로 들어오는 순간 코드가 급격히 복잡해집니다. 이때 Querydsl은 구조를 정리하는 데 매우 유용합니다.
실무에서 진짜 어려운 것은 문법보다도, 조건을 어디까지 메서드로 나눌지, 어떤 조건을 검색 DTO에 묶을지, Querydsl 타입을 어느 계층까지 노출할지 판단하는 일입니다.

### 실습 기준에서 먼저 보는 축
`demo`에 만든 `LoanRepository`(2절)와 곧 만들 `MemberRepository`(6절)는 `JpaSpecificationExecutor`를 확장합니다. 즉 동적 검색을 받아들일 진입점은 이미 Spring Data JPA 쪽에 열려 있습니다. 참고로 실무 저장소의 `BookRepository`도 같은 모양입니다.

**참고 코드** — 실무 저장소의 진입점 예시입니다.
```java
public interface BookRepository extends JpaRepository<Book, Long>, JpaSpecificationExecutor<Book> {
}
```
```text
예상 결과
제목, 저자, 가격, 대출 가능 여부처럼 선택적으로 들어오는 조건이 많아지면 Specification 또는 별도 조회 리포지토리로 확장할 수 있다.
Querydsl 조건 메서드 조합으로 가기 전, 동적 조회의 1차 선택지는 Spring Data JPA Specification이다.
```
그래서 이 문서는 **현재 구현 설명**보다는 **Querydsl 도입 시 조건 조합을 어떻게 설계할지**를 미리 배우는 장으로 읽는 편이 정확합니다.

### 1. `BooleanBuilder` 방식
`BooleanBuilder`는 조건식을 차곡차곡 담아 두었다가 한 번에 `where`에 넘기는 Querydsl의 조건 조립 객체입니다. 값이 들어온 조건만 `and`로 쌓습니다.
```java
public List<Member> search(String usernameCond, Integer ageCond) {
    BooleanBuilder builder = new BooleanBuilder();

    if (usernameCond != null) {
        builder.and(member.username.eq(usernameCond));
    }
    if (ageCond != null) {
        builder.and(member.age.eq(ageCond));
    }

    return queryFactory
            .selectFrom(member)
            .where(builder)
            .fetch();
}
```
가장 직관적인 방식이지만, 조건이 많아질수록 메서드가 비대해질 수 있습니다.

### 2. `BooleanExpression` 분리 방식
조건 하나를 `BooleanExpression`(조건식 타입)을 돌려주는 메서드 하나로 분리하고, `where(...)`에 나열하는 방식입니다. Querydsl의 `where`는 `null` 인자를 무시하므로, 조건이 비었을 때 `null`을 돌려주기만 하면 동적 조합이 됩니다.
```java
public List<Member> search(String usernameCond, Integer ageCond) {
    return queryFactory
            .selectFrom(member)
            .where(usernameEq(usernameCond), ageEq(ageCond))
            .fetch();
}

private BooleanExpression usernameEq(String usernameCond) {
    return usernameCond != null ? member.username.eq(usernameCond) : null;
}

private BooleanExpression ageEq(Integer ageCond) {
    return ageCond != null ? member.age.eq(ageCond) : null;
}
```
이 방식은 조건을 메서드로 분리할 수 있어 재사용성과 가독성이 훨씬 좋습니다.

### 3. 조건 메서드를 조합하는 방법
```java
private BooleanExpression usernameEq(String usernameCond) {
    return hasText(usernameCond) ? member.username.eq(usernameCond) : null;
}

private BooleanExpression ageBetween(Integer ageGoe, Integer ageLoe) {
    if (ageGoe == null || ageLoe == null) {
        return null;
    }
    return member.age.between(ageGoe, ageLoe);
}
```
조건 메서드가 잘 정리되면 검색 API도 훨씬 읽기 쉬워집니다.

### 4. 검색 조건 DTO와 함께 쓰기
```java
public List<Member> search(MemberSearchCondition condition) {
    return queryFactory
            .selectFrom(member)
            .where(
                    usernameEq(condition.getUsername()),
                    ageGoe(condition.getAgeGoe()),
                    ageLoe(condition.getAgeLoe())
            )
            .fetch();
}
```
실무에서는 개별 파라미터보다 검색 조건 DTO를 사용하는 편이 유지보수에 유리합니다.

### 5. 어떤 방식을 더 추천하는가
- 조건이 적고 단순할 때: `BooleanBuilder`
- 조건이 많고 재사용해야 할 때: `BooleanExpression` 분리 방식
초중급 개발자 기준으로는 결국 **조건 메서드 분리 방식**에 익숙해지는 것이 더 중요합니다.
이때 기준을 하나 더 두면 좋습니다.

- 서비스 계층은 검색 조건 DTO를 넘깁니다.
- Querydsl 전용 `BooleanExpression` 조합은 조회 리포지토리 안에 둡니다.
이렇게 나누면 서비스는 비즈니스 흐름에 집중하고, 조회 기술 세부사항은 리포지토리에 가둘 수 있습니다.

### 자주 하는 실수
- 조건 메서드가 너무 많아져 오히려 추적이 어려워지는 것
- null 처리 기준이 메서드마다 달라지는 것
- 동적 쿼리를 서비스 계층까지 끌고 가는 것

### 실무 연결 포인트
관리자 검색, 회원 목록 필터, 주문 조회, 도서 검색처럼 조건이 많고 조합이 바뀌는 조회는 대부분 이 패턴으로 정리할 수 있습니다.

### 공식 문서 기준으로 더 보면 좋은 자료
- [Querydsl GitHub](https://github.com/querydsl/querydsl)
- [Spring Data JPA Reference](https://docs.spring.io/spring-data/jpa/reference/)

### 정리
동적 쿼리의 핵심은 Querydsl 문법이 아니라, 조건을 어떻게 분해해서 읽기 좋게 구성할 것인가에 있습니다. 코드가 길어져도 조건의 의도가 보이면 유지보수는 훨씬 쉬워집니다.

### 한 줄 정리
Querydsl 동적 쿼리는 **조건을 메서드 단위로 잘게 나누어 조합하는 방식**으로 읽기 쉽게 만드는 것이 핵심입니다.

### ✏️ Querydsl 동적 쿼리와 조건 조합 직접 해보기

검색 조건이 있을 때만 where에 붙는 동적 쿼리를 작성하라.

!!! example "실습 순서"

    1. **파일 열기** — `demo` 프로젝트의 2절에서 만든 `LoanQuerydslTest.java`를 엽니다.
    2. **수정** — null이면 무시되는 `BooleanExpression` 조건 메서드 두 개(예: 회원명 조건·미반납 조건)를 추가하고, `where(...)`에 조합하는 테스트 메서드를 만듭니다.
    3. **재실행** — `./mvnw test -Dtest=LoanQuerydslTest` — 조건 인자를 null로 바꿔가며 결과 건수가 달라지는지 확인합니다.

---

## 5. Spring Data JPA와 Querydsl 통합 전략

**🎯 목표**: Spring Data JPA와 Querydsl을 통합한다.

### 개요

이 문서는 Spring Data JPA와 Querydsl을 함께 사용할 때 **어디까지를 기본 리포지토리에 맡기고, 어디서부터 조회 전용 설계를 분리할지** 정리한 가이드입니다. 핵심은 기능 비교가 아니라 **역할 분담 기준**을 세우는 것입니다.

#### 이 문서의 역할

앞선 문서에서 Querydsl 문법, DTO 조회, 동적 조건 조합을 다뤘다면, 이제는 그것을 실제 프로젝트 구조 안에 어떻게 배치할지를 결정해야 합니다. 책 기준으로 이 문서는 `문법` 다음, `조회 리포지토리 설계` 직전의 연결 문서입니다.

#### 1. 역할을 먼저 나눕니다

Spring Data JPA와 Querydsl은 경쟁 관계가 아니라 역할 분담 관계로 보는 편이 자연스럽습니다.

- Spring Data JPA: 기본 CRUD, 단건 조회, 단순한 조건 조회
- Querydsl: 동적 검색, 여러 엔티티 조인, 목록 API, DTO 프로젝션, 복잡한 정렬과 페이지 조회
기준은 단순합니다. **애그리거트(함께 생성·수정되는 엔티티 묶음, 예: 주문과 주문 항목)의 생애주기를 다루는 작업**은 JPA 리포지토리가 맡고, **읽기 모델을 조립하는 작업**은 Querydsl 쿼리 쪽으로 보냅니다.

#### 참고 — 실무 저장소는 어디까지 와 있는가

실무 저장소는 이미 Spring Data JPA 구조를 적극적으로 사용하고 있습니다.

- `BookRepository`, `MemberRepository`, `LoanRepository` 등이 `JpaRepository`를 확장합니다.
- 일부 리포지토리는 `JpaSpecificationExecutor`도 함께 사용합니다.
- 단순 조회와 복합 조회는 메서드 이름 기반 쿼리와 `@Query`로 구성되어 있습니다.
반면 Querydsl fragment나 `JPAQueryFactory` 기반 구현은 아직 없습니다. 따라서 이 문서는 "현재 코드 설명"이라기보다, **현재 JPA 구조를 앞으로 어떻게 확장할 수 있는지 보여주는 설계 문서**에 가깝습니다.

#### 2. 기본 리포지토리와 조회 전용 Fragment를 함께 둡니다

Spring Data JPA 공식 문서와 실무 관점에서 보면, Querydsl을 붙일 때는 기본 리포지토리와 조회 전용 fragment를 분리하는 편이 읽기 쉽습니다.

**참고 코드** — 구조 미리보기입니다. 세 타입을 실제 파일로 나눠 만드는 실습은 6절에서 진행합니다.

```java
public interface MemberRepository extends JpaRepository<Member, Long>, MemberQueryRepository {
}

public interface MemberQueryRepository {
    Page<MemberListItem> search(MemberSearchCondition condition, Pageable pageable);
}

@Repository
public class MemberQueryRepositoryImpl implements MemberQueryRepository {

    private final JPAQueryFactory queryFactory;

    public MemberQueryRepositoryImpl(JPAQueryFactory queryFactory) {
        this.queryFactory = queryFactory;
    }

    @Override
    public Page<MemberListItem> search(MemberSearchCondition condition, Pageable pageable) {
        // Querydsl 조회 구현
        return Page.empty(pageable);
    }
}
```

이 구조는 **도입 이후의 권장 방향**입니다. 실무 저장소의 실제 구조는 아직 여기에 도달해 있지 않고, 아래에 더 가깝습니다.

**참고 코드** — 실무 저장소의 현재 단계 예시입니다.

```java
public interface MemberRepository extends JpaRepository<Member, Long>, JpaSpecificationExecutor<Member> {
    Optional<Member> findByEmail(String email);
    List<Member> findByNameContainingIgnoreCase(String name);
}
```

즉, 실무 저장소는 Spring Data JPA 기본 리포지토리와 메서드 쿼리, `@Query`, Specification 기반 동적 조건 쪽에 서 있고, Querydsl fragment 구조는 이후 확장안으로 보는 편이 정확합니다.

이 구조의 장점은 세 가지입니다.

- 기본 저장 기능과 조회 전용 로직의 책임이 섞이지 않습니다.
- 서비스 계층이 Querydsl 세부 구현에 덜 의존합니다.
- 목록 API가 복잡해져도 조회 모델을 별도 진화시키기 쉽습니다.
#### 3. `QuerydslPredicateExecutor`는 기본 해법이 아닙니다

간단한 데모에서는 편해 보이지만, 책 원고 기준에서는 기본 권장안으로 두기 어렵습니다.

이유는 다음과 같습니다.

- 조인과 DTO 프로젝션 제어가 약합니다.
- 실제 검색 화면에서 필요한 조건 조합을 세밀하게 표현하기 어렵습니다.
- count 쿼리 분리나 목록 응답 최적화 같은 실무 제어가 제한됩니다.
- API 요구사항이 바뀔수록 Predicate 조립이 서비스나 컨트롤러로 새기 쉽습니다.
즉, `PredicateExecutor`는 간단한 필터에는 쓸 수 있어도, **실무 검색 설계의 기본값**으로 두기에는 약합니다.

#### 4. 서비스 계층은 쿼리를 조립하지 않습니다

복잡한 조회가 생겼다고 해서 서비스 계층에 `BooleanBuilder`, `where()` 조립 코드를 쌓기 시작하면 구조가 금방 흐려집니다.

서비스 계층의 역할은 다음 쪽에 더 가깝습니다.

- 유스케이스를 조합합니다.
- 트랜잭션 경계를 관리합니다.
- 입력 조건을 검증하고 조회 리포지토리에 전달합니다.
반대로 아래 작업은 조회 전용 리포지토리 쪽으로 보내는 편이 낫습니다.

- 어떤 조인을 사용할지 결정
- 엔티티 대신 어떤 DTO를 반환할지 결정
- count 쿼리를 어떻게 분리할지 결정
- 페이징과 정렬 전략 결정
#### 5. 실무 권장 조합

출판 기준에서 가장 안정적인 기본 조합은 아래와 같습니다.

- `JpaRepository`: 저장, 수정, 삭제, 단건 조회
- Querydsl fragment: 검색, 목록, 조인, 페이징
- DTO projection: API 응답 모델
이 조합이 좋은 이유는 **쓰기 모델과 읽기 모델의 관심사를 최소한으로 분리**하기 때문입니다. 명령(쓰기)과 조회(읽기) 모델을 아예 갈라 두는 설계 기법인 CQRS를 과하게 도입하지 않아도, 읽기 복잡도가 높아지는 지점에서 구조가 버텨 줍니다.

#### 6. 언제 `@Query`로 충분한가

모든 조회를 Querydsl로 옮길 필요는 없습니다. 아래 정도면 `@Query`나 쿼리 메서드로도 충분합니다.

- 단일 엔티티 중심의 단순 조회
- 조건이 거의 고정된 조회
- 조인 수가 적고 응답 형태가 안정적인 경우
반대로 아래부터는 Querydsl이 더 자연스럽습니다.

- 조건이 화면 입력에 따라 달라짐
- 정렬, 검색, 범위 조건이 함께 붙음
- 목록 API와 count 최적화가 중요함
- 엔티티가 아니라 DTO 조회가 중심임
#### 7. 추천 구조 예시

패키지 이름은 프로젝트마다 다를 수 있지만, 책임 분리는 비슷하게 가져가는 편이 좋습니다.

```text
repository/
  MemberRepository.java
  MemberQueryRepository.java
  MemberQueryRepositoryImpl.java
application/
  dto/
    MemberSearchCondition.java
    MemberListItem.java
```

핵심은 **리포지토리 인터페이스는 도메인에 가깝게, 구현은 조회 기술에 가깝게** 두는 것입니다.

#### 자주 하는 실수

- Querydsl을 붙였는데도 서비스 계층에 조회 로직을 쌓는 것
- 모든 조회를 엔티티 반환으로 통일하는 것
- `PredicateExecutor` 하나로 검색 API를 끝내려는 것
- CRUD 리포지토리와 목록 조회 리포지토리의 책임을 구분하지 않는 것
#### 공식 문서

- [Spring Data JPA Reference](https://docs.spring.io/spring-data/jpa/reference/)
- [Spring Data JPA - Custom Repository Implementations](https://docs.spring.io/spring-data/jpa/reference/repositories/custom-implementations.html)
- [Spring Data JPA - Projections](https://docs.spring.io/spring-data/jpa/reference/repositories/projections.html)
- [Querydsl GitHub](https://github.com/querydsl/querydsl)

### ✏️ Spring Data JPA와 Querydsl 통합 전략 직접 해보기

커스텀 리포지토리에 Querydsl 메서드를 추가해 보라. fragment 파일들은 6절에서 `demo`에 만드니 6절을 마친 뒤 진행합니다.

!!! example "실습 순서"

    1. **파일 열기** — `demo` 프로젝트의 6절에서 만드는 `MemberQueryRepositoryImpl.java`를 엽니다.
    2. **수정** — 조회 메서드 하나(예: 팀 이름으로 회원 수를 세는 메서드)를 `MemberQueryRepository` 인터페이스와 구현체에 추가합니다.
    3. **재실행** — `./mvnw test -Dtest=MemberQueryRepositoryTest` — 컴파일과 기존 테스트 통과를 확인합니다.

#### 정리

Spring Data JPA와 Querydsl을 함께 쓸 때 핵심은 "둘 다 쓴다"가 아니라 **무엇을 어느 계층에 맡길지 먼저 결정하는 것**입니다. CRUD는 기본 리포지토리에 남기고, 검색과 목록은 조회 전용 Querydsl fragment로 분리하는 편이 가장 오래 버팁니다.

#### 한 줄 정리

Spring Data JPA와 Querydsl은 **기본 저장 작업과 복잡한 조회를 분리할 때 가장 잘 맞는 조합**입니다.

---

## 6. Querydsl 조회 리포지토리 설계

**🎯 목표**: 조회 전용 리포지토리를 설계한다.

### 개요

이 문서는 Querydsl을 사용할 때 **조회 전용 리포지토리의 인터페이스를 어떻게 만들고, API와 어떤 경계로 연결할지** 정리한 가이드입니다. 핵심은 Querydsl 문법이 아니라 **조회 모델의 표면을 설계하는 것**입니다.

#### 이 문서의 역할

앞 문서에서 Spring Data JPA와 Querydsl의 역할 분담을 정했다면, 이제는 그 결정을 실제 메서드와 DTO 형태로 드러내야 합니다. 책 기준으로 이 문서는 `통합 전략` 다음, `페이징과 성능` 직전의 설계 문서입니다.

#### 실습 기준에서 읽는 법

먼저 조회 전용 리포지토리를 나누기 **전 단계**를 `demo`에 만듭니다. 메서드 쿼리와 `JpaSpecificationExecutor`를 한 인터페이스에 섞어 쓰는 Spring Data JPA 리포지토리입니다. (실무 저장소도 아직 이 단계에 서 있습니다.)

**파일**: src/main/java/dev/wonslab/demo/ch07/MemberRepository.java

```java
package dev.wonslab.demo.ch07;

import java.util.List;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.JpaSpecificationExecutor;

public interface MemberRepository extends JpaRepository<Member, Long>, JpaSpecificationExecutor<Member> {

    List<Member> findByMembershipTypeAndUsernameContainingIgnoreCase(Member.MembershipType membershipType, String username);
}
```

```text
예상 결과
회원 유형과 이름 조건을 조합한 조회가 Spring Data JPA 리포지토리 한 곳에서 처리된다.
이 문서의 나머지는 조회 복잡도가 더 커졌을 때의 다음 구조를 설명한다.
```

검색, 목록, 통계 API가 더 늘어나면 그때 Querydsl fragment 또는 조회 전용 리포지토리 분리가 자연스러운 다음 단계가 됩니다. 아래에서 그 다음 단계를 실제 파일로 만들어 봅니다.

#### 1. 조회 전용 리포지토리를 두는 이유

검색 API가 복잡해질수록 서비스 계층에 쿼리 상세가 새어 나오기 쉽습니다. 이때 조회 전용 리포지토리를 두면 책임이 선명해집니다.

- 서비스: 유스케이스 조합, 검증, 트랜잭션 경계
- 조회 리포지토리: 조인, 조건 조합, projection, 페이징
- 컨트롤러: 요청을 DTO로 받고 응답을 반환
즉, Querydsl을 직접 노출하지 않고 **조회 요구사항을 하나의 읽기 전용 경계**로 감싸는 것이 목적입니다.

#### 2. 입력 DTO와 출력 DTO를 분리합니다

조회 API 설계에서 가장 먼저 정리해야 할 것은 메서드 이름보다 데이터 형태입니다.

**파일**: src/main/java/dev/wonslab/demo/ch07/MemberSearchCondition.java

```java
package dev.wonslab.demo.ch07;

public record MemberSearchCondition(
        String username,
        String teamName,
        Integer ageGoe,
        Integer ageLoe
) {
}
```

**파일**: src/main/java/dev/wonslab/demo/ch07/MemberListItem.java

```java
package dev.wonslab.demo.ch07;

public record MemberListItem(
        Long memberId,
        String username,
        int age,
        String teamName
) {
}
```

검색 조건과 응답 모델을 분리하면 아래 장점이 생깁니다.

- API 요구사항이 엔티티 구조에 덜 끌려갑니다.
- 조회 조건이 늘어나도 서비스 메서드 시그니처가 덜 무너집니다.
- 목록, 상세, 통계 응답을 목적별로 나누기 쉬워집니다.
#### 3. 리포지토리 인터페이스는 Querydsl 세부사항을 숨깁니다

조회 전용 리포지토리는 `BooleanBuilder`, `JPAQuery`, `Tuple` 같은 구현 세부를 바깥으로 새기지 않는 편이 좋습니다.

**파일**: src/main/java/dev/wonslab/demo/ch07/MemberQueryRepository.java

```java
package dev.wonslab.demo.ch07;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;

public interface MemberQueryRepository {

    Page<MemberListItem> search(MemberSearchCondition condition, Pageable pageable);
}
```

좋은 인터페이스의 기준은 단순합니다.

- 입력은 조건 객체와 페이징 정보
- 출력은 DTO, `Page`, `Slice`, `Optional`
- Querydsl 타입은 구현 내부에만 존재
상세 조회가 필요해지면 `Optional<MemberDetailItem> findDetail(Long memberId)`처럼 응답 목적별 메서드를 추가합니다(응답 DTO도 목적별로 따로 둡니다). 이 원칙을 지키면 나중에 조회 전략이 바뀌어도 서비스와 컨트롤러 수정 범위를 줄일 수 있습니다.

#### 4. 구현은 목록 API 목적에 맞게 작성합니다

Q타입은 정적 필드를 static import로 가져오면 체인이 짧아집니다. 조건 메서드는 4절에서 다룬 `BooleanExpression` 분리 방식 그대로입니다 — null을 돌려주면 `where`가 그 조건을 무시합니다.

**파일**: src/main/java/dev/wonslab/demo/ch07/MemberQueryRepositoryImpl.java

```java
package dev.wonslab.demo.ch07;

import static dev.wonslab.demo.ch07.QMember.member;
import static dev.wonslab.demo.ch07.QTeam.team;

import com.querydsl.core.types.Projections;
import com.querydsl.core.types.dsl.BooleanExpression;
import com.querydsl.jpa.impl.JPAQueryFactory;
import java.util.List;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Repository;
import org.springframework.util.StringUtils;

@Repository
public class MemberQueryRepositoryImpl implements MemberQueryRepository {

    private final JPAQueryFactory queryFactory;

    public MemberQueryRepositoryImpl(JPAQueryFactory queryFactory) {
        this.queryFactory = queryFactory;
    }

    @Override
    public Page<MemberListItem> search(MemberSearchCondition condition, Pageable pageable) {
        List<MemberListItem> content = queryFactory
                .select(Projections.constructor(MemberListItem.class,
                        member.id,
                        member.username,
                        member.age,
                        team.name))
                .from(member)
                .leftJoin(member.team, team)
                .where(
                        usernameEq(condition.username()),
                        teamNameEq(condition.teamName()),
                        ageGoe(condition.ageGoe()),
                        ageLoe(condition.ageLoe())
                )
                .offset(pageable.getOffset())
                .limit(pageable.getPageSize())
                .fetch();

        Long total = queryFactory
                .select(member.count())
                .from(member)
                .leftJoin(member.team, team)
                .where(
                        usernameEq(condition.username()),
                        teamNameEq(condition.teamName()),
                        ageGoe(condition.ageGoe()),
                        ageLoe(condition.ageLoe())
                )
                .fetchOne();

        return new PageImpl<>(content, pageable, total == null ? 0L : total);
    }

    private BooleanExpression usernameEq(String username) {
        return StringUtils.hasText(username) ? member.username.eq(username) : null;
    }

    private BooleanExpression teamNameEq(String teamName) {
        return StringUtils.hasText(teamName) ? team.name.eq(teamName) : null;
    }

    private BooleanExpression ageGoe(Integer ageGoe) {
        return ageGoe != null ? member.age.goe(ageGoe) : null;
    }

    private BooleanExpression ageLoe(Integer ageLoe) {
        return ageLoe != null ? member.age.loe(ageLoe) : null;
    }
}
```

핵심은 "Querydsl을 썼다"가 아니라 **목록 API가 필요로 하는 응답 모양과 페이징 규칙을 리포지토리 구현 안에서 완결**하는 것입니다.

#### 5. 컨트롤러와 서비스는 얇게 유지합니다

**참고 코드** — 컨트롤러·서비스까지 `demo`에 이어 만들어도 됩니다(Lombok은 6.1 의존성에 이미 포함). 실행 확인은 아래 테스트로 대신합니다.

```java
@RestController
@RequiredArgsConstructor
public class MemberController {

    private final MemberQueryService memberQueryService;

    @GetMapping("/members")
    public Page<MemberListItem> searchMembers(MemberSearchCondition condition, Pageable pageable) {
        return memberQueryService.search(condition, pageable);
    }
}
```

> **`Page`를 그대로 응답할 때**: Spring Data 3.3부터 페이지 직렬화 모드를 고를 수 있습니다. 모드가 `DIRECT`이면 `PageImpl`을 그대로 JSON으로 만들고, 그 JSON 구조는 버전이 바뀌어도 유지된다는 보장이 없어 경고 로그가 남습니다. 실무 API라면 `spring.data.web.pageable.serialization-mode=via-dto`(또는 `@EnableSpringDataWebSupport(pageSerializationMode = VIA_DTO)`)로 `PagedModel` 형태를 쓰거나, 응답용 DTO로 감싸서 반환합니다. 이 절은 조회 구조 설명이 목적이라 `Page`를 그대로 둡니다.

```java
@Service
@RequiredArgsConstructor
public class MemberQueryService {

    private final MemberQueryRepository memberQueryRepository;

    @Transactional(readOnly = true)
    public Page<MemberListItem> search(MemberSearchCondition condition, Pageable pageable) {
        return memberQueryRepository.search(condition, pageable);
    }
}
```

여기서 서비스는 쿼리 문장을 조립하지 않습니다. 조회 리포지토리가 읽기 모델을 담당하고, 서비스는 유스케이스 경계만 유지합니다.

#### 실습: 테스트로 실행해 봅니다

위에서 만든 검색 리포지토리를 `@DataJpaTest`로 돌려 봅니다. `@DataJpaTest`는 JPA 계층만 띄우는 슬라이스 테스트라 커스텀 `@Repository` 구현체를 자동으로 올리지 않으므로, `EntityManager`로 직접 조립합니다.

**파일**: src/test/java/dev/wonslab/demo/ch07/MemberQueryRepositoryTest.java

```java
package dev.wonslab.demo.ch07;

import static org.assertj.core.api.Assertions.assertThat;

import com.querydsl.jpa.impl.JPAQueryFactory;
import jakarta.persistence.EntityManager;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest; // Boot 3.x: org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;

@DataJpaTest
class MemberQueryRepositoryTest {

    @Autowired
    EntityManager em;

    @Test
    void 팀과_나이_조건으로_회원을_검색한다() {
        Team teamA = new Team("teamA");
        em.persist(teamA);
        em.persist(new Member("member1", 25, teamA));
        em.persist(new Member("member2", 40, teamA));

        MemberQueryRepository repository = new MemberQueryRepositoryImpl(new JPAQueryFactory(em));

        Page<MemberListItem> result = repository.search(
                new MemberSearchCondition(null, "teamA", 20, 30),
                PageRequest.of(0, 10));

        assertThat(result.getTotalElements()).isEqualTo(1);
        assertThat(result.getContent().get(0).username()).isEqualTo("member1");
    }
}
```

```bash
./mvnw test -Dtest=MemberQueryRepositoryTest
```

```text
예상 결과
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
나이 20~30 조건에 걸리는 member1 한 명만 검색된다.
```

#### 6. 목록, 상세, 통계는 같은 방식으로 다루지 않습니다

출판 기준에서는 조회 API를 한 덩어리로 보지 않는 편이 중요합니다.

- 목록 API: DTO projection + 페이징
- 상세 API: 필요한 경우 fetch join 또는 전용 DTO
- 통계 API: 집계 쿼리 전용 메서드
이 구분이 있어야 나중에 `Page`, `Slice`, count 분리, N+1 대응 전략도 자연스럽게 따라옵니다.

#### 7. 메서드 수보다 응답 목적을 먼저 봅니다

`findAll`, `search`, `searchByCondition`, `findList`처럼 이름만 늘리는 것은 큰 도움이 되지 않습니다. 더 중요한 것은 아래 질문입니다.

- 이 API는 목록인가 상세인가
- 엔티티가 필요한가 DTO면 충분한가
- 전체 개수가 필요한가, 다음 페이지 존재 여부만 알면 되는가
- 정렬 기준은 무엇인가
즉, 조회 전용 리포지토리 설계의 핵심은 메서드 개수보다 **읽기 요구사항을 명시적으로 드러내는 것**입니다.

#### 자주 하는 실수

- 조회 로직을 서비스 계층에 직접 작성하는 것
- 엔티티를 그대로 응답 DTO처럼 사용하는 것
- 검색 조건 객체 없이 파라미터를 계속 늘리는 것
- 목록 API와 상세 API를 같은 조회 메서드로 처리하려는 것
- Querydsl 타입을 인터페이스 바깥으로 노출하는 것
#### 공식 문서

- [Spring Data JPA Reference](https://docs.spring.io/spring-data/jpa/reference/)
- [Spring Data JPA - Custom Repository Implementations](https://docs.spring.io/spring-data/jpa/reference/repositories/custom-implementations.html)
- [Spring Data JPA - Projections](https://docs.spring.io/spring-data/jpa/reference/repositories/projections.html)
- [Querydsl GitHub](https://github.com/querydsl/querydsl)

### ✏️ Querydsl 조회 리포지토리 설계 직접 해보기

조회 책임을 분리한 리포지토리 인터페이스를 설계하라. 위 `MemberQueryRepository.java`·`MemberQueryRepositoryImpl.java` 구조를 `Loan`에 적용합니다.

!!! example "실습 순서"

    1. **파일 생성** — `demo` 프로젝트에 `src/main/java/dev/wonslab/demo/ch07/LoanQueryRepository.java`와 `src/main/java/dev/wonslab/demo/ch07/LoanQueryRepositoryImpl.java`를 만듭니다.
    2. **뼈대 입력** — 아래 뼈대 두 개를 그대로 입력합니다.

        **파일**: `src/main/java/dev/wonslab/demo/ch07/LoanQueryRepository.java`

        ```java
        package dev.wonslab.demo.ch07;

        public interface LoanQueryRepository {
            // 1) 미반납 대출 목록을 돌려주는 메서드 시그니처 선언 — List<Loan> searchUnreturned() 처럼 Querydsl 타입 노출 없이
        }
        ```

        **파일**: `src/main/java/dev/wonslab/demo/ch07/LoanQueryRepositoryImpl.java`

        ```java
        package dev.wonslab.demo.ch07;

        import com.querydsl.jpa.impl.JPAQueryFactory;
        import org.springframework.stereotype.Repository;

        @Repository
        public class LoanQueryRepositoryImpl implements LoanQueryRepository {

            private final JPAQueryFactory queryFactory;

            public LoanQueryRepositoryImpl(JPAQueryFactory queryFactory) {
                this.queryFactory = queryFactory;
            }

            // 2) 인터페이스 메서드 구현 — 위 MemberQueryRepositoryImpl 처럼 selectFrom-where 체인으로
        }
        ```

    3. **하나씩 구현** — 주석의 과제 1)·2)를 함께 구현합니다.
    4. **실행·확인** — `./mvnw compile` — BUILD SUCCESS를 확인합니다. — 다시 컴파일해 통과를 확인합니다.

#### 정리

Querydsl 조회 설계의 핵심은 복잡한 검색을 한곳에 몰아 넣는 것이 아니라, **읽기 전용 경계를 만들고 그 안에서 조건, projection, 페이징을 책임지게 하는 것**입니다. 이 구조가 잡혀 있어야 이후 성능 최적화도 흔들리지 않습니다.

#### 한 줄 정리

Querydsl 조회 리포지토리 설계의 핵심은 **Querydsl을 노출하지 않고, 읽기 요구사항을 DTO와 메서드 경계로 명확하게 드러내는 것**입니다.

---

## 7. 페이징 실습과 자주 나는 에러

[[java-study-ch07]] 7.8에서 다룬 조회 전략(content/count 분리, fetch join 구분, DTO 조회)을 `demo`에서 확인하는 실습입니다.

#### 실습 기준에서 먼저 확인할 것

Querydsl 페이징으로 가기 전에, 같은 페이징을 Spring Data JPA 메서드 쿼리로 표현한 비교 기준을 `demo`에 만들어 둡니다. (실무 저장소도 아직 Querydsl 페이징 없이 `Pageable`과 JPQL `JOIN FETCH`를 함께 쓰는 단계입니다.) 따라서 이 문서는 **향후 목록 API를 Querydsl로 옮기거나 확장할 때 지켜야 할 성능 기준**으로 읽는 편이 정확합니다.

**파일**: src/main/java/dev/wonslab/demo/ch07/OrderRepository.java

```java
package dev.wonslab.demo.ch07;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;

public interface OrderRepository extends JpaRepository<Order, Long> {

    Page<Order> findByStatus(Order.OrderStatus status, Pageable pageable);
}
```

```text
예상 결과
주문 상태별 목록이 페이지 단위로 조회된다.
Querydsl 도입 전에는 이 페이징을 Spring Data JPA 메서드 쿼리로 처리한다.
```

fetch join 쪽 비교 기준은 2절에서 `LoanRepository`에 이미 넣어 둔 메서드입니다.

```java
// LoanRepository(2절에서 demo에 만든 파일)에 들어 있는 fetch join 메서드
@Query("SELECT l FROM Loan l JOIN FETCH l.member JOIN FETCH l.book")
List<Loan> findAllWithMemberAndBook();
```

```text
예상 결과
대출 목록을 읽을 때 회원과 도서 정보를 한 번에 함께 가져와 N+1을 줄일 수 있다.
다만 이런 fetch join 방식은 목록 페이징의 기본값으로 쓰기보다 상세 조회나 제한된 목록 최적화로 보는 편이 안전하다.
```

#### content/count 분리 실행 확인

이 content/count 분리 구조는 6절에서 `demo`에 만든 `MemberQueryRepositoryImpl.search()`에 이미 들어 있으므로, 같은 테스트로 실행을 확인합니다.

```bash
cd demo
./mvnw test -Dtest=MemberQueryRepositoryTest
```

```text
예상 결과
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
테스트 로그의 SQL에서 content 조회(select ... offset/limit)와 count 조회(select count(...))가
각각 별도 쿼리로 실행된 것을 확인할 수 있다.
```

#### 자주 나는 에러 → 원인 확인 (1~7절 실습 공통)

| 증상 | 원인 → 확인 |
|------|------------|
| 컴파일 에러 `cannot find symbol: class QMember` | Q타입 미생성 — `./mvnw compile`을 먼저 실행하고 `target/generated-sources/annotations`를 확인. IDE에서만 빨간 줄이면 이 디렉터리가 소스 루트로 잡혔는지 확인 |
| Q타입이 `javax.persistence` 기준으로 생성되거나 엔티티를 못 찾음 | `querydsl-jpa`·`querydsl-apt` 좌표의 `jakarta` classifier 누락 — Spring Boot 3.x 이상은 jakarta가 필수 |
| `./mvnw compile` 후에도 annotations 디렉터리가 비어 있음 | 1절의 필수 단계인 maven-compiler-plugin `annotationProcessorPaths`의 `querydsl-apt`(jakarta) 등록을 빠뜨림 — Lombok 경로만 있으면 프로세서 자동 발견이 꺼져 querydsl-apt가 실행되지 않음. `querydsl-apt`(jakarta, provided) 의존성 자체가 pom에 있는지도 함께 확인 |
| 기동 시 `No qualifying bean of type 'JPAQueryFactory'` | `QuerydslConfig` 미작성이거나 `dev.wonslab.demo` 컴포넌트 스캔 범위 밖에 있음 |
| 기동 시 H2 `Syntax error ... "ORDER"` | 엔티티 `Order`가 SQL 예약어와 같은 이름의 테이블로 생성됨 — `@Table(name = "orders")` 지정 확인 |

### ✏️ Querydsl 페이징과 성능 직접 해보기

count 쿼리를 분리한 페이징 조회를 구현해 보라.

!!! example "실습 순서"

    1. **파일 열기** — `demo` 프로젝트의 6절에서 만든 `MemberQueryRepositoryImpl.java`를 엽니다.
    2. **수정** — `search()`의 count 쿼리에서 불필요한 join·정렬을 빼는 식으로 content 쿼리와 분리해 다듬습니다.
    3. **재실행** — `./mvnw test -Dtest=MemberQueryRepositoryTest` — SQL 로그에 content/count 두 쿼리가 분리되어 찍히는지 확인합니다.

---

## 관련 페이지

- [[java-study-ch07]] — 7장 데이터 접근과 SQL (7.7 Querydsl 요약, 7.8 조회 전략)
- [[guide-java-practice-sql]] — 실습: DB 설계 시나리오와 SQL 연습
- [[entity-querydsl]] — Querydsl 엔티티 페이지
- [[java-appendix-annotations]] — 부록 A: JPA 매핑·조회 애너테이션 빠른 참조
- [[java-appendix-jpa-problems]] — 부록 B: N+1·fetch join·페이징 등 JPA 문제 해결
- [[java-appendix-libraries]] — 부록 C: Querydsl(OpenFeign 포크) 등 라이브러리 선택
- [[concept-jpa-enum-mapping]] — `@Enumerated` STRING 매핑 이유
