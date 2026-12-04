---
title: "Java 스터디 — 데이터 접근과 SQL"
type: source
tags: [java, study, ch07]
sources: [java-study/java-study-ch07-데이터접근과SQL.md]
created: 2026-04-18
updated: 2026-12-04
---

# 데이터 접근과 SQL

## 🎯 이 장에서 배우는 것

- DB 설계·정규화·인덱스의 판단 기준
- SQL 기본기(DDL·DML·JOIN·집계)와 쿼리 최적화
- Querydsl로 타입 안전 동적 쿼리

**단계**: 2단계 — Spring & 웹 백엔드 · **앞 장**: [[java-study-ch06]] · **다음 장**: [[java-study-ch08]]

> **따라 하는 법**: 위에서 아래로 읽으며 코드를 직접 쳐본다. SQL을 직접 쳐보고, 7.12 연습문제와 Querydsl 예제를 따라 만든다. 깊이: [[entity-querydsl]]·[[concept-db-connection-pool]].

---

## 7.0 데이터베이스 설계

**🎯 목표**: 정규화·키·관계를 고려해 DB를 설계한다.

#### 개요

이 문서는 서비스 요구사항을 관계형 데이터베이스 구조로 옮길 때 어떤 순서와 기준으로 설계해야 하는지 정리한 출판용 가이드입니다. JPA를 쓰든 MyBatis를 쓰든, 결국 애플리케이션은 **잘 설계된 테이블과 제약조건 위에서만 안정적으로 동작**합니다.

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

- 추가시나리오 예제 (→ 7.0-1)
이 문서는 본문에서 설명한 `개체 -> 관계 -> 제약조건 -> 인덱스` 기준을 다른 도메인에 다시 적용해 보는 연습 자료입니다. 첫 시나리오는 예시처럼 읽고, 뒤 시나리오는 직접 설계해 보는 방식으로 활용하면 좋습니다.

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

## 7.0-1 추가시나리오 예제

**🎯 목표**: 추가 시나리오로 설계 감각을 넓힌다.

아래 시나리오 다섯 개는 가상의 기획자가 전달한 서비스 요구사항을 따옴표 안에 그대로 옮긴 것입니다. 7.0에서 잡은 `개체 -> 관계 -> 제약조건 -> 인덱스` 순서를 다른 도메인에 다시 적용해 보는 연습 자료로, 시나리오 1은 요구사항을 테이블 정의서까지 옮긴 풀이 예시를 함께 싣고, 시나리오 2~5는 같은 방식으로 직접 설계해 보는 과제입니다.

### 시나리오 1: 온라인 학습 플랫폼

"우리 서비스는 학생과 교사가 온라인에서 효과적으로 학습할 수 있는 교육 플랫폼을 목표로 합니다. 사용자는 학생과 교사로 구분되어 회원가입 및 로그인할 수 있어야 합니다. 교사는 다양한 주제의 강의를 생성하고, 각 강의에는 제목, 설명, 난이도, 대상 학년이 포함되어야 합니다.

강의 내에서 교사는 여러 개의 강의 자료(문서, 비디오, 퀴즈 등)를 업로드할 수 있어야 하며, 각 자료는 특정 순서로 정렬되어야 합니다. 학생들은 강의에 등록하고, 진도율을 확인할 수 있어야 합니다.

상호작용을 위해 학생들은 각 강의 자료에 질문을 남길 수 있으며, 교사나 다른 학생들이 이에 답변할 수 있어야 합니다. 또한 질문에 대한 추가 질문(대댓글)도 가능해야 합니다.

효과적인 학습 관리를 위해 각 학생의 퀴즈 점수와 과제 제출 현황을 추적할 수 있어야 하며, 교사는 전체 학생의 성취도를 대시보드에서 확인할 수 있어야 합니다.

마지막으로, 검색 기능을 통해 학생들이 관심 있는 주제나 키워드로 강의를 찾을 수 있도록 각 강의에는 여러 주제 태그를 지정할 수 있어야 합니다."

### 온라인 학습 플랫폼 테이블 정의서

위 요구사항을 관계형 스키마로 옮기면 아래 테이블 20개가 나옵니다. 표 하나가 테이블 하나이고, 각 행은 그 테이블의 컬럼입니다. 어떤 문장이 어떤 테이블·FK로 바뀌었는지 대응시키며 읽습니다.

