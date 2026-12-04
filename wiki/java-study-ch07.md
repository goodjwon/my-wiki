---
title: "Java 스터디 — 데이터 접근과 SQL"
type: source
tags: [java, study, ch07]
sources: [java-study/java-study-ch07-데이터접근과SQL.md, java-study/java-study-ch05-파일처리와데이터베이스.md, java-study/java-study-ch11-심화와실전.md]
created: 2026-04-18
updated: 2026-12-04
---

# 데이터 접근과 SQL

## 🎯 이 장에서 배우는 것

- DBMS·RDBMS·트랜잭션 같은 DB 기초 개념과 JDBC의 생명주기
- DB 설계·정규화·인덱스의 판단 기준
- SQL 기본기(DDL·DML·JOIN·집계)와 쿼리 최적화
- Querydsl을 언제 도입하는지와 조회 전략(페이징·count·fetch join)

**단계**: 2단계 — Spring & 웹 백엔드 · **앞 장**: [[java-study-ch06]] · **다음 장**: [[java-study-ch08]]

> **따라 하는 법**: 위에서 아래로 읽으며 코드를 직접 쳐본다. DB 기초(7.1~7.3) → 설계(7.4) → SQL(7.5~7.6) → Querydsl과 조회 전략(7.7~7.8) 순서로 읽는다. 깊이: [[entity-querydsl]]·[[concept-db-connection-pool]].

> 이 장의 설계 시나리오·SQL 연습문제와 풀이·자주 묻는 질문은 [[guide-java-practice-sql]]에, Querydsl 실습 환경과 조회 리포지토리 전체 코드는 [[guide-java-querydsl-deep-dive]]에 모았습니다.

---

## 7.1 DBMS와 RDBMS 개요

**🎯 목표**: DBMS와 RDBMS의 개념을 이해한다.

### 개요
이 절은 7장을 시작하기 전에 `DBMS`, `RDBMS`, `NoSQL` 같은 기본 용어를 구분해 둡니다. 설계 기준은 데이터베이스 설계 (→ 7.4)에서 다루고, 여기서는 개념 구분만 간결하게 정리합니다.

### DBMS란 무엇인가
DBMS(Database Management System)는 애플리케이션과 데이터 저장소 사이에서 데이터를 정의하고, 읽고, 바꾸고, 보호하는 소프트웨어입니다.
핵심 역할은 세 가지로 보면 됩니다.

- 구조를 정의합니다.
- 데이터를 읽고 바꿉니다.
- 무결성, 권한, 동시성, 복구를 관리합니다.
즉, Java 애플리케이션이 직접 파일을 만지는 대신 DBMS를 통해 데이터를 다룬다고 이해하면 됩니다.

### RDBMS는 무엇이 다른가
RDBMS는 데이터를 테이블과 관계로 다루는 DBMS입니다.

- 행과 열 구조를 사용합니다.
- PK, FK, UNIQUE, CHECK 같은 제약조건을 둘 수 있습니다.
- JOIN으로 여러 테이블을 함께 조회합니다.
- SQL이 기본 언어입니다.
실무에서 Java 서비스가 가장 자주 만나는 저장소는 여전히 RDBMS입니다. PostgreSQL, MySQL, Oracle, SQL Server가 대표적입니다.

### NoSQL은 언제 같이 언급되는가
NoSQL은 관계보다 확장성, 문서 구조, 키-값 접근, 그래프 탐색 같은 방식에 초점을 둔 저장소 묶음입니다.

- 관계형 설계보다 유연한 스키마가 필요할 때
- 매우 큰 트래픽과 분산 저장이 중요할 때
- 문서 단위 저장이 자연스러운 도메인일 때
다만 초중급 Java 개발자가 먼저 단단히 잡아야 하는 축은 보통 RDBMS입니다.

### Java 개발자 관점에서 왜 알아야 하나
- JDBC는 결국 DBMS와 연결하는 표준 인터페이스입니다.
- JPA와 Querydsl도 내부적으로는 RDBMS와 SQL 위에서 동작합니다.
- 트랜잭션, 잠금, 제약조건, 인덱스는 DBMS 관점 없이 이해하기 어렵습니다.
그래서 DBMS는 별도 시험용 용어가 아니라, 데이터 접근 계층의 바닥 개념입니다.

### 최소 구분 기준
- DBMS: 데이터베이스를 관리하는 소프트웨어 전체
- RDBMS: 테이블과 관계, SQL 중심의 DBMS
- NoSQL: 비관계형 저장소 계열

### 함께 보면 좋은 문서
- 데이터베이스 설계 (→ 7.4)
- SQL 기본기: DDL, DML, JOIN, 집계 (→ 7.5)
- JDBC 기초 (→ 7.3)

### 한 줄 정리
DBMS는 데이터를 관리하는 운영체제에 가깝고, RDBMS는 그중에서 Java 서비스가 가장 자주 만나는 테이블 기반 저장소입니다.

---

## 7.2 트랜잭션과 시스템 카탈로그 개요

**🎯 목표**: 트랜잭션과 시스템 카탈로그의 개념을 이해한다.

### 개요
이 절은 `트랜잭션`, `ACID`, `COMMIT`, `ROLLBACK`, `시스템 카탈로그`처럼 이 장 전체에서 계속 나오는 용어를 먼저 정리합니다. 데이터 접근과 SQL을 읽을 때 필요한 최소 개념만 다룹니다.

### 트랜잭션이란 무엇인가
트랜잭션은 데이터베이스에서 하나의 논리적 작업 단위를 뜻합니다. 예를 들어 주문 생성은 보통 아래 동작이 함께 성공하거나 함께 실패해야 합니다.

- 주문 생성
- 주문 항목 저장
- 재고 차감
- 결제 상태 반영
이 묶음을 중간까지만 반영하면 데이터가 깨질 수 있습니다. 그래서 DB는 트랜잭션 경계를 두고 `COMMIT` 또는 `ROLLBACK`으로 결과를 확정합니다.

### ACID는 왜 중요한가
트랜잭션은 보통 네 가지 성질로 설명합니다.

- Atomicity: 전부 성공하거나 전부 실패해야 합니다.
- Consistency: 제약조건을 깨지 않는 상태를 유지해야 합니다.
- Isolation: 동시에 실행되는 작업끼리 서로를 함부로 오염시키지 않아야 합니다.
- Durability: 커밋된 결과는 장애가 나도 보존되어야 합니다.
Java 서비스에서 `@Transactional`을 쓰는 이유도 결국 이 성질을 코드 레벨에서 다루기 위해서입니다.

### COMMIT과 ROLLBACK
- `COMMIT`: 트랜잭션 결과를 확정합니다.
- `ROLLBACK`: 트랜잭션 중간 변경을 취소합니다.
즉, 변경 SQL은 한 줄만 보지 말고 어떤 트랜잭션 안에서 실행되는지 같이 봐야 합니다.

### 시스템 카탈로그는 무엇인가
시스템 카탈로그는 데이터베이스가 자기 자신의 구조 정보를 저장하는 메타데이터 저장소입니다.
여기에는 보통 아래 정보가 들어 있습니다.

- 테이블
- 컬럼
- 인덱스
- 제약조건
- 사용자와 권한
- 뷰와 기타 객체 정보
즉, DBMS가 "이 테이블이 존재하는가", "이 컬럼 타입은 무엇인가", "이 인덱스가 있는가"를 아는 근거가 시스템 카탈로그입니다.

### Java 개발자에게 왜 필요한가
- 트랜잭션을 모르면 서비스 계층의 저장 로직을 안전하게 설계하기 어렵습니다.
- 시스템 카탈로그를 이해하면 마이그레이션, 스키마 조회, ORM 동작 방식을 더 잘 읽을 수 있습니다.
- 장애나 배포 이슈가 생겼을 때도 결국 트랜잭션과 메타데이터 관점이 필요합니다.

### 함께 보면 좋은 문서
- DBMS와 RDBMS 개요 (→ 7.1)
- 데이터베이스 설계 (→ 7.4)
- SQL 기본기: DDL, DML, JOIN, 집계 (→ 7.5)
- JDBC 기초 (→ 7.3)

### 한 줄 정리
트랜잭션은 변경의 안전장치이고, 시스템 카탈로그는 데이터베이스 구조를 설명하는 내부 설명서입니다.

---

## 7.3 JDBC 기초

**🎯 목표**: JDBC로 DB에 직접 연결해 쿼리한다.

#### 개요

이 절은 Java 코드가 관계형 데이터베이스와 직접 연결되는 가장 기본적인 구조인 JDBC를 이해하기 위한 입문 가이드입니다. 실무에서 JPA나 MyBatis를 쓰더라도, 결국 내부에서는 커넥션을 열고 SQL을 실행하고 결과를 읽고 자원을 닫는 흐름이 반복됩니다. JDBC는 그 가장 밑바닥 구조를 보여줍니다.

입문 단계에서 JDBC를 배우는 목적은 모든 SQL을 순수 JDBC로 작성하기 위함이 아닙니다. **DB 접근 코드가 어떤 생명주기를 가지는지**, 그리고 자원 해제와 예외 처리가 왜 중요한지 이해하는 데 있습니다.

#### 실무 코드와 저수준 예제를 구분해서 읽기

실무 Spring 프로젝트는 대개 JDBC를 직접 노출하지 않고 Spring Data JPA와 트랜잭션 추상화 위에서 데이터 접근을 수행합니다. 반면 아래처럼 순수 JDBC로 쓴 발췌 코드에서는 커넥션 획득부터 `PreparedStatement`, `ResultSet` 순회까지 바닥 구조가 그대로 드러납니다.

```java
Connection conn = DriverManager.getConnection(url, user, password);
PreparedStatement pstmt = conn.prepareStatement("SELECT * FROM users");
ResultSet rs = pstmt.executeQuery();

while (rs.next()) {
    int id = rs.getInt("id");
    String name = rs.getString("name");
    String email = rs.getString("email");
    System.out.println(id + " : " + name + " : " + email);
}
```

```text
예상 결과
순수 JDBC 예제에서는 연결 성공, INSERT 완료, SELECT 결과 출력, 종료 순서가 코드에 그대로 드러난다.
현재 Spring 프로젝트는 이런 저수준 흐름을 직접 쓰지 않지만, 내부적으로는 같은 JDBC 생명주기 위에서 동작한다.
```

주의할 점도 있습니다. 이런 학습용 JDBC 샘플은 자격 증명이 코드에 직접 들어 있고 `finally`로 자원을 닫는 경우가 많습니다. 출판 기준에서는 실제 프로젝트 코드로 권장하기보다, **왜 `try-with-resources`와 외부 설정 분리가 필요한지 보여주는 예제**로 읽는 편이 정확합니다.

#### 왜 JDBC를 먼저 알아야 하는가

ORM을 먼저 배우면 DB 접근이 너무 자동처럼 느껴질 수 있습니다. 하지만 실제로는 아래 질문을 이해해야 문제가 생겼을 때 원인을 잡을 수 있습니다.

- 커넥션은 언제 열리고 닫히는가
- SQL은 어떤 객체를 통해 실행되는가
- 조회 결과는 어떻게 읽히는가
- 실패하면 어떤 예외가 올라오는가
- 자원을 닫지 않으면 어떤 문제가 생기는가
즉, JDBC는 기술 자체보다 **DB 접근의 기본 생애주기**를 이해하게 해주는 문서입니다.

#### 1. JDBC가 하는 일

JDBC는 Java 애플리케이션이 데이터베이스와 통신할 수 있게 해 주는 표준 API입니다. 핵심은 특정 DB 제품에 상관없이 비슷한 방식으로 연결과 SQL 실행을 다룰 수 있게 해준다는 점입니다.

입문 단계에서는 아래 네 객체를 먼저 기억하면 충분합니다.

- `Connection`: DB 연결
- `PreparedStatement`: SQL 실행 준비와 파라미터 바인딩
- `ResultSet`: 조회 결과 읽기
- `SQLException`: DB 작업 실패 표현
#### 2. 가장 기본적인 흐름

JDBC의 기본 흐름은 아래처럼 이해하면 됩니다.

![JDBC 기본 실행 흐름 — 드라이버 준비부터 자원 해제까지](assets/diagrams/ch07-jdbc-flow.svg){ loading=lazy }

드라이버를 준비하고 `Connection`을 얻은 뒤 `PreparedStatement`를 만들어 파라미터를 바인딩하고 SQL을 실행합니다. 조회면 `ResultSet`을 읽고, 수정이면 영향받은 row 수를 확인한 다음 자원을 해제합니다.

여기서 핵심은 조회와 수정이 같은 것처럼 보여도, 결과를 다루는 방식이 다르다는 점입니다.

- `SELECT`는 `ResultSet`을 읽습니다.
- `INSERT`, `UPDATE`, `DELETE`는 변경된 행 수를 확인합니다.
#### 3. `Connection`은 네트워크 자원이다

`Connection`은 단순한 객체 생성이 아니라, 실제로 데이터베이스와 연결된 외부 자원입니다. 따라서 파일이나 소켓처럼 반드시 수명 관리를 해야 합니다.

```java
Connection connection = DriverManager.getConnection(url, username, password);
```

이 한 줄은 단순해 보이지만 실제로는 아래를 포함합니다.

- DB 서버 주소 확인
- 인증
- 세션 생성
- 네트워크 자원 점유
그래서 커넥션을 오래 붙잡거나 닫지 않으면 애플리케이션 전체가 느려지거나 고갈 문제를 일으킬 수 있습니다.

#### 4. `PreparedStatement`를 먼저 습관으로 잡아야 한다

초보 단계에서는 `Statement`로 바로 SQL 문자열을 붙여 쓰기 쉽습니다. 하지만 실무 감각으로는 `PreparedStatement`를 먼저 쓰는 습관이 더 중요합니다.

이유는 명확합니다.

- 파라미터 바인딩이 분명합니다.
- SQL 인젝션 위험을 줄일 수 있습니다.
- 같은 형태의 쿼리를 다루기 쉽습니다.

```java
String sql = "SELECT id, name, email FROM users WHERE email = ?";

try (Connection connection = DriverManager.getConnection(url, username, password);
     PreparedStatement statement = connection.prepareStatement(sql)) {

    statement.setString(1, "alice@example.com");

    try (ResultSet resultSet = statement.executeQuery()) {
        while (resultSet.next()) {
            System.out.println(resultSet.getLong("id"));
        }
    }
}
```

이 예제에서 중요한 것은 문법보다도 **SQL 구조와 파라미터를 분리해서 다룬다**는 점입니다.

#### 5. `ResultSet`은 한 줄씩 읽는 구조다

조회 결과는 보통 메모리에 완성된 리스트로 바로 오는 것이 아니라, `ResultSet`을 통해 한 행씩 읽는 구조입니다.

```java
while (resultSet.next()) {
    long id = resultSet.getLong("id");
    String name = resultSet.getString("name");
    String email = resultSet.getString("email");
}
```

입문 단계에서 기억해야 할 기준은 아래와 같습니다.

- `next()`가 다음 행으로 이동합니다.
- 컬럼은 이름이나 인덱스로 읽을 수 있습니다.
- 읽기 순서와 타입을 맞춰야 합니다.
- `ResultSet`도 닫아야 하는 자원입니다.
즉, JDBC 조회 코드는 단순히 "데이터를 가져온다"가 아니라, **결과 커서를 순회한다**고 이해하는 편이 더 정확합니다.

#### 6. 수정 쿼리는 결과셋이 아니라 영향 행 수를 본다

`INSERT`, `UPDATE`, `DELETE`는 보통 `executeUpdate()`를 사용합니다.

```java
String sql = "UPDATE users SET name = ? WHERE id = ?";

try (Connection connection = DriverManager.getConnection(url, username, password);
     PreparedStatement statement = connection.prepareStatement(sql)) {

    statement.setString(1, "Alice Kim");
    statement.setLong(2, 1L);

    int affectedRows = statement.executeUpdate();
    System.out.println("updated rows = " + affectedRows);
}
```

여기서 중요한 점은 SQL이 성공했는지 여부만 보지 말고, **실제로 몇 행이 바뀌었는지**도 확인해야 한다는 것입니다. 이 기준이 있어야 "실패는 아니지만 아무 것도 변경되지 않은 경우"를 구분할 수 있습니다.

#### 7. JDBC에서 가장 자주 하는 실수는 자원 해제다

JDBC 코드는 구조상 자주 길어지는데, 그 이유 중 하나가 자원 해제입니다.

닫아야 하는 대표 자원:

- `Connection`
- `PreparedStatement`
- `ResultSet`
그래서 modern Java에서는 `try-with-resources`가 사실상 기본입니다.

```java
try (Connection connection = DriverManager.getConnection(url, username, password);
     PreparedStatement statement = connection.prepareStatement(sql);
     ResultSet resultSet = statement.executeQuery()) {

    while (resultSet.next()) {
        System.out.println(resultSet.getString("name"));
    }
}
```

이 구조를 습관으로 잡아야 커넥션 누수, statement 누수 같은 문제를 줄일 수 있습니다.

#### 8. 예외는 DB 오류의 종류를 구분하는 단서다

JDBC에서는 기본적으로 `SQLException`을 많이 마주칩니다. 하지만 중요한 것은 예외 이름 자체보다, **무슨 단계에서 실패했는지**를 읽는 것입니다.

대표적인 실패 구간:

- 연결 실패
- 인증 실패
- SQL 문법 오류
- 제약조건 위반
- 타임아웃
예를 들어 아래 상황은 서로 대응이 달라집니다.

- DB 서버에 연결할 수 없음
- 테이블이 없음
- UNIQUE 제약조건 위반
- 커넥션은 열렸지만 쿼리 실행이 느림
즉, `SQLException` 하나로 뭉개지 말고 문맥을 같이 봐야 합니다.

#### 9. 트랜잭션을 모르면 JDBC 흐름이 반쪽짜리가 된다

입문 단계에서는 자동 커밋이 기본이라서 모든 쿼리가 즉시 반영되는 것처럼 보일 수 있습니다. 하지만 실제로는 여러 SQL이 하나의 작업 단위로 묶여야 할 때가 많습니다.

예를 들어 주문 생성과 재고 차감은 함께 성공하거나 함께 실패해야 합니다. 이때 트랜잭션이 필요합니다.

```java
connection.setAutoCommit(false);

try {
    // 주문 저장
    // 재고 차감
    connection.commit();
} catch (SQLException e) {
    connection.rollback();
    throw e;
}
```

이 예제를 지금 당장 깊게 파고들 필요는 없지만, JDBC가 단순 SQL 실행기를 넘어서 **트랜잭션 경계까지 다루는 구조**라는 점은 꼭 알아둘 필요가 있습니다.

#### 10. JPA와 MyBatis를 이해할 때도 JDBC가 바닥에 있다

JPA는 엔티티 중심으로 더 높은 추상화를 제공하고, MyBatis는 SQL 매핑을 더 편하게 해줍니다. 하지만 두 방식 모두 결국은 커넥션과 SQL 실행, 결과 매핑이라는 JDBC 구조 위에 서 있습니다.

그래서 JDBC를 알고 있으면 아래 상황에서 훨씬 강합니다.

- 커넥션 풀이 왜 필요한지 이해하기 쉽습니다.
- SQL 로그를 읽을 때 구조가 더 잘 보입니다.
- ORM이 생성한 쿼리의 비용을 더 현실적으로 볼 수 있습니다.
- 자원 누수와 트랜잭션 문제를 더 정확히 해석할 수 있습니다.
#### 자주 헷갈리는 지점