#### 1. 사용자(users)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 사용자 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| email | VARCHAR(255) | 이메일 주소 | UNIQUE, NOT NULL |
| password | VARCHAR(255) | 비밀번호(해시화) | NOT NULL |
| name | VARCHAR(100) | 사용자 이름 | NOT NULL |
| user_type | ENUM('student', 'teacher') | 사용자 타입 | NOT NULL |
| created_at | DATETIME | 생성 일시 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | DATETIME | 수정 일시 | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |
#### 2. 학생(students)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 학생 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| user_id | INT | 사용자 ID | FOREIGN KEY (users.id), UNIQUE, NOT NULL |
| grade_level | VARCHAR(50) | 학년 정보 | NULL |
| created_at | DATETIME | 생성 일시 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | DATETIME | 수정 일시 | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |
#### 3. 교사(teachers)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 교사 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| user_id | INT | 사용자 ID | FOREIGN KEY (users.id), UNIQUE, NOT NULL |
| specialization | VARCHAR(100) | 전문 분야 | NULL |
| created_at | DATETIME | 생성 일시 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | DATETIME | 수정 일시 | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |
#### 4. 강의(courses)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 강의 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| teacher_id | INT | 교사 ID | FOREIGN KEY (teachers.id), NOT NULL |
| title | VARCHAR(255) | 강의 제목 | NOT NULL |
| description | TEXT | 강의 설명 | NULL |
| difficulty | ENUM('beginner', 'intermediate', 'advanced') | 난이도 | NOT NULL |
| target_grade | VARCHAR(50) | 대상 학년 | NULL |
| created_at | DATETIME | 생성 일시 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | DATETIME | 수정 일시 | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |
#### 5. 강의 자료(course_contents)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 강의 자료 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| course_id | INT | 강의 ID | FOREIGN KEY (courses.id), NOT NULL |
| title | VARCHAR(255) | 자료 제목 | NOT NULL |
| content_type | ENUM('document', 'video', 'quiz', 'assignment') | 자료 타입 | NOT NULL |
| order_index | INT | 자료 순서 | NOT NULL |
| created_at | DATETIME | 생성 일시 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | DATETIME | 수정 일시 | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |
#### 6. 문서(contents)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 문서 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| content_id | INT | 강의 자료 ID | FOREIGN KEY (course_contents.id), UNIQUE, NOT NULL |
| content_type | ENUM | 구분 (video/document) | NOT NULL |
| file_path | VARCHAR(255) | 파일 경로 | NOT NULL |
| file_type | VARCHAR(50) | 파일 타입 | NOT NULL |
#### 7. 비디오(videos)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 비디오 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| content_id | INT | 강의 자료 ID | FOREIGN KEY (course_contents.id), UNIQUE, NOT NULL |
| video_url | VARCHAR(255) | 비디오 URL | NOT NULL |
| duration | INT | 비디오 길이(초) | NULL |
#### 8. 퀴즈(quizzes)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 퀴즈 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| content_id | INT | 강의 자료 ID | FOREIGN KEY (course_contents.id), UNIQUE, NOT NULL |
| title | VARCHAR(255) | 퀴즈 제목 | NOT NULL |
| total_points | INT | 총 점수 | DEFAULT 100, NOT NULL |
#### 9. 퀴즈 문항(quiz_questions)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 문항 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| quiz_id | INT | 퀴즈 ID | FOREIGN KEY (quizzes.id), NOT NULL |
| question_text | TEXT | 문제 내용 | NOT NULL |
| question_type | ENUM('multiple_choice', 'true_false', 'short_answer') | 문제 타입 | NOT NULL |
| points | INT | 배점 | DEFAULT 1, NOT NULL |
| order_index | INT | 문제 순서 | NOT NULL |
#### 10. 퀴즈 보기(quiz_options)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 보기 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| question_id | INT | 문항 ID | FOREIGN KEY (quiz_questions.id), NOT NULL |
| option_text | TEXT | 보기 내용 | NOT NULL |
| is_correct | BOOLEAN | 정답 여부 | NOT NULL |
| order_index | INT | 보기 순서 | NOT NULL |
#### 11. 과제(assignments)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 과제 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| content_id | INT | 강의 자료 ID | FOREIGN KEY (course_contents.id), UNIQUE, NOT NULL |
| title | VARCHAR(255) | 과제 제목 | NOT NULL |
| description | TEXT | 과제 설명 | NULL |
| due_date | DATETIME | 제출 기한 | NULL |
#### 12. 질문(questions)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 질문 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| content_id | INT | 강의 자료 ID | FOREIGN KEY (course_contents.id), NOT NULL |
| student_id | INT | 학생 ID | FOREIGN KEY (students.id), NOT NULL |
| content | TEXT | 질문 내용 | NOT NULL |
| created_at | DATETIME | 생성 일시 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | DATETIME | 수정 일시 | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |
#### 13. 답변(answers)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 답변 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| question_id | INT | 질문 ID | FOREIGN KEY (questions.id), NOT NULL |
| user_id | INT | 사용자 ID | FOREIGN KEY (users.id), NOT NULL |
| parent_answer_id | INT | 부모 답변 ID | FOREIGN KEY (answers.id), NULL |
| content | TEXT | 답변 내용 | NOT NULL |
| created_at | DATETIME | 생성 일시 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | DATETIME | 수정 일시 | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |
#### 14. 퀴즈 제출(quiz_submissions)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 제출 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| quiz_id | INT | 퀴즈 ID | FOREIGN KEY (quizzes.id), NOT NULL |
| student_id | INT | 학생 ID | FOREIGN KEY (students.id), NOT NULL |
| score | INT | 획득 점수 | NOT NULL |
| submitted_at | DATETIME | 제출 일시 | DEFAULT CURRENT_TIMESTAMP |
#### 15. 퀴즈 답안(quiz_answers)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 답안 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| submission_id | INT | 제출 ID | FOREIGN KEY (quiz_submissions.id), NOT NULL |
| question_id | INT | 문항 ID | FOREIGN KEY (quiz_questions.id), NOT NULL |
| selected_option_id | INT | 선택한 보기 ID | FOREIGN KEY (quiz_options.id), NULL |
| answer_text | TEXT | 주관식 답변 | NULL |
| is_correct | BOOLEAN | 정답 여부 | NOT NULL |
| points_earned | INT | 획득 점수 | NOT NULL |
#### 16. 과제 제출(assignment_submissions)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 제출 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| assignment_id | INT | 과제 ID | FOREIGN KEY (assignments.id), NOT NULL |
| student_id | INT | 학생 ID | FOREIGN KEY (students.id), NOT NULL |
| submission_file | VARCHAR(255) | 제출 파일 경로 | NULL |
| submission_text | TEXT | 제출 내용 | NULL |
| status | ENUM('pending', 'graded') | 상태 | DEFAULT 'pending', NOT NULL |
| grade | INT | 성적 | NULL |
| feedback | TEXT | 피드백 | NULL |
| submitted_at | DATETIME | 제출 일시 | DEFAULT CURRENT_TIMESTAMP |
#### 17. 태그(tags)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 태그 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| name | VARCHAR(50) | 태그 이름 | UNIQUE, NOT NULL |
| created_at | DATETIME | 생성 일시 | DEFAULT CURRENT_TIMESTAMP |
#### 18. 강의-태그(course_tags)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 관계 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| course_id | INT | 강의 ID | FOREIGN KEY (courses.id), NOT NULL |
| tag_id | INT | 태그 ID | FOREIGN KEY (tags.id), NOT NULL |

> 인덱스: UNIQUE (course_id, tag_id) — 중복 방지

#### 19. 학생-강의(student_courses)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 등록 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| student_id | INT | 학생 ID | FOREIGN KEY (students.id), NOT NULL |
| course_id | INT | 강의 ID | FOREIGN KEY (courses.id), NOT NULL |
| progress_percentage | FLOAT | 진도율(%) | DEFAULT 0, NOT NULL |
| enrolled_at | DATETIME | 등록 일시 | DEFAULT CURRENT_TIMESTAMP |
| last_accessed_at | DATETIME | 마지막 접속 일시 | DEFAULT CURRENT_TIMESTAMP |

> 인덱스: UNIQUE (student_id, course_id) — 중복 방지

#### 20. 학생 컨텐츠 진도(student_content_progress)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 진도 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| student_id | INT | 학생 ID | FOREIGN KEY (students.id), NOT NULL |
| content_id | INT | 강의 자료 ID | FOREIGN KEY (course_contents.id), NOT NULL |
| is_completed | BOOLEAN | 완료 여부 | DEFAULT FALSE, NOT NULL |
| last_accessed_at | DATETIME | 마지막 접속 일시 | DEFAULT CURRENT_TIMESTAMP |
| completed_at | DATETIME | 완료 일시 | NULL |

> 인덱스: UNIQUE (student_id, content_id) — 중복 방지

##### 시나리오 2: 레시피 공유 애플리케이션

"우리 앱은 요리 애호가들이 자신만의 레시피를 공유하고 다른 사람들의 레시피를 발견할 수 있는 플랫폼을 제공합니다. 사용자는 고유 아이디로 가입하여 프로필을 설정할 수 있으며, 각 프로필에는 요리 전문 분야와 짧은 자기소개가 포함됩니다.

사용자는 레시피를 등록할 수 있으며, 각 레시피에는 제목, 요리 시간, 난이도, 재료 목록, 조리 단계, 완성된 요리 사진이 포함되어야 합니다. 조리 단계는 순서대로 표시되어야 하며, 각 단계마다 텍스트 설명과 선택적으로 사진을 추가할 수 있어야 합니다.

사용자들은 레시피에 별점을 매기고 리뷰를 남길 수 있으며, 리뷰에는 텍스트 설명과 함께 실제로 요리해본 사진을 첨부할 수 있어야 합니다. 레시피 작성자는 리뷰에 답변을 달 수 있어야 합니다.

사용자들이 원하는 레시피를 쉽게 찾을 수 있도록 요리 종류(한식, 중식, 양식 등), 재료, 조리 방법(찜, 볶음, 구이 등)에 따라 레시피를 분류하고 태그를 지정할 수 있어야 합니다.

추가 기능으로, 사용자들은 마음에 드는 레시피를 저장하여 나중에 쉽게 찾아볼 수 있어야 하며, 일주일치 식단을 계획할 수 있는 캘린더 기능도 제공되어야 합니다."

##### 시나리오 3: 프리랜서 마켓플레이스

"우리 플랫폼은 프리랜서와 프로젝트 의뢰인을 연결하는 마켓플레이스입니다. 사용자는 프리랜서나 의뢰인으로 회원가입하고 프로필을 작성할 수 있습니다. 프리랜서 프로필에는 이름, 직업, 전문 분야, 경력, 포트폴리오, 시간당 요율이 포함되어야 합니다.