- `Connection`은 단순 객체가 아니라 외부 연결 자원입니다.
- 조회와 수정은 같은 실행처럼 보여도 결과를 읽는 방식이 다릅니다.
- `Statement`보다 `PreparedStatement`를 먼저 습관으로 잡는 편이 안전합니다.
- `ResultSet`도 닫아야 하는 자원입니다.
- ORM을 쓴다고 해서 JDBC 구조를 몰라도 되는 것은 아닙니다.

#### 실제로 연결해 보기 — 설치 없이 H2로

DB를 설치하지 않고 바로 실습하려면 **H2 인메모리 DB**가 가장 쉽습니다. 드라이버 jar 하나만 있으면 됩니다.

빌드 도구를 쓰면 의존성 한 줄로 드라이버가 잡힙니다.

```groovy
// build.gradle
implementation 'com.h2database:h2:2.2.224'
```

```xml
<!-- pom.xml -->
<dependency>
  <groupId>com.h2database</groupId>
  <artifactId>h2</artifactId>
  <version>2.2.224</version>
</dependency>
```

빌드 도구 없이 단일 파일로 실습하려면 [H2 jar](https://repo1.maven.org/maven2/com/h2database/h2/2.2.224/h2-2.2.224.jar)를 내려받아 같은 디렉터리에 둡니다.

**파일**: JdbcExample.java

```java
import java.sql.*;

public class JdbcExample {
    public static void main(String[] args) throws SQLException {
        String url = "jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1";
        try (Connection conn = DriverManager.getConnection(url, "sa", "")) {
            try (Statement st = conn.createStatement()) {
                st.execute("CREATE TABLE users(id INT PRIMARY KEY, name VARCHAR(50), email VARCHAR(100))");
                st.execute("INSERT INTO users VALUES (1,'alice','alice@example.com')");
            }
            try (PreparedStatement ps = conn.prepareStatement("SELECT id, name, email FROM users");
                 ResultSet rs = ps.executeQuery()) {
                while (rs.next()) {
                    System.out.println(rs.getInt("id") + " : " + rs.getString("name") + " : " + rs.getString("email"));
                }
            }
        }
    }
}
```

실행 — 드라이버 jar를 classpath에 포함합니다. **classpath 구분자가 OS마다 다릅니다.**

```bash
javac -cp h2-2.2.224.jar JdbcExample.java
java  -cp .:h2-2.2.224.jar JdbcExample        # Mac/Linux — 구분자 :
java  -cp ".;h2-2.2.224.jar" JdbcExample      # Windows — 구분자 ;
```

```text
예상 결과
1 : alice : alice@example.com
```

- `No suitable driver found` → 드라이버 jar가 classpath에 없습니다. `-cp`에 h2 jar를 포함했는지 확인합니다.
- Gradle/Maven 프로젝트라면 `./gradlew run` / `mvn exec:java`로 실행하면 classpath는 자동으로 잡힙니다.
- MySQL로 하려면 `jdbc:mysql://localhost:3306/DB이름` + `com.mysql:mysql-connector-j` 드라이버로 바꾸고, DB를 먼저 띄웁니다(`docker run -e MYSQL_ROOT_PASSWORD=pw -p 3306:3306 mysql`).

---

### ✏️ JDBC 기초 직접 해보기

JDBC로 연결해 SELECT 결과를 출력한 뒤, INSERT 데이터나 WHERE 조건을 바꿔 다시 실행해 결과가 달라지는지 확인하라.

!!! example "실습 순서"

    1. **파일 작성** — 프로젝트 없이, `h2-2.2.224.jar`가 있는 작업 디렉터리에 위 `JdbcExample.java`(7.3)를 단일 파일로 저장합니다.
    2. **실행** — 위 절의 명령 재사용: `javac -cp h2-2.2.224.jar JdbcExample.java` 후 OS에 맞는 `java -cp` 명령으로 SELECT 결과를 확인합니다.
    3. **수정** — INSERT 데이터를 한 줄 더 넣거나 SELECT에 WHERE 조건을 추가합니다.
    4. **재실행** — 다시 컴파일·실행해 출력 행이 달라지는지 확인합니다.

#### 공식 문서 기준으로 더 보면 좋은 자료

- [JDBC Basics](https://docs.oracle.com/javase/tutorial/jdbc/basics/index.html)
- [Connection API](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Connection.html)
- [PreparedStatement API](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/PreparedStatement.html)
- [ResultSet API](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/ResultSet.html)

#### 정리

JDBC의 핵심은 드라이버 설치 방법을 외우는 데 있지 않습니다. Java 코드가 데이터베이스와 연결되고, SQL을 실행하고, 결과를 읽고, 자원을 해제하는 전체 수명 주기를 이해하는 데 있습니다. 이 구조를 알고 있어야 이후의 JPA, Querydsl, 트랜잭션 문서도 훨씬 잘 읽힙니다.

#### 한 줄 정리

JDBC 입문의 핵심은 SQL 문법이 아니라, **DB 접근 코드의 생명주기와 자원 해제 구조를 이해하는 것**입니다.

---

## 7.4 데이터베이스 설계

**🎯 목표**: 정규화·키·관계를 고려해 DB를 설계한다.

#### 개요

이 절은 서비스 요구사항을 관계형 데이터베이스 구조로 옮길 때 어떤 순서와 기준으로 설계해야 하는지 정리합니다. JPA를 쓰든 MyBatis를 쓰든, 결국 애플리케이션은 **잘 설계된 테이블과 제약조건 위에서만 안정적으로 동작**합니다.

초중급 개발자는 종종 엔티티 클래스부터 만들고 나중에 테이블을 맞추려 합니다. 하지만 실제로는 반대가 더 안전합니다. 먼저 저장해야 할 사실과 관계를 분리하고, 그다음 애플리케이션 코드를 얹어야 합니다.

#### 왜 데이터베이스 설계가 먼저인가

잘못된 DB 설계는 아래 문제를 거의 항상 함께 부릅니다.

- 같은 사실이 여러 테이블과 컬럼에 중복 저장됩니다.
- 조회는 되지만 수정 시 데이터가 어긋납니다.
- FK가 없어 고아 데이터가 남습니다.
- 인덱스 없이 조회가 느려지고, 뒤늦게 응급처방이 붙습니다.
즉, DB 설계는 저장소 구조만의 문제가 아니라 도메인 모델, 쿼리, 운영 안정성까지 이어지는 출발점입니다.

#### 1. 요구사항을 테이블이 아니라 개체와 관계로 읽어야 한다

예를 들어 도서 주문 서비스를 만든다고 가정하면 처음에는 아래 개체가 보입니다.

- 회원
- 도서
- 주문
- 주문 항목
- 결제
- 배송
이 단계에서는 컬럼부터 정하지 않습니다. 먼저 무엇이 독립된 개체인지, 무엇이 관계를 표현하는 중간 구조인지 분리해야 합니다.

가장 흔한 실수는 주문에 여러 도서를 담는 구조를 `book_ids = "1,2,3"` 같은 문자열이나 JSON으로 임시 저장해 버리는 것입니다. 이렇게 시작하면 검색, 집계, 무결성 검증, 수정 로직이 전부 복잡해집니다.

#### 2. 관계형 설계의 핵심은 책임 분리다

좋은 테이블은 "필드를 많이 담는 테이블"이 아니라 **한 가지 책임이 분명한 테이블**입니다.

- `members`: 회원 자체의 정보
- `books`: 도서 자체의 정보
- `orders`: 주문 행위 자체의 정보
- `order_items`: 주문과 도서의 연결, 수량과 주문 시점 가격
이 기준이 잡히면 자연스럽게 관계도 정리됩니다.

```text
members 1 --- N orders
orders  1 --- N order_items
books   1 --- N order_items
```

`order_items`가 필요한 이유는 주문과 도서가 논리적으로 다대다 관계이기 때문입니다. 관계형 데이터베이스에서는 이런 구조를 보통 **중간 테이블로 푼다**고 이해하면 됩니다.

#### 3. PK와 FK는 단순 문법이 아니라 규칙이다

##### PK는 행의 정체성을 보장한다

PK는 한 행을 유일하게 구분하는 기준입니다. 실무에서는 보통 대체키를 PK로 두고, 이메일 같은 비즈니스 식별자는 `UNIQUE`로 별도 관리하는 편이 안정적입니다.

##### FK는 참조 무결성을 강제한다

FK는 "이 값이 저쪽 테이블에 실제로 존재해야 한다"는 규칙입니다. 애플리케이션 코드로만 검증하고 DB에는 FK를 두지 않으면, 결국 데이터 정합성이 느슨해집니다.

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    member_id BIGINT NOT NULL,
    status VARCHAR(30) NOT NULL,
    ordered_at TIMESTAMP NOT NULL,
    CONSTRAINT fk_orders_member
        FOREIGN KEY (member_id) REFERENCES members(id)
);
```

관계형 DB는 `PRIMARY KEY`, `UNIQUE`, `NOT NULL`, `CHECK`, `FOREIGN KEY` 같은 제약조건으로 데이터를 보호할 수 있습니다. 이 규칙은 애플리케이션 안에만 두기보다 DB에도 함께 두는 편이 더 강합니다.

#### 4. 정규화는 먼저, 역정규화는 나중이다

정규화의 목적은 이론 시험을 통과하는 것이 아니라, **중복과 이상 현상을 줄이는 것**입니다.

정규화를 먼저 하는 이유는 단순합니다.

- 같은 사실을 한 곳에만 저장하게 해줍니다.
- 수정 시 누락 가능성을 줄여줍니다.
- 엔티티 책임이 더 분명해집니다.
예를 들어 상품명과 상품 가격을 주문 테이블마다 복제하면 처음에는 조회가 편해 보일 수 있습니다. 하지만 상품명이 바뀌거나 가격 정책이 달라질 때 어떤 값을 현재 기준으로 볼지, 주문 당시 기준으로 볼지 혼란이 생깁니다.

다만 실무에서는 항상 정규화만이 답은 아닙니다. 읽기 성능이 매우 중요하고, 집계 비용이 큰 값을 반복해서 보여줘야 할 때는 역정규화를 고려할 수 있습니다. 하지만 그 판단은 **정규화된 설계와 실제 조회 병목을 먼저 확인한 뒤**에 하는 편이 맞습니다.

#### 5. 인덱스는 나중 옵션이 아니라 설계의 일부다

초보 단계에서는 테이블만 만들고 인덱스를 튜닝 단계의 일로 미루기 쉽습니다. 하지만 실제로는 인덱스도 설계의 일부입니다.

인덱스를 먼저 의식해야 하는 대표 상황은 아래와 같습니다.

- FK로 조인되는 컬럼
- `WHERE` 조건에 반복적으로 등장하는 컬럼
- 정렬과 페이징 기준 컬럼
- 유일성을 보장해야 하는 컬럼

```sql
CREATE INDEX idx_orders_member_id_ordered_at
    ON orders(member_id, ordered_at DESC);
```

이 인덱스는 "회원의 최근 주문 목록"처럼 자주 나오는 조회 패턴을 염두에 둔 예시입니다. 즉, 인덱스는 막연히 많이 만드는 것이 아니라 **실제 접근 경로를 기준으로 배치**해야 합니다.

반대로 인덱스가 너무 많으면 쓰기 비용이 늘고 관리도 어려워집니다. 조회 성능만 보고 무제한으로 추가하는 방식은 오래 못 갑니다.

#### 6. 컬럼 설계도 의미 중심으로 해야 한다

컬럼 이름은 짧은 것보다 **뜻이 분명한 것**이 중요합니다.

좋은 예시:

- `created_at`
- `ordered_at`
- `total_amount`
- `stock_quantity`
- `delivery_status`
피해야 할 예시:

- `value1`
- `data`
- `info`
- `flag`
또한 한 컬럼에는 한 가지 의미만 담아야 합니다. 예를 들어 여러 상품 ID를 문자열에 이어 붙여 넣거나, 주소 전체를 무조건 한 칸에만 몰아넣는 방식은 이후 검색과 검증을 어렵게 만듭니다.

#### 7. 예제 스키마로 보면 더 분명하다

아래는 도서 주문 도메인을 단순화한 예시입니다.

```sql
CREATE TABLE members (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(100) NOT NULL UNIQUE,
    name VARCHAR(50) NOT NULL
);

CREATE TABLE books (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    isbn VARCHAR(20) NOT NULL UNIQUE,
    title VARCHAR(200) NOT NULL,
    price NUMERIC(10, 2) NOT NULL CHECK (price >= 0)
);

CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    member_id BIGINT NOT NULL,
    status VARCHAR(30) NOT NULL,
    ordered_at TIMESTAMP NOT NULL,
    CONSTRAINT fk_orders_member
        FOREIGN KEY (member_id) REFERENCES members(id)
);

CREATE TABLE order_items (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id BIGINT NOT NULL,
    book_id BIGINT NOT NULL,
    quantity INT NOT NULL CHECK (quantity > 0),
    order_price NUMERIC(10, 2) NOT NULL CHECK (order_price >= 0),
    CONSTRAINT fk_order_items_order
        FOREIGN KEY (order_id) REFERENCES orders(id),
    CONSTRAINT fk_order_items_book
        FOREIGN KEY (book_id) REFERENCES books(id),
    CONSTRAINT uq_order_items_order_book UNIQUE (order_id, book_id)
);

CREATE INDEX idx_orders_member_id_ordered_at
    ON orders(member_id, ordered_at DESC);
```

이 예시에서 중요한 포인트는 세 가지입니다.

- 다대다 관계를 `order_items`로 풀었습니다.
- 애플리케이션 규칙 일부를 `CHECK`, `UNIQUE`, `FK`로 DB에 반영했습니다.
- 조회 패턴을 고려해 인덱스를 함께 설계했습니다.
#### 8. JPA를 쓰더라도 DB 설계 감각은 따로 필요하다

JPA를 사용하면 테이블과 엔티티를 자동으로 연결하기 쉬워집니다. 하지만 JPA가 설계를 대신해 주지는 않습니다.

보통 아래처럼 대응된다고 이해하면 됩니다.

- 테이블 -> 엔티티
- PK/FK -> 식별자와 연관관계
- `UNIQUE`, `NOT NULL` -> 도메인 제약과 DB 제약
- 금액, 주소 -> 값 객체 후보
즉, 좋은 엔티티 설계는 좋은 DB 설계 위에서 나옵니다. 엔티티 코드만 예쁘게 짠다고 구조 문제가 사라지지 않습니다.

#### 자주 하는 실수

- 다대다 관계를 문자열 배열이나 JSON 한 칸으로 처리하는 것
- FK 없이 애플리케이션 코드만 믿는 것
- 상태값을 의미 없는 숫자로만 저장해 해석을 외부에 떠넘기는 것
- 모든 조회를 나중에 해결하겠다고 인덱스를 설계에서 완전히 빼는 것
- 정규화도 하지 않은 채 너무 빨리 역정규화를 시작하는 것
#### 함께 보면 좋은 부록 실습

- 추가 시나리오 예제 (→ [[guide-java-practice-sql]] 1절) — 본문에서 설명한 `개체 -> 관계 -> 제약조건 -> 인덱스` 기준을 다른 도메인에 다시 적용해 보는 연습 자료입니다. 첫 시나리오는 예시처럼 읽고, 뒤 시나리오는 직접 설계해 봅니다.

#### 공식 문서 기준으로 더 보면 좋은 자료

- [PostgreSQL Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL Indexes](https://www.postgresql.org/docs/current/indexes.html)

### ✏️ 데이터베이스 설계 직접 해보기

회원-주문-상품을 ERD로 그리고 FK 관계를 정의한 뒤, 그린 ERD를 `CREATE TABLE` + `FOREIGN KEY` DDL로 옮겨 보라. 별도 파일은 없습니다.

!!! example "실습 순서"

    1. **demo 서버 실행** — 6장 6.1에서 start.spring.io로 만든 `demo` 프로젝트 루트에서 `./mvnw spring-boot:run`
    2. **H2 콘솔 접속** — `demo`에 내장된 H2 데이터베이스의 웹 콘솔(6장에서 활성화해 둔 화면)인 `http://localhost:8080/h2-console` 에서 JDBC URL `jdbc:h2:mem:localdb`로 접속합니다.
    3. **SQL 입력·확인** — 그린 ERD를 `CREATE TABLE` + `FOREIGN KEY` DDL로 옮겨 실행하고, 왼쪽 테이블 목록에 새 테이블이 생기는지 확인합니다.

#### 정리

데이터베이스 설계는 ERD를 예쁘게 그리는 작업이 아니라, 서비스의 규칙과 관계를 **중복 없이, 무결하게, 조회 가능하게** 구조화하는 과정입니다. 초중급 개발자에게 가장 중요한 기준은 "테이블 수가 적은가"가 아니라, **책임이 섞이지 않았는가**입니다.

#### 한 줄 정리

좋은 DB 설계는 컬럼을 많이 아는 것보다, `개체`, `관계`, `제약조건`, `인덱스`를 한 흐름으로 설계하는 데서 시작합니다.

---

## 7.5 SQL 기본기: DDL, DML, JOIN, 집계

**🎯 목표**: DDL·DML·JOIN·집계 SQL을 직접 작성한다.

#### 개요

이 절은 Java 개발자가 데이터 접근 계층을 읽고 설계할 때 꼭 알아야 하는 SQL 기본기를 한 흐름으로 정리한 가이드입니다. JPA나 Querydsl을 쓰더라도 실제로는 SQL의 구조를 이해해야 조회와 변경 로직을 제대로 설계할 수 있습니다.

#### 왜 SQL 기본기가 먼저 필요한가

애플리케이션 코드가 아무리 깔끔해도, 결국 데이터베이스와 대화하는 언어는 SQL입니다.

- 조회가 왜 느린지 이해하려면 `WHERE`, `JOIN`, `GROUP BY`, 인덱스를 함께 봐야 합니다.
- Querydsl을 읽으려면 `select`, `join`, `groupBy`, `orderBy`, `limit`가 SQL에서 어떤 의미인지 먼저 잡혀 있어야 합니다.
- JPA를 쓸 때도 N+1(목록 1건 조회 후 연관 데이터를 행마다 1번씩 더 조회해 쿼리가 N+1번 나가는 문제), 잘못된 fetch join, 과한 update 같은 문제는 SQL 감각이 없으면 원인을 놓치기 쉽습니다.
#### 1. SQL은 크게 세 가지 축으로 보면 된다

##### DDL: 구조를 정의한다

DDL은 테이블, 인덱스, 제약조건처럼 저장 구조를 만드는 언어입니다.

```sql
CREATE TABLE books (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    price NUMERIC(10, 2) NOT NULL CHECK (price >= 0)
);

CREATE INDEX idx_books_title ON books(title);
```

대표 명령은 `CREATE`, `ALTER`, `DROP`입니다.

##### DML: 데이터를 조회하고 바꾼다

DML은 애플리케이션이 실제로 가장 자주 쓰는 축입니다.

```sql
INSERT INTO books (title, price)
VALUES ('객체지향의 사실과 오해', 18000);

UPDATE books
SET price = 19000
WHERE id = 1;

DELETE FROM books
WHERE id = 1;
```

실무에서는 `INSERT`, `UPDATE`, `DELETE`보다 `SELECT`가 훨씬 많이 보입니다.

##### TCL/DCL: 트랜잭션과 권한을 다룬다

책의 중심은 아니지만, `COMMIT`, `ROLLBACK`, `GRANT`, `REVOKE`도 SQL 문맥 안에서 이해해야 합니다. 특히 서비스 개발에서는 트랜잭션 경계와 롤백이 중요합니다.