의뢰인은 프로젝트를 등록할 수 있으며, 각 프로젝트에는 제목, 상세 설명, 필요한 기술, 예산 범위, 마감일이 명시되어야 합니다. 프리랜서들은 이에 맞춰 제안서를 제출할 수 있어야 하며, 제안서에는 가격 견적, 작업 기간, 접근 방식 등이 포함됩니다.

의뢰인은 제출된 제안서들을 검토하고 프리랜서를 선택할 수 있어야 하며, 계약이 체결되면 작업 진행 상태를 추적할 수 있어야 합니다. 작업은 여러 단계(마일스톤)로 나뉠 수 있으며, 각 단계가 완료될 때마다 결제가 이루어질 수 있어야 합니다.

프로젝트 완료 후에는 의뢰인과 프리랜서가 서로에 대한 리뷰와 평점을 남길 수 있어야 하며, 이는 각 사용자의 평판 점수에 반영됩니다.

효율적인 검색을 위해 프로젝트와 프리랜서 모두 관련 기술이나 산업 분야로 태그를 지정할 수 있어야 하며, 의뢰인은 필요한 기술을 갖춘 프리랜서를 쉽게 찾을 수 있어야 합니다."

##### 시나리오 4: 여행 계획 및 리뷰 플랫폼

"우리 서비스는 여행자들이 여행 경험을 공유하고 새로운 여행을 계획할 수 있는 플랫폼입니다. 사용자는 개인 프로필을 만들어 방문한 국가와 도시, 여행 스타일 등을 설정할 수 있습니다.

사용자는 방문한 장소에 대한 리뷰를 작성할 수 있으며, 각 리뷰에는 장소명, 방문 날짜, 평점, 상세 설명, 사진 등이 포함됩니다. 또한 방문한 장소의 카테고리(숙소, 식당, 관광지 등)를 지정하고 예산 범위, 추천 방문 시간대 등의 정보도 제공할 수 있어야 합니다.

사용자들은 다른 사람의 리뷰에 댓글을 남기거나 질문을 할 수 있으며, 리뷰 작성자는 이에 대해 답변할 수 있어야 합니다. 유용한 정보를 제공한 리뷰에는 '도움이 됨' 표시를 할 수 있습니다.

여행 계획 기능을 통해 사용자는 방문할 도시와 날짜를 선택하고, 일별 일정에 방문할 장소를 추가할 수 있어야 합니다. 계획된 여행은 다른 사용자들과 공유하거나 비공개로 설정할 수 있어야 합니다.

효과적인 검색을 위해 리뷰와 장소에는 지역, 활동 유형(모험, 문화, 휴식 등), 여행자 유형(가족, 커플, 솔로 등)에 따른 태그를 지정할 수 있어야 합니다."

##### 시나리오 5: 헬스케어 및 피트니스 트래킹 앱

"우리 앱은 사용자들이 건강 목표를 설정하고 일상적인 운동과 영양 섭취를 추적할 수 있는 종합적인 헬스케어 플랫폼입니다. 사용자는 가입 시 기본 정보(나이, 성별, 키, 체중)와 함께 건강 목표(체중 감량, 근육 증가, 전반적인 건강 개선 등)를 설정할 수 있습니다.

사용자는 매일의 운동 세션을 기록할 수 있으며, 각 세션에는 운동 유형, 지속 시간, 강도, 소모 칼로리, 운동 중 느낌 등을 포함할 수 있습니다. 특히 웨이트 트레이닝의 경우 각 운동별 세트, 횟수, 무게를 상세히 기록할 수 있어야 합니다.

식단 추적 기능을 통해 사용자는 매 끼니마다 섭취한 음식과 양을 기록할 수 있으며, 이를 통해 총 칼로리와 영양소(단백질, 탄수화물, 지방, 비타민 등) 섭취량을 자동으로 계산해야 합니다.

사용자들은 자신만의 운동 루틴이나 건강식 레시피를 커뮤니티에 공유할 수 있으며, 다른 사용자들은 이에 댓글을 달거나 '좋아요'를 표시할 수 있습니다. 또한 비슷한 목표를 가진 사용자들이 서로 응원하고 동기부여할 수 있는 그룹 기능도 필요합니다.

정기적인 건강 체크를 위해 사용자는 체중, 체지방률, 근육량 등의 신체 측정치를 기록할 수 있어야 하며, 이러한 데이터를 기반으로 한 진행 상황 그래프와 분석 정보를 제공해야 합니다."

### 추가로 설계해볼 수 있는 시나리오 아이디어

- 게시판 애플리케이션을 설계해 봅니다.
- 블로그 플랫폼을 설계해 봅니다.
- SNS(소셜 네트워크 서비스)를 설계해 봅니다.
- 칼로리 계산 앱을 설계해 봅니다.
- RPG 던전 게임을 설계해 봅니다 (예: 도스 명령 기반 프로토타입 → Unity로 포팅, JSON으로 데이터 저장).

---

## 7.1 데이터베이스 설계 Q&A

**🎯 목표**: 정규화·인덱스·트랜잭션에 대한 자주 묻는 판단 기준을 잡는다.

### 개요
이 문서는 데이터베이스 설계를 공부할 때 자주 마주치는 질문을 정리한 Q&A 문서입니다. 설계 원칙은 단순하게 보이지만, 실제로는 성능, 일관성, 운영, 백업까지 같이 고민해야 합니다.

### 왜 중요한가
초중급 개발자는 종종 `정규화가 무조건 좋은가`, `인덱스는 많이 만들수록 좋은가`, `트랜잭션은 언제 신경써야 하나` 같은 질문에서 막힙니다. 이 문서는 그 판단 기준을 잡기 위한 참고 문서입니다.

### 정규화를 하면 성능이 떨어지나요
정규화 자체가 문제라기보다, 정규화된 구조 위에서 어떤 조회 패턴이 반복되는지가 더 중요합니다.

- 정규화는 중복을 줄이고 수정 일관성을 높입니다.
- 대신 조회 시 JOIN이 늘어날 수 있습니다.
- 그러나 대부분의 서비스는 먼저 정규화된 설계로 시작하는 편이 안전합니다.

예를 들어 JOIN에 쓰이는 FK 컬럼에는 아래처럼 인덱스를 겁니다.

```sql
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_comments_post_id ON comments(post_id);
```
성능이 걱정된다면 보통은 역정규화보다 인덱스, 쿼리 최적화, 캐시를 먼저 검토합니다.

### 역정규화는 언제 고려하나요
역정규화는 읽기 성능이 압도적으로 중요하고, 계산 비용이 큰 값을 자주 보여줘야 할 때 고려합니다.
예를 들면:

- 게시글 목록에 댓글 수를 항상 보여줘야 하는 경우
- 상품 목록에 평균 평점과 리뷰 수를 반복적으로 노출하는 경우
- 집계 결과를 실시간처럼 읽어야 하는 경우

댓글 수를 게시글 테이블에 `comment_count` 컬럼으로 미리 저장해 두는 역정규화 예시는 이렇습니다.

```sql
CREATE TABLE posts (
    id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    comment_count INT DEFAULT 0
);
```
다만 중복된 값을 저장하면 수정 경로가 늘어나므로, 갱신 전략까지 같이 설계해야 합니다.

### 인덱스는 어떻게 잡아야 하나요
인덱스는 많이 만드는 것이 아니라, 자주 조회되는 조건에 맞게 만드는 것입니다.

- `WHERE` 조건에 자주 등장하는 컬럼
- `JOIN`에 사용되는 FK 컬럼
- 정렬과 페이징에 자주 사용되는 컬럼

```sql
CREATE INDEX idx_products_category_price ON products(category_id, price);
EXPLAIN SELECT *
FROM products
WHERE category_id = 5 AND price > 1000;
```
복합 인덱스는 컬럼 순서가 매우 중요합니다. 선택도가 높은 컬럼과 실제 조회 패턴을 같이 봐야 합니다.

### 트랜잭션과 락은 언제부터 의식해야 하나요
한 번의 처리에서 여러 데이터가 함께 바뀌는 순간부터 트랜잭션을 생각해야 합니다.
예를 들어:

- 주문 생성과 재고 차감
- 계좌 이체
- 좌석 예약

재고 차감과 주문 생성을 한 트랜잭션으로 묶으면 아래 모양이 됩니다.

```sql
START TRANSACTION;
SELECT stock_quantity FROM products WHERE id = 101 FOR UPDATE;
UPDATE products SET stock_quantity = stock_quantity - 1 WHERE id = 101;
INSERT INTO orders (product_id, quantity, user_id) VALUES (101, 1, 42);
COMMIT;
```
락은 데이터 일관성을 지키기 위한 도구지만, 너무 길게 잡으면 성능 저하와 교착 상태를 부릅니다.

### 백업은 어느 수준까지 준비해야 하나요
운영을 생각한다면 백업은 설계의 일부입니다.

- 정기 백업
- 다른 물리적 위치 보관
- 복원 테스트
이 세 가지가 함께 있어야 의미가 있습니다.

MySQL 기준의 백업·복원 명령 예시는 다음과 같습니다.

```bash
mysqldump -u root -p mydb > mydb_backup.sql
mysql -u root -p mydb < mydb_backup.sql
```
복원 테스트를 하지 않은 백업은 실제 장애 시 믿기 어렵습니다.

### 초중급 개발자가 가장 자주 하는 오해
- 정규화만 잘하면 성능 문제는 사라진다고 생각함
- 인덱스는 많을수록 좋다고 생각함
- 트랜잭션은 결제 시스템에만 필요하다고 생각함
- 백업은 운영팀의 일이라 개발자는 몰라도 된다고 생각함
실제로는 이 네 가지 모두 설계 단계에서 개발자가 이해하고 있어야 합니다.

### 정리
DB 설계 Q&A의 핵심은 정답 암기가 아니라 판단 기준을 만드는 데 있습니다. 구조를 먼저 단단하게 만들고, 실제 병목이 보일 때 인덱스와 역정규화, 캐시, 운영 전략을 조합하는 쪽이 더 건강한 접근입니다.

### 한 줄 정리
DB 설계의 좋은 답은 항상 하나가 아니라, 일관성·성능·운영 비용 사이의 균형에서 나옵니다.

## 7.2 SQL 기본기: DDL, DML, JOIN, 집계

**🎯 목표**: DDL·DML·JOIN·집계 SQL을 직접 작성한다.

#### 개요

이 문서는 Java 개발자가 데이터 접근 계층을 읽고 설계할 때 꼭 알아야 하는 SQL 기본기를 한 흐름으로 정리한 가이드입니다. JPA나 Querydsl을 쓰더라도 실제로는 SQL의 구조를 이해해야 조회와 변경 로직을 제대로 설계할 수 있습니다.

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

---

## 7.3 쿼리 최적화

**🎯 목표**: 실행 계획을 보고 쿼리를 최적화한다.

[TOC]

#### 개요

이 문서는 SQL을 작성한 뒤 한 단계 더 나아가, 왜 느린지 판단하고 어떤 방향으로 개선해야 하는지를 정리한 최적화 가이드입니다. 초중급 Java 개발자에게는 쿼리를 작성하는 능력만큼, 병목을 읽는 능력이 중요합니다.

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
    2. **H2 콘솔 접속** — 7.2와 같은 H2 콘솔(`http://localhost:8080/h2-console`, JDBC URL `jdbc:h2:mem:localdb`)에 접속합니다.
    3. **SQL 입력·확인** — 조회 SQL 앞에 `EXPLAIN`을 붙여 실행하고, `CREATE INDEX`로 인덱스를 만든 뒤 같은 `EXPLAIN`을 재실행해 계획이 어떻게 달라지는지 확인합니다.

#### 정리

쿼리 최적화는 비밀스러운 트릭 모음이 아니라, 데이터 접근량을 줄이고 실행 계획을 읽는 기본기에서 시작합니다. 초중급 개발자라면 먼저 느린 이유를 설명할 수 있어야 하고, 그 다음에 개선안을 선택할 수 있어야 합니다.

#### 한 줄 정리

쿼리 최적화의 출발점은 빠른 SQL을 쓰는 것이 아니라, 느린 이유를 읽는 능력을 갖추는 데 있습니다.

---

## 7.4 Querydsl 도입과 프로젝트 구성

**🎯 목표**: Querydsl을 프로젝트에 도입하고 구성한다.

#### 개요

이 문서는 이 장(`데이터 접근과 SQL`) 안에서 Querydsl 묶음을 시작하는 안내 문서입니다. Querydsl은 단순히 JPQL을 다른 문법으로 바꾸는 도구가 아니라, **복잡한 조회를 더 안전하고 읽기 좋은 구조로 옮기기 위한 선택지**입니다.

이 문서의 목적은 설정 방법만 나열하는 데 있지 않습니다. Querydsl을 언제 도입해야 하는지, Spring Data JPA와 어떤 역할로 나눠 써야 하는지, 그리고 이후 문서를 어떤 순서로 읽어야 하는지를 먼저 정리하는 데 있습니다.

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
즉, 이 묶음은 "이미 이렇게 구현돼 있다"는 설명이 아니라, **복잡한 조회가 더 커질 때 어떤 방향으로 확장할 수 있는가**를 설명하는 축입니다. 실습 자체는 바로 다음 7.4-1에서 `demo` 프로젝트에 직접 구성합니다.

#### 이 묶음에서 먼저 잡아야 할 세 가지

##### 1. Q 타입

Querydsl은 엔티티를 기반으로 `QMember`, `QBook`, `QLoan` 같은 Q 타입을 생성합니다. 이 타입이 있어야 문자열이 아니라 코드로 조건을 표현할 수 있습니다.

##### 2. `JPAQueryFactory`

실제 Querydsl 쿼리를 조합할 때 중심이 되는 객체입니다. 보통 설정에서 빈으로 등록하고 조회 리포지토리에서 주입받아 사용합니다.

##### 3. 조회 전용 구조

Querydsl은 단순 문법보다, **어디에 조회 로직을 둘 것인가**와 더 강하게 연결됩니다. 그래서 서비스에 직접 쿼리를 쌓기보다, 조회 전용 리포지토리나 커스텀 리포지토리 구조로 분리하는 편이 자연스럽습니다.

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

이 설정은 "Querydsl을 도입하려는 프로젝트" 기준 예시입니다. 바로 다음 7.4-1에서 `demo` 프로젝트의 `pom.xml`에 실제로 추가하며 확인합니다.