#### 2. 조회 SQL은 실행 순서를 기준으로 읽어야 한다

처음 SQL을 배울 때는 위에서 아래로 읽기 쉽지만, DB는 논리적으로 아래 순서에 가깝게 평가합니다.

1. `FROM`
1. `JOIN`
1. `WHERE`
1. `GROUP BY`
1. `HAVING`
1. `SELECT`
1. `ORDER BY`
1. `LIMIT/OFFSET`
예를 들어 아래 SQL은 "주문 테이블에서 회원별 총 주문 금액을 계산한 뒤, 금액이 큰 순서로 상위 10명만 보여준다"는 뜻입니다.

```sql
SELECT o.member_id, SUM(o.total_amount) AS total_amount
FROM orders o
WHERE o.status = 'PAID'
GROUP BY o.member_id
HAVING SUM(o.total_amount) >= 50000
ORDER BY total_amount DESC
LIMIT 10;
```

이 순서를 이해하면 Querydsl 코드도 훨씬 읽기 쉬워집니다.

#### 3. JOIN은 테이블을 붙이는 문법이 아니라 관계를 읽는 도구다

관계형 데이터베이스에서는 데이터를 보통 한 테이블에 몰아넣지 않습니다. 그래서 조회할 때는 관계를 따라 JOIN이 필요합니다.

##### INNER JOIN

양쪽에 모두 매칭되는 행만 가져옵니다.

```sql
SELECT o.id, m.name
FROM orders o
JOIN members m ON m.id = o.member_id;
```

##### LEFT JOIN

왼쪽 테이블은 유지하고, 오른쪽이 없으면 `NULL`로 채웁니다.

```sql
SELECT b.id, b.title, c.name
FROM books b
LEFT JOIN categories c ON c.id = b.category_id;
```

이 차이를 이해하지 못하면 "왜 데이터가 빠졌지?" 같은 문제를 자주 만납니다.

#### 4. 집계는 한 행이 아니라 그룹을 다룬다

집계 함수는 여러 행을 하나의 결과로 요약합니다.

- `COUNT`: 개수
- `SUM`: 합계
- `AVG`: 평균
- `MIN`, `MAX`: 최소/최대

```sql
SELECT category_id, COUNT(*) AS book_count, AVG(price) AS avg_price
FROM books
GROUP BY category_id;
```

`GROUP BY`를 쓰면 이제 한 행이 아니라 그룹 단위로 생각해야 합니다. 그래서 `WHERE`와 `HAVING`도 역할이 다릅니다.

- `WHERE`: 그룹핑 전 행 필터
- `HAVING`: 그룹핑 후 결과 필터
#### 5. 정렬과 페이징은 조회 설계의 마지막 단계다

목록 API는 대개 정렬과 페이징이 함께 붙습니다.

```sql
SELECT id, title, price
FROM books
WHERE price >= 10000
ORDER BY created_at DESC, id DESC
LIMIT 20 OFFSET 0;
```

실무에서는 `ORDER BY` 기준 컬럼에 인덱스가 없으면 페이지가 뒤로 갈수록 느려질 수 있습니다. 그래서 정렬은 화면 요구사항이 아니라 성능 설계와도 연결됩니다.

#### 6. 변경 SQL은 조건과 영향 범위를 먼저 봐야 한다

조회보다 더 위험한 SQL은 변경문입니다.

```sql
UPDATE books
SET price = price * 1.1
WHERE category_id = 3;
```

이때 가장 먼저 봐야 할 것은 `WHERE`가 맞는지입니다. 조건이 빠진 `UPDATE`나 `DELETE`는 전체 데이터를 바꿉니다. 서비스 코드에서도 같은 기준이 필요합니다.

#### 7. Java 개발자는 SQL을 어느 수준까지 알아야 하나

초중급 Java 개발자라면 최소한 아래는 직접 읽고 설명할 수 있어야 합니다.

- `SELECT`, `INSERT`, `UPDATE`, `DELETE`
- `INNER JOIN`, `LEFT JOIN`
- `GROUP BY`, `HAVING`
- `ORDER BY`, `LIMIT/OFFSET`
- PK, FK, UNIQUE, CHECK 같은 기본 제약조건
이 정도가 잡혀 있어야 JPA와 Querydsl도 단순 복붙이 아니라 설계 도구로 쓸 수 있습니다.

#### 8. Querydsl과 JPA로 이어지는 연결점

이 장 다음 문서들이 중요한 이유는 SQL 기본기가 바로 거기서 재사용되기 때문입니다.

- Querydsl의 `select`, `from`, `join`, `where`는 SQL 조회 구조를 코드로 옮긴 것입니다.
- JPA의 연관관계와 fetch 전략도 결국 어떤 JOIN SQL이 나갈지와 연결됩니다.
- 쿼리 최적화는 SQL을 모르면 증상을 봐도 원인을 해석하기 어렵습니다.
#### 자주 하는 실수

- JOIN 조건 없이 테이블을 붙여 카티전 곱을 만드는 것
- `GROUP BY` 없이 집계와 일반 컬럼을 섞는 것
- `LEFT JOIN`이 필요한 상황에서 `JOIN`을 써서 데이터가 빠지는 것
- 정렬 기준 없이 페이징을 걸어 결과가 흔들리는 것
- 변경문에서 `WHERE` 범위를 충분히 검토하지 않는 것

### ✏️ SQL 기본기 직접 해보기

두 테이블을 JOIN해 그룹별 집계(GROUP BY)를 구하는 SQL을 작성하라. 별도 파일은 없습니다.

!!! example "실습 순서"

    1. **demo 서버 실행** — `demo` 프로젝트 루트에서 `./mvnw spring-boot:run`
    2. **H2 콘솔 접속** — `http://localhost:8080/h2-console` 에서 JDBC URL `jdbc:h2:mem:localdb`로 접속합니다.
    3. **SQL 입력·확인** — `CREATE TABLE`·`INSERT`로 테이블 두 개와 데이터를 넣고, JOIN + `GROUP BY` 집계 SQL을 실행해 그룹별 결과를 확인합니다.

#### 정리

SQL은 ORM을 쓰더라도 사라지지 않습니다. Java 개발자에게 SQL 기본기는 DB와 애플리케이션 사이의 번역 감각에 가깝습니다. 결국 좋은 데이터 접근 코드는 SQL 구조를 이해한 상태에서만 제대로 설계할 수 있습니다.

#### 한 줄 정리

SQL 기본기는 문법 암기가 아니라, `조회 구조`, `관계`, `집계`, `변경 범위`를 읽는 감각입니다.

> 이 절을 읽은 뒤 풀어 볼 SQL 연습문제와 풀이는 [[guide-java-practice-sql]] 2~3절에 모았습니다.

---

## 7.6 쿼리 최적화

**🎯 목표**: 실행 계획을 보고 쿼리를 최적화한다.

[TOC]

#### 개요

이 절은 SQL을 작성한 뒤 한 단계 더 나아가, 왜 느린지 판단하고 어떤 방향으로 개선해야 하는지를 정리한 최적화 가이드입니다. 초중급 Java 개발자에게는 쿼리를 작성하는 능력만큼, 병목을 읽는 능력이 중요합니다.

#### 왜 중요한가

- 기능은 맞는데 응답이 느린 상황은 실무에서 매우 흔합니다.
- JPA, Querydsl, MyBatis를 쓰더라도 결국 데이터베이스는 SQL을 실행합니다.
- 따라서 실행 계획과 인덱스를 읽을 수 있어야 ORM의 한계도 판단할 수 있습니다.
#### 가장 먼저 볼 것

##### 1. 필요한 컬럼만 조회했는가

```sql
SELECT product_id, product_name, price
FROM products
WHERE category_id = 1;
```

`SELECT *`는 학습 단계에서는 편하지만, 실무에서는 네트워크 비용과 메모리 사용량까지 같이 늘립니다.

##### 2. 인덱스를 탈 수 있는 조건인가

```sql
-- 비추천
SELECT * FROM orders WHERE YEAR(order_date) = 2023;

-- 권장
SELECT * FROM orders
WHERE order_date BETWEEN '2023-01-01' AND '2023-12-31';
```

컬럼에 함수를 직접 적용하면 인덱스 활용이 깨질 수 있습니다.

#### 인덱스 설계 기본

```sql
CREATE INDEX idx_products_category_price ON products(category_id, price);
EXPLAIN SELECT *
FROM products
WHERE category_id = 1 AND price > 100;
```

인덱스는 아래 기준으로 검토합니다.

- WHERE 조건
- JOIN 조건
- ORDER BY
- 페이징 정렬 컬럼
복합 인덱스는 컬럼 순서가 중요하며, 실제 조회 패턴과 함께 봐야 합니다.

#### EXPLAIN으로 실행 계획 읽기

`EXPLAIN`은 쿼리가 어떤 순서로 실행될지 보여주는 도구입니다.

중점적으로 볼 항목은 아래와 같습니다.

- `type`: `ALL`이면 전체 스캔 가능성이 큽니다.
- `key`: 실제 사용된 인덱스입니다.
- `rows`: 읽을 것으로 예상하는 행 수입니다.
- `Extra`: `Using filesort`, `Using temporary` 같은 추가 비용을 확인합니다.

> 위 열 이름(`type`·`key`·`rows`·`Extra`)은 **MySQL `EXPLAIN` 기준**입니다. 아래 실습에서 쓰는 H2 콘솔은 이런 표 대신 실행 계획을 SQL 문장으로 보여 주고, 어떤 인덱스나 전체 스캔을 쓰는지는 그 안의 주석으로 표시합니다. DB마다 출력 형식이 다르므로, H2에서는 인덱스를 만들기 전후에 그 주석이 어떻게 바뀌는지를 비교합니다.

```sql
EXPLAIN SELECT
    c.category_name,
    p.product_name,
    p.price
FROM products p
JOIN categories c ON p.category_id = c.category_id
WHERE p.price > 50
ORDER BY p.price DESC;
```

#### 자주 보는 비효율 패턴

##### 1. 상관 서브쿼리 남용

```sql
-- 비효율적인 형태
SELECT p.product_name, p.price
FROM products p
WHERE p.price > (
    SELECT AVG(price)
    FROM products
    WHERE category_id = p.category_id
);
```

이 경우는 집계 결과를 미리 구해서 JOIN하는 방식이 더 읽기 쉽고 빠를 수 있습니다.

##### 2. 불필요한 LEFT JOIN

필터 조건 때문에 사실상 INNER JOIN처럼 동작하는 경우가 많습니다.

##### 3. 앞에 `%`가 붙는 LIKE 검색

```sql
SELECT * FROM products WHERE product_name LIKE '%phone%';
```

이런 검색은 일반 인덱스를 활용하기 어렵습니다.

#### 실무에서 자주 쓰는 개선 방향

##### 집계 쿼리 분리

복잡한 보고서 쿼리는 한 번에 끝내려 하지 말고, 중간 집계 결과를 만들어 단계적으로 분리할 수 있습니다.

##### 임시 테이블 또는 뷰 검토

반복되는 분석 쿼리는 뷰나 별도 집계 구조를 둘 수 있습니다.

```sql
CREATE VIEW product_sales_summary AS
SELECT p.product_id,
       p.product_name,
       SUM(oi.quantity) AS total_quantity,
       ROUND(SUM(oi.quantity * oi.unit_price), 2) AS total_revenue
FROM products p
LEFT JOIN order_items oi ON p.product_id = oi.product_id
GROUP BY p.product_id, p.product_name;
```

##### 캐시와 읽기 모델 고려

조회 빈도가 매우 높다면 인덱스만으로는 한계가 있습니다. 이때는 캐시, 읽기 전용 테이블, 비동기 집계까지 같이 검토합니다.

#### ORM과 연결해서 보기

##### JPA

- N+1 문제
- fetch join과 페이징 충돌
- 불필요한 지연 로딩
##### Querydsl

- 동적 쿼리는 편하지만, 결국 생성되는 SQL을 확인해야 합니다.
##### MyBatis

- 복잡한 조회 SQL을 명시적으로 다루기 좋지만, 인덱스 설계와 실행 계획 검토는 여전히 필요합니다.

N+1·fetch join과 페이징 같은 JPA 문제의 증상·원인·해결은 [[java-appendix-jpa-problems|부록 B — JPA 문제 해결]]에 모아 두었습니다.
#### 체크리스트

- 이 쿼리에 정말 필요한 컬럼만 조회하는가
- 인덱스를 탈 수 있는 조건인가
- `EXPLAIN` 결과에서 전체 스캔이 발생하는가
- 상관 서브쿼리를 JOIN으로 바꿀 수 있는가
- 정렬과 페이징 기준이 인덱스와 맞는가
- 문제를 SQL 하나로 해결하려다 지나치게 복잡해진 것은 아닌가

### ✏️ 쿼리 최적화 직접 해보기

느린 쿼리에 인덱스를 추가하기 전후로 실행 계획을 비교해 보라. 별도 파일은 없습니다.

!!! example "실습 순서"

    1. **demo 서버 실행** — `demo` 프로젝트 루트에서 `./mvnw spring-boot:run`
    2. **H2 콘솔 접속** — 7.5와 같은 H2 콘솔(`http://localhost:8080/h2-console`, JDBC URL `jdbc:h2:mem:localdb`)에 접속합니다.
    3. **SQL 입력·확인** — 조회 SQL 앞에 `EXPLAIN`을 붙여 실행하고, `CREATE INDEX`로 인덱스를 만든 뒤 같은 `EXPLAIN`을 재실행해 계획이 어떻게 달라지는지 확인합니다.

#### 정리

쿼리 최적화는 비밀스러운 트릭 모음이 아니라, 데이터 접근량을 줄이고 실행 계획을 읽는 기본기에서 시작합니다. 초중급 개발자라면 먼저 느린 이유를 설명할 수 있어야 하고, 그 다음에 개선안을 선택할 수 있어야 합니다.

#### 한 줄 정리

쿼리 최적화의 출발점은 빠른 SQL을 쓰는 것이 아니라, 느린 이유를 읽는 능력을 갖추는 데 있습니다.

---

## 7.7 Querydsl — 도입 판단과 기본 사용법

**🎯 목표**: Querydsl을 언제 도입할지 판단하고 기본 사용법을 익힌다.

#### 개요

이 절은 Querydsl을 언제 도입하고 어떻게 시작하는지 다룹니다. Querydsl은 단순히 JPQL을 다른 문법으로 바꾸는 도구가 아니라, **복잡한 조회를 더 안전하고 읽기 좋은 구조로 옮기기 위한 선택지**입니다.

이 절은 Querydsl이 무엇이고 언제 도입을 고려하는지, 도입 설정의 요지, 기본 문법·프로젝션·동적 쿼리의 대표 예제만 다룹니다. `demo` 프로젝트에 실습 환경을 꾸리는 전체 절차와 조회 리포지토리 전체 코드는 [[guide-java-querydsl-deep-dive]]에 모았습니다.

#### 왜 Querydsl이 필요한가

JPA를 쓰다 보면 기본 CRUD는 편하지만, 조회가 복잡해질수록 아래 문제가 빠르게 드러납니다.

- JPQL 문자열이 길어지고 오타에 취약해집니다.
- 동적 조건이 늘어나면서 `if` 분기가 복잡해집니다.
- DTO 조회와 조인 로직이 읽기 어려워집니다.
- 페이징과 count 최적화, fetch join 같은 조회 전략 판단이 까다로워집니다.
Querydsl은 이 지점에서 장점이 드러납니다. 핵심은 SQL을 숨기는 것이 아니라, **조회 구조를 타입 안전한 코드로 표현한다**는 데 있습니다.

#### Querydsl을 모든 곳에 쓰는 것이 답은 아니다

입문 단계에서 흔한 오해는 Querydsl을 도입하면 모든 조회를 다 Querydsl로 옮겨야 한다는 생각입니다. 실제로는 그럴 필요가 없습니다.

보통 더 현실적인 기준은 아래와 같습니다.

- 단순 CRUD와 간단한 단건 조회: Spring Data JPA
- 복잡한 검색 조건과 다중 조인: Querydsl
- 화면/API 전용 조회 DTO: Querydsl
즉, Querydsl은 JPA를 대체하는 기술이라기보다 **복잡한 조회를 분리하는 도구**로 보는 편이 맞습니다.

#### 참고 — 실무 프로젝트는 어디에 서 있는가

이 책이 참고 사례로 드는 실무 저장소도 아직 Querydsl을 사용하고 있지는 않습니다.

- `pom.xml`에 Querydsl 의존성이 없습니다.
- Q 타입 생성 설정이 없습니다.
- 리포지토리는 `JpaRepository`, `JpaSpecificationExecutor`, `@Query` 중심입니다.
- 예를 들어 `BookRepository`, `MemberRepository`, `LoanRepository`는 Spring Data JPA 방식으로 조회를 구성합니다.
즉, 이 묶음은 "이미 이렇게 구현돼 있다"는 설명이 아니라, **복잡한 조회가 더 커질 때 어떤 방향으로 확장할 수 있는가**를 설명하는 축입니다. 실습 환경 구성은 [[guide-java-querydsl-deep-dive]] 1절에서 `demo` 프로젝트에 직접 진행합니다.

#### 이 묶음에서 먼저 잡아야 할 세 가지

##### 1. Q 타입

Querydsl은 엔티티를 기반으로 `QMember`, `QBook`, `QLoan` 같은 Q 타입을 생성합니다. 이 타입이 있어야 문자열이 아니라 코드로 조건을 표현할 수 있습니다.

##### 2. `JPAQueryFactory`

실제 Querydsl 쿼리를 조합할 때 중심이 되는 객체입니다. 보통 설정에서 빈으로 등록하고 조회 리포지토리에서 주입받아 사용합니다.

##### 3. 조회 전용 구조

Querydsl은 단순 문법보다, **어디에 조회 로직을 둘 것인가**와 더 강하게 연결됩니다. 그래서 서비스에 직접 쿼리를 쌓기보다, 조회 전용 리포지토리나 커스텀 리포지토리 구조로 분리하는 편이 자연스럽습니다.

#### Spring Data JPA와 역할을 나누는 기준

Spring Data JPA와 Querydsl은 경쟁 관계가 아니라 역할 분담 관계로 보는 편이 자연스럽습니다.

- Spring Data JPA: 기본 CRUD, 단건 조회, 단순한 조건 조회
- Querydsl: 동적 검색, 여러 엔티티 조인, 목록 API, DTO 프로젝션, 복잡한 정렬과 페이지 조회
기준은 단순합니다. **애그리거트(함께 생성·수정되는 엔티티 묶음, 예: 주문과 주문 항목)의 생애주기를 다루는 작업**은 JPA 리포지토리가 맡고, **읽기 모델을 조립하는 작업**은 Querydsl 쿼리 쪽으로 보냅니다.

##### 참고 — 실무 저장소는 어디까지 와 있는가

실무 저장소는 이미 Spring Data JPA 구조를 적극적으로 사용하고 있습니다.

- `BookRepository`, `MemberRepository`, `LoanRepository` 등이 `JpaRepository`를 확장합니다.
- 일부 리포지토리는 `JpaSpecificationExecutor`도 함께 사용합니다.
- 단순 조회와 복합 조회는 메서드 이름 기반 쿼리와 `@Query`로 구성되어 있습니다.
반면 Querydsl fragment나 `JPAQueryFactory` 기반 구현은 아직 없습니다. 따라서 이 문서는 "현재 코드 설명"이라기보다, **현재 JPA 구조를 앞으로 어떻게 확장할 수 있는지 보여주는 설계 문서**에 가깝습니다.