> **Querydsl 유지 상태 (2026-12 확인)**: 원 프로젝트(`com.querydsl`)는 Maven Central의 마지막 릴리스가 **5.1.0(2024-01)** 이고 그 뒤로 새 릴리스가 없습니다. OpenFeign 조직이 포크(`io.github.openfeign.querydsl`)를 만들어 유지하고 있으며, 포크는 Java 패키지(`com.querydsl.*`)를 그대로 두고 그룹 ID만 바꿨으므로 소스의 import는 바꾸지 않아도 됩니다. 이 교재는 Spring Boot가 버전을 관리하는 원 프로젝트 좌표 5.1.0으로 실습하고, 포크로 옮기는 방법은 [[java-appendix-libraries|부록 C — 라이브러리 선택 가이드]] 5절에 정리했습니다([OpenFeign 포크 저장소](https://github.com/OpenFeign/querydsl)). 또 CVE-2024-49203은 `orderBy`처럼 정렬 조건에 사용자 입력을 그대로 넣으면 HQL 주입이 가능하다는 보고입니다. 프로젝트 측이 이의를 제기한(disputed) 항목이지만, 정렬 조건은 요청 문자열을 그대로 쓰지 말고 허용한 필드 목록에서 골라 만듭니다.

도입 초기에 가장 많이 막히는 부분도 설정 자체보다 아래입니다.

- Q 타입이 생성되지 않음
- generated sources 경로를 IDE가 인식하지 못함
- Jakarta/JPA 버전 조합이 맞지 않음
- DTO 프로젝션 구조가 어긋남
#### 권장 읽는 순서

1. `Querydsl 기본 문법`
1. `Querydsl 프로젝션과 DTO 조회`
1. `Querydsl 동적 쿼리와 조건 조합`
1. `Querydsl 조회 리포지토리와 API 설계`
1. `Spring Data JPA와 Querydsl 통합 전략`
1. `Querydsl 페이징과 성능 최적화`
이 순서를 추천하는 이유는 단순합니다. 먼저 문법을 익히고, 그다음 DTO 조회와 동적 조건을 보고, 이후에 구조와 성능으로 확장하는 흐름이 가장 자연스럽기 때문입니다.

#### Querydsl을 공부할 때 계속 붙잡아야 할 질문

- 이 조회는 Querydsl까지 필요한 복잡도인가
- 엔티티 조회가 맞는가, DTO 조회가 맞는가
- 조건 조합이 늘어날 때 코드가 읽히는가
- 페이징과 count 쿼리를 분리해야 하는가
- 이 조회 로직은 어느 계층에 두는 것이 자연스러운가
이 질문이 있어야 Querydsl이 단순 문법 학습을 넘어, 실제 설계 도구로 보이기 시작합니다.

#### 공식 문서 기준으로 더 보면 좋은 자료

- [Querydsl GitHub](https://github.com/querydsl/querydsl)
- [Spring Data JPA Reference](https://docs.spring.io/spring-data/jpa/reference/)
#### 정리

Querydsl 도입의 핵심은 설정을 완료하는 데 있지 않습니다. 어떤 조회가 복잡해지고 있는지, 그 조회를 더 안전하고 유지보수하기 좋은 구조로 바꾸기 위해 Querydsl을 어디에 적용할지를 판단하는 데 있습니다.

#### 한 줄 정리

Querydsl 입문의 핵심은 `문법`보다, **복잡한 조회를 어떤 구조로 분리할 것인가를 판단하는 것**입니다.

---

## 7.4-1 Querydsl 실습 환경 만들기

**🎯 목표**: `demo` 프로젝트에 Querydsl 의존성·실습 엔티티·Q타입 생성까지 실습 환경을 완성한다.

> **실습 프로젝트**: 7.4~7.10의 Querydsl 실습은 [[java-study-ch06]] **6.1에서 start.spring.io로 만든 `demo` 프로젝트**를 이어서 사용합니다. 아직 없다면 6.1의 생성 명령 한 줄로 먼저 만들고 옵니다(`data-jpa`, `h2` 의존성 포함). 이 절부터 만드는 파일은 모두 `dev.wonslab.demo.ch07` 패키지에 둡니다.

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

7.5~7.10의 예제가 참조하는 엔티티는 팀(Team)·회원(Member)·도서(Book)·대출(Loan)·주문(Order)입니다. 실습에 필요한 최소 필드만 갖춘 형태로 만듭니다.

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

IntelliJ에서 Q타입에 빨간 줄이 뜨면 Maven 새로고침 후 `target/generated-sources/annotations`가 소스 루트로 잡혔는지 확인합니다. Q타입이 아예 안 생기면 7.10 끝의 "자주 나는 에러 → 원인 확인" 표를 참고합니다.

> **체인 예시 실행법**: 7.5~7.10에 나오는 `queryFactory.selectFrom(...)` 체인 예시들은 그 자체로 실행하는 파일이 아니라 **발췌 스니펫**입니다. 위 실습 환경의 조회 리포지토리 메서드 안에 넣어 실행합니다 — 완성형 틀은 7.9의 `MemberQueryRepositoryImpl`입니다.

> 위 엔티티에 쓴 `@Entity`·`@Id`·`@ManyToOne` 등 JPA 애너테이션의 역할은 [[java-appendix-annotations|부록 A — 애너테이션 빠른 참조]] 3절(JPA 매핑)·4절(조회)에서 한눈에 볼 수 있습니다.

---

## 7.5 Querydsl 기본 문법

**🎯 목표**: Querydsl 기본 문법으로 타입 안전 쿼리를 짠다.

#### 개요

이 문서는 Querydsl을 처음 접하는 개발자를 위해 **가장 자주 쓰는 기본 문법**을 정리한 자료입니다. 여기서 중요한 것은 문법을 외우는 것이 아니라, JPQL과 비교했을 때 Querydsl이 왜 읽기 쉬운지 체감하는 것입니다. 이 절부터 나오는 `queryFactory` 체인 예시는 발췌 스니펫이라, 7.4-1 실습 환경의 조회 리포지토리 메서드 안에 넣어 실행합니다.

#### 왜 중요한가

Querydsl은 문법이 어렵다기보다, 처음에 Q 타입과 메서드 체인 형태가 낯설게 느껴집니다. 기본 문법만 익숙해지면 이후의 DTO 조회, 동적 쿼리, 페이징도 같은 패턴으로 읽히기 시작합니다.

중요한 점은 Querydsl이 SQL을 없애는 도구가 아니라, **조회 구조를 타입 안전한 코드로 표현하는 도구**라는 점입니다. 그래서 기본 문법 단계에서는 `select`, `where`, `join`, `orderBy`, `offset`, `limit`이 SQL과 어떻게 대응되는지만 정확히 잡아도 충분합니다.

#### 실습 기준: Querydsl 도입 전의 조회 코드

Querydsl 문법을 배우기 전에, 같은 조회가 Spring Data JPA + JPQL 문자열로는 어떤 모습인지 비교 기준을 `demo`에 만들어 둡니다(7.4-1 실습 환경이 먼저 필요합니다). 참고로 실무 저장소도 아직 Querydsl 없이 이 방식이 중심입니다.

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

    // 회원·도서를 한 번에 읽는 fetch join — 7.10 페이징과 성능에서 다시 씁니다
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

    1. **파일 생성** — 7.4-1 실습 환경을 갖춘 `demo` 프로젝트에 `src/test/java/dev/wonslab/demo/ch07/LoanQuerydslTest.java`를 만듭니다.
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

## 7.6 Querydsl 프로젝션과 DTO 조회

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

    3. **수정** — 7.5에서 만든 `LoanQuerydslTest.java`에 `Projections.constructor(LoanSummary.class, ...)`로 두 필드만 조회하는 테스트 메서드를 추가합니다.
    4. **재실행** — `./mvnw test -Dtest=LoanQuerydslTest` — 새 테스트까지 통과하는지 확인합니다.


#### 정리

DTO 조회는 Querydsl의 실전 활용에서 매우 중요한 축입니다. 조회 모델과 도메인 모델을 분리하면 API와 화면 요구사항에 더 유연하게 대응할 수 있습니다.

#### 한 줄 정리

Querydsl 프로젝션은 **필요한 데이터만 안전하게 조회해 DTO로 반환하기 위한 핵심 기법**입니다.

---

## 7.7 Querydsl 동적 쿼리와 조건 조합

**🎯 목표**: 동적 쿼리와 조건 조합을 구현한다.

### 개요
이 문서는 Querydsl에서 **동적 쿼리를 어떻게 읽기 좋게 구성할 것인가**를 정리한 자료입니다. 실제 검색 API는 조건이 고정되어 있지 않기 때문에, Querydsl의 진짜 가치는 동적 조건 조합에서 더 크게 드러납니다.

### 왜 중요한가
단순 조회는 JPA 메서드 쿼리로도 충분할 때가 많습니다. 하지만 조건이 늘어나고, 일부 조건만 선택적으로 들어오는 순간 코드가 급격히 복잡해집니다. 이때 Querydsl은 구조를 정리하는 데 매우 유용합니다.
실무에서 진짜 어려운 것은 문법보다도, 조건을 어디까지 메서드로 나눌지, 어떤 조건을 검색 DTO에 묶을지, Querydsl 타입을 어느 계층까지 노출할지 판단하는 일입니다.

### 실습 기준에서 먼저 보는 축
`demo`에 만든 `LoanRepository`(7.5)와 곧 만들 `MemberRepository`(7.9)는 `JpaSpecificationExecutor`를 확장합니다. 즉 동적 검색을 받아들일 진입점은 이미 Spring Data JPA 쪽에 열려 있습니다. 참고로 실무 저장소의 `BookRepository`도 같은 모양입니다.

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

    1. **파일 열기** — `demo` 프로젝트의 7.5에서 만든 `LoanQuerydslTest.java`를 엽니다.
    2. **수정** — null이면 무시되는 `BooleanExpression` 조건 메서드 두 개(예: 회원명 조건·미반납 조건)를 추가하고, `where(...)`에 조합하는 테스트 메서드를 만듭니다.
    3. **재실행** — `./mvnw test -Dtest=LoanQuerydslTest` — 조건 인자를 null로 바꿔가며 결과 건수가 달라지는지 확인합니다.

## 7.8 Spring Data JPA와 Querydsl 통합 전략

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

**참고 코드** — 구조 미리보기입니다. 세 타입을 실제 파일로 나눠 만드는 실습은 7.9에서 진행합니다.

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
즉, `PredicateExecutor`는 간단한 필터에는 쓸 수 있어도, **출판용 기준의 실무 검색 설계 기본값**으로 두기에는 약합니다.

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

커스텀 리포지토리에 Querydsl 메서드를 추가해 보라. fragment 파일들은 7.9에서 `demo`에 만드니 7.9를 마친 뒤 진행합니다.

!!! example "실습 순서"

    1. **파일 열기** — `demo` 프로젝트의 7.9에서 만드는 `MemberQueryRepositoryImpl.java`를 엽니다.
    2. **수정** — 조회 메서드 하나(예: 팀 이름으로 회원 수를 세는 메서드)를 `MemberQueryRepository` 인터페이스와 구현체에 추가합니다.
    3. **재실행** — `./mvnw test -Dtest=MemberQueryRepositoryTest` — 컴파일과 기존 테스트 통과를 확인합니다.

#### 정리

Spring Data JPA와 Querydsl을 함께 쓸 때 핵심은 "둘 다 쓴다"가 아니라 **무엇을 어느 계층에 맡길지 먼저 결정하는 것**입니다. CRUD는 기본 리포지토리에 남기고, 검색과 목록은 조회 전용 Querydsl fragment로 분리하는 편이 가장 오래 버팁니다.

#### 한 줄 정리

Spring Data JPA와 Querydsl은 **기본 저장 작업과 복잡한 조회를 분리할 때 가장 잘 맞는 조합**입니다.

---

## 7.9 Querydsl 조회 리포지토리 설계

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

Q타입은 정적 필드를 static import로 가져오면 체인이 짧아집니다. 조건 메서드는 7.7에서 다룬 `BooleanExpression` 분리 방식 그대로입니다 — null을 돌려주면 `where`가 그 조건을 무시합니다.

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

## 7.10 Querydsl 페이징과 성능

**🎯 목표**: Querydsl 페이징과 성능을 다룬다.

### 개요

이 문서는 Querydsl을 사용할 때 가장 자주 부딪히는 **목록 API, 페이징, count 쿼리, fetch join, N+1** 문제를 실무 기준으로 정리한 가이드입니다. Querydsl의 난이도는 문법이 아니라 **조회 전략**에서 올라갑니다.

#### 이 문서의 역할

앞선 문서에서 조회 문법과 리포지토리 구조를 정리했다면, 이제는 같은 조회를 **어떻게 더 적게 읽고, 더 안정적으로 페이지로 나눌지**를 결정해야 합니다. 이 문서는 이 장 Querydsl 묶음의 마무리이자, 이후 API 설계를 현실로 끌어내리는 문서입니다.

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

fetch join 쪽 비교 기준은 7.5에서 `LoanRepository`에 이미 넣어 둔 메서드입니다.

```java
// LoanRepository(7.5에서 demo에 만든 파일)에 들어 있는 fetch join 메서드
@Query("SELECT l FROM Loan l JOIN FETCH l.member JOIN FETCH l.book")
List<Loan> findAllWithMemberAndBook();
```

```text
예상 결과
대출 목록을 읽을 때 회원과 도서 정보를 한 번에 함께 가져와 N+1을 줄일 수 있다.
다만 이런 fetch join 방식은 목록 페이징의 기본값으로 쓰기보다 상세 조회나 제한된 목록 최적화로 보는 편이 안전하다.
```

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

이 content/count 분리 구조는 7.9에서 `demo`에 만든 `MemberQueryRepositoryImpl.search()`에 이미 들어 있으므로, 같은 테스트로 실행을 확인합니다.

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
#### 자주 나는 에러 → 원인 확인 (7.4-1~7.10 실습 공통)

| 증상 | 원인 → 확인 |
|------|------------|
| 컴파일 에러 `cannot find symbol: class QMember` | Q타입 미생성 — `./mvnw compile`을 먼저 실행하고 `target/generated-sources/annotations`를 확인. IDE에서만 빨간 줄이면 이 디렉터리가 소스 루트로 잡혔는지 확인 |
| Q타입이 `javax.persistence` 기준으로 생성되거나 엔티티를 못 찾음 | `querydsl-jpa`·`querydsl-apt` 좌표의 `jakarta` classifier 누락 — Spring Boot 3.x 이상은 jakarta가 필수 |
| `./mvnw compile` 후에도 annotations 디렉터리가 비어 있음 | 7.4-1의 필수 단계인 maven-compiler-plugin `annotationProcessorPaths`의 `querydsl-apt`(jakarta) 등록을 빠뜨림 — Lombok 경로만 있으면 프로세서 자동 발견이 꺼져 querydsl-apt가 실행되지 않음. `querydsl-apt`(jakarta, provided) 의존성 자체가 pom에 있는지도 함께 확인 |
| 기동 시 `No qualifying bean of type 'JPAQueryFactory'` | `QuerydslConfig` 미작성이거나 `dev.wonslab.demo` 컴포넌트 스캔 범위 밖에 있음 |
| 기동 시 H2 `Syntax error ... "ORDER"` | 엔티티 `Order`가 SQL 예약어와 같은 이름의 테이블로 생성됨 — `@Table(name = "orders")` 지정 확인 |

#### 공식 문서

- [Spring Data Commons - PageableExecutionUtils](https://docs.spring.io/spring-data/commons/docs/current/api/org/springframework/data/support/PageableExecutionUtils.html)
- [Spring Data JPA - Projections](https://docs.spring.io/spring-data/jpa/reference/repositories/projections.html)
- [Hibernate ORM User Guide](https://docs.hibernate.org/orm/current/userguide/html_single/)
- [Querydsl GitHub](https://github.com/querydsl/querydsl)
- [Querydsl Releases](https://github.com/querydsl/querydsl/releases) · [OpenFeign 포크](https://github.com/OpenFeign/querydsl)

### ✏️ Querydsl 페이징과 성능 직접 해보기

count 쿼리를 분리한 페이징 조회를 구현해 보라.

!!! example "실습 순서"

    1. **파일 열기** — `demo` 프로젝트의 7.9에서 만든 `MemberQueryRepositoryImpl.java`를 엽니다.
    2. **수정** — `search()`의 count 쿼리에서 불필요한 join·정렬을 빼는 식으로 content 쿼리와 분리해 다듬습니다.
    3. **재실행** — `./mvnw test -Dtest=MemberQueryRepositoryTest` — SQL 로그에 content/count 두 쿼리가 분리되어 찍히는지 확인합니다.

#### 정리

Querydsl 페이징 최적화의 핵심은 메서드를 외우는 것이 아니라 **목록 조회, count 계산, 연관 로딩 전략을 목적에 따라 분리하는 것**입니다. 상세 조회와 목록 조회를 같은 방식으로 다루면 성능과 구조가 함께 흔들립니다.

#### 한 줄 정리

Querydsl 페이징과 성능의 핵심은 **content 쿼리, count 쿼리, fetch join, DTO 조회를 같은 문제로 보지 않는 것**입니다.

---

## 7.12 SQL 연습 문제

**🎯 목표**: SQL을 연습 문제로 굳힌다.

#### 개요

이 문서는 `SQL 기본기: DDL, DML, JOIN, 집계`를 읽은 뒤 바로 이어서 푸는 실전문제 모음입니다. 초중급 Java 개발자가 SQL 기본기와 실무 감각을 함께 익힐 수 있도록 구성했습니다. 단순히 문법을 외우기보다, 스키마를 읽고 JOIN, 집계, 서브쿼리, 윈도우 함수를 상황에 맞게 선택하는 힘을 기르는 것을 목표로 합니다.

#### 어떻게 활용하면 좋은가

- 먼저 스키마를 직접 생성합니다.
- 샘플 데이터를 넣고 문제를 한 번 스스로 풉니다.
- 그 다음 `EXPLAIN`, 인덱스, 실행 순서를 함께 생각합니다.
- 가능하면 JPA 또는 MyBatis 코드로도 한 번 연결해봅니다.
#### 실습용 스키마

```sql
CREATE DATABASE company_db;
USE company_db;

CREATE TABLE departments (
  department_id INT PRIMARY KEY,
  department_name VARCHAR(50) NOT NULL
);

CREATE TABLE employees (
  employee_id INT PRIMARY KEY,
  first_name VARCHAR(50),
  last_name VARCHAR(50),
  email VARCHAR(100),
  hire_date DATE,
  department_id INT,
  CONSTRAINT fk_department FOREIGN KEY (department_id) REFERENCES departments (department_id)
);

CREATE TABLE salaries (
  salary_id INT PRIMARY KEY,
  employee_id INT,
  salary_amount DECIMAL(10,2),
  start_date DATE,
  end_date DATE,
  CONSTRAINT fk_employee FOREIGN KEY (employee_id) REFERENCES employees (employee_id)
);
```

#### 샘플 데이터

이 문서는 정해진 샘플 데이터 스크립트를 따로 제공하지 않습니다. 부서 두세 개와 직원 몇 명, 급여 이력을 직접 `INSERT`해서 시작하고, 필요하면 직원을 더 추가해서 난이도를 높입니다. 중요한 것은 문제를 풀 수 있는 최소 데이터셋을 직접 손에 익히는 것입니다. 이때 현재 유효한 급여 행은 `end_date = '9999-12-31'`로 넣습니다 — 종료일이 아직 정해지지 않은 이력을 나타내는 이 문제집의 표기 규약입니다.

#### 문제 구성

##### 1. 기본 SELECT와 JOIN

- 모든 직원 조회
- 특정 부서 직원 조회
- 직원과 부서를 조인해서 조회
- 현재 급여만 필터링해서 조회
- 입사일 기준 정렬과 상위 N건 조회
##### 2. DDL과 DML

- 부서 추가
- 직원 추가
- 컬럼 추가
- 특정 직원 수정
- 트랜잭션 시작 후 ROLLBACK 연습
##### 3. 집계와 GROUP BY

- 부서별 직원 수
- 부서별 평균 급여
- 급여 구간별 분포
- 중복 이메일 탐지
##### 4. 서브쿼리와 고급 JOIN

- 두 번째로 높은 급여 찾기
- 평균 이상 급여 직원 찾기
- 부서 평균보다 높은 급여 찾기
- 직원 수가 평균 이상인 부서 찾기
##### 5. 윈도우 함수

- `ROW_NUMBER()`로 입사 순위 매기기
- `RANK()`로 부서별 급여 순위 계산
- `LAG()`로 급여 증가율 계산
- `SUM() OVER (...)`로 누적합 계산
#### 예시 문제

아래 세 문제는 문제 제목 바로 밑에 정답 SQL을 함께 실은 풀이 예시입니다. 나머지 문제의 풀이는 7.12-1에서 다룹니다.

##### 문제 1. 현재 재직 중인 직원의 현재 급여 조회

```sql
SELECT e.employee_id, e.first_name, e.last_name, s.salary_amount
FROM employees e
JOIN salaries s ON e.employee_id = s.employee_id
WHERE s.end_date = '9999-12-31';
```

##### 문제 2. 부서별 평균 급여 구하기

```sql
SELECT d.department_name, ROUND(AVG(s.salary_amount), 2) AS avg_salary
FROM departments d
JOIN employees e ON d.department_id = e.department_id
JOIN salaries s ON e.employee_id = s.employee_id
WHERE s.end_date = '9999-12-31'
GROUP BY d.department_name;
```

##### 문제 3. 급여 순위 매기기

```sql
SELECT e.employee_id,
       e.first_name,
       e.last_name,
       s.salary_amount,
       DENSE_RANK() OVER (ORDER BY s.salary_amount DESC) AS salary_rank
FROM employees e
JOIN salaries s ON e.employee_id = s.employee_id
WHERE s.end_date = '9999-12-31';
```

#### 연습할 때 체크할 포인트

- `INNER JOIN`과 `LEFT JOIN`의 차이를 정확히 구분했는가
- 집계 쿼리에서 `GROUP BY`와 `WHERE`, `HAVING` 순서를 이해했는가
- 서브쿼리 대신 JOIN으로 바꿀 수 있는지 생각해봤는가
- 윈도우 함수가 일반 집계와 어떻게 다른지 이해했는가
#### Java 프로젝트와 연결하기

이 연습은 SQL만의 문제가 아닙니다.

- JPA에서는 어떤 쿼리가 N+1로 이어질지 감을 잡게 해줍니다.
- MyBatis에서는 어떤 조회를 XML로 분리하면 좋은지 감을 잡게 해줍니다.
- Querydsl에서는 어떤 조건 조합이 동적 쿼리 후보인지 보이기 시작합니다.
#### 정리

SQL 실력은 문법 암기보다 문제를 많이 풀어보는 과정에서 자랍니다. 특히 JOIN, 집계, 윈도우 함수는 실무에서 계속 반복되므로, 단순한 정답 작성보다 왜 그 쿼리를 선택했는지 설명할 수 있어야 합니다.

#### 한 줄 정리

SQL 연습의 목표는 쿼리를 쓰는 손보다, 데이터를 읽는 눈을 기르는 데 있습니다.

---

## 7.12-1 SQL 연습 문제 풀이

**🎯 목표**: SQL 연습 문제 풀이를 단계별로 확인한다.

### 개요
이 문서는 `SQL 연습 문제`의 풀이 가이드입니다. 정답만 나열하기보다, 왜 그 쿼리를 선택했는지와 다른 방식으로 풀 수 있는지까지 함께 보는 것이 목적입니다. 초중급 Java 개발자라면 결과를 맞히는 것에서 멈추지 않고, 실행 방식과 대안까지 설명할 수 있어야 합니다.

### 풀이를 읽는 방법
- 먼저 문제를 스스로 풀어봅니다.
- 그 다음 이 문서의 풀이와 비교합니다.
- 결과가 같아도 JOIN 방식, 필터 위치, 윈도우 함수 사용 여부를 다시 봅니다.
- 가능하면 `EXPLAIN`으로 실행 계획까지 확인합니다.

### 기본 SELECT와 JOIN 풀이

#### 모든 직원 정보 조회
```sql
SELECT *
FROM employees;
```
가장 단순한 형태입니다. 실제 서비스에서는 `SELECT *`보다 필요한 컬럼만 고르는 습관이 더 좋습니다.

#### 특정 부서 직원 조회
```sql
SELECT e.employee_id, e.first_name, e.last_name, d.department_name
FROM employees e
JOIN departments d ON e.department_id = d.department_id
WHERE d.department_name = 'Sales';
```
이 문제의 핵심은 `employees`만으로는 부서명을 알 수 없기 때문에 `JOIN`이 필요하다는 점입니다.

#### 특정 직원의 급여 이력 조회
```sql
SELECT salary_id, employee_id, salary_amount, start_date, end_date
FROM salaries
WHERE employee_id = 101
ORDER BY start_date ASC;
```
이력 조회에서는 정렬 기준이 빠지기 쉽습니다. 시간 축이 있는 데이터는 정렬까지 포함해야 의미가 살아납니다.

### 집계와 GROUP BY 풀이

#### 부서별 직원 수
```sql
SELECT d.department_id, d.department_name, COUNT(e.employee_id) AS employee_count
FROM departments d
LEFT JOIN employees e ON d.department_id = e.department_id
GROUP BY d.department_id, d.department_name
ORDER BY d.department_id;
```
부서에 속한 직원이 한 명도 없더라도 결과에 보여야 하므로 `LEFT JOIN`이 자연스럽습니다.

#### 부서별 평균 급여
```sql
SELECT d.department_name, ROUND(AVG(s.salary_amount), 2) AS avg_salary
FROM departments d
JOIN employees e ON d.department_id = e.department_id
JOIN salaries s ON e.employee_id = s.employee_id
WHERE s.end_date = '9999-12-31'
GROUP BY d.department_name;
```
현재 급여만 보려면 종료일 조건을 함께 둬야 합니다. 그렇지 않으면 과거 급여 이력까지 평균에 섞입니다.

### DDL과 DML 풀이

#### 직원 추가
```sql
INSERT INTO employees (employee_id, first_name, last_name, email, hire_date, department_id)
VALUES (121, 'David', 'Kim', 'david.kim2@example.com', '2023-08-01', 30);
```
샘플 데이터와 충돌하지 않도록 새로운 식별자를 쓰는 것이 안전합니다.

#### 트랜잭션과 ROLLBACK
```sql
START TRANSACTION;

UPDATE employees
SET first_name = CONCAT(first_name, '_updated')
WHERE employee_id < 105;

ROLLBACK;
```
이 문제는 SQL 문법보다, 변경 내용을 실제로 되돌릴 수 있다는 점을 체감하는 것이 중요합니다.

### 서브쿼리와 고급 JOIN 풀이

#### 두 번째로 높은 급여
```sql
SELECT e.employee_id, e.first_name, e.last_name, s.salary_amount
FROM employees e
JOIN salaries s ON e.employee_id = s.employee_id
WHERE s.end_date = '9999-12-31'
  AND s.salary_amount = (
      SELECT DISTINCT salary_amount
      FROM salaries
      WHERE end_date = '9999-12-31'
      ORDER BY salary_amount DESC
      LIMIT 1, 1
  );
```
이 문제는 단순 정렬과 `LIMIT`만으로도 풀 수 있지만, 윈도우 함수로 다시 풀어보면 더 안정적인 해법을 익힐 수 있습니다.

#### 평균 이상 급여 직원 조회
```sql
SELECT e.employee_id, e.first_name, e.last_name, s.salary_amount
FROM employees e
JOIN salaries s ON e.employee_id = s.employee_id
WHERE s.end_date = '9999-12-31'
  AND s.salary_amount > (
      SELECT AVG(salary_amount)
      FROM salaries
      WHERE end_date = '9999-12-31'
  );
```
이 문제에서는 전체 평균을 먼저 계산한 뒤 비교하는 사고가 중요합니다.

### 윈도우 함수 풀이

#### 급여 순위 계산
```sql
SELECT e.employee_id,
       e.first_name,
       e.last_name,
       s.salary_amount,
       DENSE_RANK() OVER (ORDER BY s.salary_amount DESC) AS salary_rank
FROM employees e
JOIN salaries s ON e.employee_id = s.employee_id
WHERE s.end_date = '9999-12-31';
```
윈도우 함수는 집계 결과를 행 단위 데이터와 함께 보여줄 수 있다는 점이 핵심입니다.

#### 급여 증가율 계산
```sql
SELECT e.employee_id,
       s.salary_amount,
       LAG(s.salary_amount) OVER (PARTITION BY e.employee_id ORDER BY s.start_date) AS previous_salary
FROM employees e
JOIN salaries s ON e.employee_id = s.employee_id;
```
`LAG`를 이해하면 이력 데이터 분석 문제를 훨씬 쉽게 풀 수 있습니다.

### 자주 틀리는 포인트
- `LEFT JOIN`이 필요한 문제를 `INNER JOIN`으로 푸는 경우
- 현재 급여 조건을 빠뜨리는 경우
- `GROUP BY` 컬럼과 SELECT 컬럼 관계를 놓치는 경우
- 윈도우 함수와 일반 집계 함수를 혼동하는 경우

### 정리
풀이 문서는 정답 확인용 문서가 아니라, SQL 문제를 어떤 관점으로 접근해야 하는지 보여주는 해설서로 읽는 것이 좋습니다. 같은 결과를 내더라도 더 명확하고 유지보수하기 쉬운 SQL을 쓰는 방향으로 계속 다듬는 연습이 필요합니다.

### 한 줄 정리
좋은 SQL 풀이란 정답을 맞히는 것보다, 왜 그 쿼리가 적절한지 설명할 수 있는 풀이입니다.

## 관련 실습 과제

- [[guide-java-practice-spring-library]] — 🧪 실습 과제 2 — 도서 대여 REST API (Spring Boot + JPA + H2)
- [[guide-java-practice-layered-quotation]] — 🧪 실습 과제 3 — 견적·계약 업무 (4계층 + Command/Query + MyBatis)

## 관련 페이지

- [[java-appendix-annotations]] — 부록 A: JPA 매핑·조회 애너테이션 빠른 참조
- [[java-appendix-jpa-problems]] — 부록 B: N+1·fetch join·페이징 등 JPA 문제 해결
- [[java-appendix-libraries]] — 부록 C: Querydsl(OpenFeign 포크)·DB 마이그레이션 등 라이브러리 선택
- [[concept-jpa-enum-mapping]] — `@Enumerated` STRING 매핑 이유