즉, 실무 저장소는 Spring Data JPA 기본 리포지토리와 메서드 쿼리, `@Query`, Specification 기반 동적 조건 쪽에 서 있고, Querydsl fragment 구조는 이후 확장안으로 보는 편이 정확합니다.

##### 언제 `@Query`로 충분한가

모든 조회를 Querydsl로 옮길 필요는 없습니다. 아래 정도면 `@Query`나 쿼리 메서드로도 충분합니다.

- 단일 엔티티 중심의 단순 조회
- 조건이 거의 고정된 조회
- 조인 수가 적고 응답 형태가 안정적인 경우
반대로 아래부터는 Querydsl이 더 자연스럽습니다.

- 조건이 화면 입력에 따라 달라짐
- 정렬, 검색, 범위 조건이 함께 붙음
- 목록 API와 count 최적화가 중요함
- 엔티티가 아니라 DTO 조회가 중심임

기본 리포지토리와 조회 전용 fragment를 나누는 구조, `QuerydslPredicateExecutor`를 기본 해법으로 두지 않는 이유는 [[guide-java-querydsl-deep-dive]] 5절에 정리했습니다.

#### 프로젝트 구성에서 먼저 확인할 것

Spring Boot 3.x 이상의 Jakarta 환경에서는 Querydsl 의존성도 그 기준에 맞춰야 합니다.

```xml
<dependency>
    <groupId>com.querydsl</groupId>
    <artifactId>querydsl-jpa</artifactId>
    <version>5.1.0</version>
    <classifier>jakarta</classifier>
</dependency>

<dependency>
    <groupId>com.querydsl</groupId>
    <artifactId>querydsl-apt</artifactId>
    <version>5.1.0</version>
    <classifier>jakarta</classifier>
    <scope>provided</scope>
</dependency>
```

이 설정은 "Querydsl을 도입하려는 프로젝트" 기준 예시입니다. `demo` 프로젝트의 `pom.xml`에 실제로 추가하는 전체 절차는 [[guide-java-querydsl-deep-dive]] 1절에 있습니다.

> **Querydsl 유지 상태 (2026-12 확인)**: 원 프로젝트(`com.querydsl`)는 Maven Central의 마지막 릴리스가 **5.1.0(2024-01)** 이고 그 뒤로 새 릴리스가 없습니다. OpenFeign 조직이 포크(`io.github.openfeign.querydsl`)를 만들어 유지하고 있으며, 포크는 Java 패키지(`com.querydsl.*`)를 그대로 두고 그룹 ID만 바꿨으므로 소스의 import는 바꾸지 않아도 됩니다. 이 교재는 Spring Boot가 버전을 관리하는 원 프로젝트 좌표 5.1.0으로 실습하고, 포크로 옮기는 방법은 [[java-appendix-libraries|부록 C — 라이브러리 선택 가이드]] 5절에 정리했습니다([OpenFeign 포크 저장소](https://github.com/OpenFeign/querydsl)). 또 CVE-2024-49203은 `orderBy`처럼 정렬 조건에 사용자 입력을 그대로 넣으면 HQL 주입이 가능하다는 보고입니다. 프로젝트 측이 이의를 제기한(disputed) 항목이지만, 정렬 조건은 요청 문자열을 그대로 쓰지 말고 허용한 필드 목록에서 골라 만듭니다.

도입 초기에 가장 많이 막히는 부분도 설정 자체보다 아래입니다.

- Q 타입이 생성되지 않음
- generated sources 경로를 IDE가 인식하지 못함
- Jakarta/JPA 버전 조합이 맞지 않음
- DTO 프로젝션 구조가 어긋남

#### 도입 설정의 요지

의존성만으로는 끝나지 않습니다. 현재 start.spring.io 생성물은 Lombok을 포함하면 `maven-compiler-plugin`에 `annotationProcessorPaths`가 이미 명시되어 있는데, **이 설정이 있으면 classpath의 애너테이션 프로세서 자동 발견이 꺼져서** `querydsl-apt`가 실행되지 않고 Q타입이 생성되지 않습니다. 그래서 `annotationProcessorPaths`에 `querydsl-apt`를 함께 등록하는 것이 **필수 단계**입니다. `<build>`의 `maven-compiler-plugin` 설정에서 기존 Lombok 경로 옆에 추가합니다.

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

쿼리를 조합하는 `JPAQueryFactory`는 빈으로 등록해 두고 조회 리포지토리에서 주입받습니다.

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

실습용 엔티티(Team·Member·Book·Loan·Order), Gradle 설정, Q타입 생성 확인 절차는 [[guide-java-querydsl-deep-dive]] 1절을 봅니다. 아래 `queryFactory` 체인 예시는 발췌 스니펫입니다.

#### 기본 문법 — JPQL과 비교하기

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

##### 자주 쓰는 조건식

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

##### 조인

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

정렬·페이징·페치 조인·집계·서브쿼리 문법은 [[guide-java-querydsl-deep-dive]] 2절에 있습니다.

#### 프로젝션 — DTO로 필요한 필드만 조회하기

엔티티를 그대로 노출하면 조회 범위가 과해지고, 연관관계 로딩과 직렬화 이슈가 따라오기 쉽습니다. DTO 프로젝션은 조회 결과를 필요한 형태로 제한하는 가장 현실적인 방법입니다.

Spring Data JPA 공식 문서만으로도 인터페이스 기반 프로젝션, DTO 생성자 프로젝션, 동적 프로젝션, `Page`/`Slice` 조회가 가능합니다. 따라서 **DTO 조회 = 반드시 Querydsl**은 아닙니다.

```java
List<MemberDto> result = queryFactory
        .select(Projections.constructor(MemberDto.class,
                member.username,
                member.age))
        .from(member)
        .fetch();
```

생성자 기반이지만, 컴파일 시점에 타입 불일치를 완전히 잡아주지는 못합니다.

##### 어떤 방식을 선택할까

- 단순 조회: `fields` 또는 `constructor`
- 타입 안정성 중시: `@QueryProjection`
- 외부 라이브러리 의존 최소화: `constructor`
정답은 하나가 아니라, 팀의 기준과 DTO 관리 방식에 따라 달라집니다.

책 기준으로는 아래처럼 정리해두면 판단이 쉬워집니다.

- 빠르게 읽히는 조회 모델이 필요하다: DTO 프로젝션
- 엔티티 변경이 이어지는 흐름이다: 엔티티 조회
- DTO가 Querydsl 의존을 가져도 괜찮고 컴파일 안정성이 더 중요하다: `@QueryProjection`
- DTO를 순수하게 유지하고 싶다: `constructor` 또는 `fields`

`Projections.bean`·`fields`, 별칭(`as`), `@QueryProjection` 예제는 [[guide-java-querydsl-deep-dive]] 3절에 있습니다.

#### 동적 쿼리 — 조건 메서드를 조합하기

단순 조회는 JPA 메서드 쿼리로도 충분할 때가 많습니다. 하지만 조건이 늘어나고, 일부 조건만 선택적으로 들어오는 순간 코드가 급격히 복잡해집니다. 이때 Querydsl은 구조를 정리하는 데 매우 유용합니다.
실무에서 진짜 어려운 것은 문법보다도, 조건을 어디까지 메서드로 나눌지, 어떤 조건을 검색 DTO에 묶을지, Querydsl 타입을 어느 계층까지 노출할지 판단하는 일입니다.

##### `BooleanExpression` 분리 방식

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

##### 어떤 방식을 더 추천하는가
- 조건이 적고 단순할 때: `BooleanBuilder`
- 조건이 많고 재사용해야 할 때: `BooleanExpression` 분리 방식
초중급 개발자 기준으로는 결국 **조건 메서드 분리 방식**에 익숙해지는 것이 더 중요합니다.
이때 기준을 하나 더 두면 좋습니다.

- 서비스 계층은 검색 조건 DTO를 넘깁니다.
- Querydsl 전용 `BooleanExpression` 조합은 조회 리포지토리 안에 둡니다.
이렇게 나누면 서비스는 비즈니스 흐름에 집중하고, 조회 기술 세부사항은 리포지토리에 가둘 수 있습니다.

`BooleanBuilder` 방식, 검색 조건 DTO와 함께 쓰는 예제는 [[guide-java-querydsl-deep-dive]] 4절에, 이 조건 메서드를 담는 조회 전용 리포지토리(`MemberQueryRepositoryImpl`) 전체 코드와 테스트는 6절에 있습니다.

#### 자주 하는 실수

- Querydsl을 붙였는데도 서비스 계층에 조회 로직을 쌓는 것
- 모든 조회를 엔티티 반환으로 통일하는 것
- `PredicateExecutor` 하나로 검색 API를 끝내려는 것
- CRUD 리포지토리와 목록 조회 리포지토리의 책임을 구분하지 않는 것

#### 공식 문서 기준으로 더 보면 좋은 자료

- [Querydsl GitHub](https://github.com/querydsl/querydsl)
- [Spring Data JPA Reference](https://docs.spring.io/spring-data/jpa/reference/)
#### 정리

Querydsl 도입의 핵심은 설정을 완료하는 데 있지 않습니다. 어떤 조회가 복잡해지고 있는지, 그 조회를 더 안전하고 유지보수하기 좋은 구조로 바꾸기 위해 Querydsl을 어디에 적용할지를 판단하는 데 있습니다.

#### 한 줄 정리

Querydsl 입문의 핵심은 `문법`보다, **복잡한 조회를 어떤 구조로 분리할 것인가를 판단하는 것**입니다.

---

## 7.8 조회 전략 — 페이징과 성능

**🎯 목표**: Querydsl 페이징과 성능을 다룬다.

### 개요

이 절은 Querydsl을 사용할 때 가장 자주 부딪히는 **목록 API, 페이징, count 쿼리, fetch join, N+1** 문제를 실무 기준으로 정리한 가이드입니다. Querydsl의 난이도는 문법이 아니라 **조회 전략**에서 올라갑니다.

#### 이 문서의 역할

앞 절에서 Querydsl 조회 문법을 정리했다면, 이제는 같은 조회를 **어떻게 더 적게 읽고, 더 안정적으로 페이지로 나눌지**를 결정해야 합니다. 이 절은 이 장의 마무리이자, 이후 API 설계를 현실로 끌어내리는 문서입니다.

아래 예제는 Querydsl 코드로 쓰지만, 다루는 판단(content/count 분리, fetch join 구분, DTO 조회, `Slice`)은 뒤 8번 항목처럼 조회 전략 자체에 관한 것입니다. 같은 페이징을 Spring Data JPA 메서드 쿼리로 표현한 비교 기준과 실행 확인 절차는 [[guide-java-querydsl-deep-dive]] 7절에 있습니다.

#### 1. 페이지 조회는 사실 두 개의 쿼리입니다

목록 API를 `Page`로 반환한다면 보통 두 종류의 쿼리를 생각해야 합니다.

- 현재 페이지의 실제 데이터 목록을 가져오는 content 쿼리
- 전체 개수를 계산하는 count 쿼리
둘의 목적이 다르기 때문에, 같은 모양으로 만들 필요가 없습니다.

```java
List<MemberListItem> content = queryFactory
        .select(Projections.constructor(MemberListItem.class,
                member.id,
                member.username,
                member.age,
                team.name))
        .from(member)
        .leftJoin(member.team, team)
        .where(usernameEq(condition.username()))
        .orderBy(member.id.desc())
        .offset(pageable.getOffset())
        .limit(pageable.getPageSize())
        .fetch();

Long total = queryFactory
        .select(member.count())
        .from(member)
        .where(usernameEq(condition.username()))
        .fetchOne();
```

content 쿼리는 화면에 필요한 데이터를 읽는 데 집중하고, count 쿼리는 전체 개수 계산에만 집중해야 합니다.

#### 2. count 쿼리는 복사본이 아니라 별도 설계입니다

실무에서 가장 흔한 실수는 content 쿼리를 거의 그대로 복사해서 count 쿼리를 만드는 것입니다. 하지만 count 쿼리에는 보통 아래가 불필요합니다.

- 불필요한 `left join`
- DTO projection
- `fetch join`
- 복잡한 `order by`
즉, count 쿼리는 "같은 쿼리의 축약판"이 아니라 **전체 개수 계산 전용 쿼리**로 다시 보는 편이 맞습니다.

#### 3. `fetchResults()`에 의존하지 않습니다

예전 Querydsl 예제에서는 `fetchResults()`나 `fetchCount()`를 많이 볼 수 있지만, Querydsl 릴리즈 노트는 복잡한 `group by`나 `having`이 있는 경우 이 방식에 한계가 있음을 분명히 드러냅니다. 출판 기준에서는 **content 쿼리와 count 쿼리를 직접 분리하는 방식**을 기본값으로 두는 편이 안전합니다.

#### 4. `PageableExecutionUtils`는 최적화 도구입니다

항상 count 쿼리를 바로 실행할 필요는 없습니다. 마지막 페이지가 명확하거나 결과 크기로 전체 개수를 유추할 수 있는 경우에는 `PageableExecutionUtils`를 사용할 수 있습니다.

```java
return PageableExecutionUtils.getPage(content, pageable, () ->
        queryFactory
                .select(member.count())
                .from(member)
                .where(usernameEq(condition.username()))
                .fetchOne()
);
```

하지만 이것은 **count를 없애 주는 마법**이 아닙니다. count 쿼리를 언제 늦게 실행할지 도와주는 최적화 도구일 뿐입니다.

#### 5. fetch join은 상세 조회와 목록 조회를 구분해서 씁니다

`fetch join`은 N+1 문제를 줄이는 데 강력하지만, 페이지 조회에 무조건 좋은 선택은 아닙니다.

특히 Hibernate 공식 문서는 **fetch join은 제한된 결과나 페이지 조회에서 보통 피하는 편이 좋다**고 설명합니다. Hibernate 7.3 이하에서는 컬렉션 fetch join에 페이징을 걸면 DB가 아니라 메모리에서 페이징했습니다. 결과 전체를 읽은 뒤 잘라 내므로 중복, 메모리 사용 증가, 예상과 다른 row 수 같은 문제가 쉽게 생겼습니다. Spring Boot 4.1이 쓰는 Hibernate 7.4부터는 이 조합도 DB에서 페이징하도록 바뀌었습니다(`limitInMemory` 힌트를 주면 예전 방식으로 돌아갑니다). 그래도 목록마다 컬렉션 엔티티를 통째로 읽는 비용은 그대로라서 아래 구분은 유지합니다.

책 기준에서는 아래처럼 구분하는 편이 자연스럽습니다.

- 상세 조회: 필요하면 fetch join 사용
- 목록 조회: DTO projection + 필요한 조인만 사용
- 컬렉션 탐색이 늦게 일어나는 경우: 배치 크기 최적화 검토
#### 6. 목록 API의 기본값은 DTO projection입니다

목록 화면은 보통 엔티티 전체가 아니라 일부 필드만 필요합니다. 이때 엔티티를 그대로 노출하는 것보다 DTO projection이 더 안전합니다.

```java
List<MemberListItem> content = queryFactory
        .select(Projections.constructor(MemberListItem.class,
                member.id,
                member.username,
                member.age,
                team.name))
        .from(member)
        .leftJoin(member.team, team)
        .fetch();
```

이 방식의 장점은 다음과 같습니다.

- API 응답 모양이 엔티티 구조에 덜 끌려갑니다.
- 목록 조회와 상세 조회의 목적을 분리하기 쉽습니다.
- 불필요한 연관 엔티티 로딩을 줄이기 좋습니다.
#### 7. `Page`가 꼭 필요하지 않다면 `Slice`도 고려합니다

무한 스크롤이나 "다음 페이지가 있는지만" 알면 되는 화면이라면 전체 count가 꼭 필요하지 않을 수 있습니다. 이 경우 `Page` 대신 `Slice`를 고려하면 count 쿼리 자체를 생략할 수 있습니다.

기준은 단순합니다.

- 전체 페이지 수가 필요하다: `Page`
- 다음 페이지 존재 여부만 필요하다: `Slice`
#### 8. N+1은 Querydsl 문법 문제가 아닙니다

N+1은 Querydsl 자체의 문제가 아니라 **조회 전략 문제**입니다. 해결도 문법 암기가 아니라 아래 선택에서 나옵니다.

- 지금 이 API가 목록인가 상세인가
- 엔티티가 필요한가 DTO면 충분한가
- 조인을 즉시 가져와야 하는가, 나중에 배치로 읽어도 되는가
- count 쿼리를 정말 정확히 계산해야 하는가
즉, 성능 최적화의 핵심은 Querydsl 문장을 더 복잡하게 쓰는 것이 아니라 **읽기 모델을 더 정확히 정의하는 것**입니다.

#### 자주 하는 실수

- content 쿼리와 count 쿼리를 거의 똑같이 만드는 것
- 목록 API에 컬렉션 fetch join을 붙이는 것
- DTO 대신 엔티티를 그대로 응답에 노출하는 것
- `Page`가 꼭 필요하지 않은데도 습관적으로 count를 계산하는 것
- 성능 문제를 Querydsl 문법 부족으로 오해하는 것

N+1, 컬렉션 fetch join과 페이징 같은 JPA 문제를 증상부터 찾아보려면 [[java-appendix-jpa-problems|부록 B — JPA 문제 해결]]을 봅니다.

#### 공식 문서

- [Spring Data Commons - PageableExecutionUtils](https://docs.spring.io/spring-data/commons/docs/current/api/org/springframework/data/support/PageableExecutionUtils.html)
- [Spring Data JPA - Projections](https://docs.spring.io/spring-data/jpa/reference/repositories/projections.html)
- [Hibernate ORM User Guide](https://docs.hibernate.org/orm/current/userguide/html_single/)
- [Querydsl GitHub](https://github.com/querydsl/querydsl)
- [Querydsl Releases](https://github.com/querydsl/querydsl/releases) · [OpenFeign 포크](https://github.com/OpenFeign/querydsl)

#### 정리

Querydsl 페이징 최적화의 핵심은 메서드를 외우는 것이 아니라 **목록 조회, count 계산, 연관 로딩 전략을 목적에 따라 분리하는 것**입니다. 상세 조회와 목록 조회를 같은 방식으로 다루면 성능과 구조가 함께 흔들립니다.

#### 한 줄 정리

Querydsl 페이징과 성능의 핵심은 **content 쿼리, count 쿼리, fetch join, DTO 조회를 같은 문제로 보지 않는 것**입니다.

---

## 관련 실습 과제

- [[guide-java-practice-spring-library]] — 🧪 실습 과제 2 — 도서 대여 REST API (Spring Boot + JPA + H2)
- [[guide-java-practice-layered-quotation]] — 🧪 실습 과제 3 — 견적·계약 업무 (4계층 + Command/Query + MyBatis)

## 관련 페이지

- [[java-appendix-annotations]] — 부록 A: JPA 매핑·조회 애너테이션 빠른 참조
- [[java-appendix-jpa-problems]] — 부록 B: N+1·fetch join·페이징 등 JPA 문제 해결
- [[java-appendix-libraries]] — 부록 C: Querydsl(OpenFeign 포크)·DB 마이그레이션 등 라이브러리 선택
- [[concept-jpa-enum-mapping]] — `@Enumerated` STRING 매핑 이유
- [[guide-java-practice-sql]] — 실습: DB 설계 시나리오·SQL 연습문제와 풀이·자주 묻는 질문
- [[guide-java-querydsl-deep-dive]] — 심화: Querydsl 실습 환경·통합 전략·조회 리포지토리 전체 코드
