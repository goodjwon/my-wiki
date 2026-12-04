---
title: "Java 스터디 — 입출력과 네트워크"
type: source
tags: [java, study, ch05]
sources: [java-study/java-study-ch05-입출력과네트워크.md]
created: 2026-04-18
updated: 2026-12-04
---

# 입출력과 네트워크

## 🎯 이 장에서 배우는 것

- 예외(Checked/Unchecked)를 숨기지 않고 다루기
- try-with-resources로 파일·소켓 자원 닫기
- 파일 I/O·네트워크 기초

**단계**: 1단계 — Java Core · **앞 장**: [[java-study-ch04]] · **다음 장**: [[java-study-ch06]]

> **따라 하는 법**: 위에서 아래로 읽으며 코드를 직접 쳐본다. 본문을 읽은 뒤 [[guide-java-practice-io-files]]의 설계 실습과 파일 처리 실전문제를 경계 케이스부터 푼다. 깊이: [[concept-http-hol-blocking]].

---

## 5.0 입출력과 네트워크 개요

**🎯 목표**: 입출력·네트워크 파트에서 무엇을 배우는지 큰 그림을 잡는다.

#### 개요

이 장의 주제는 예외 처리, 파일 입출력, 네트워크 통신처럼 서로 달라 보이지만, 실제로는 하나의 공통점을 가집니다. 모두 **외부 자원과 연결되는 코드**라는 점입니다.

이 단계부터는 단순히 문법을 아는 것만으로는 부족합니다. 파일은 언제든 없을 수 있고, 네트워크는 지연되거나 끊길 수 있고, 데이터베이스 연결은 실패할 수 있습니다. 그래서 이 장의 핵심은 API 이름을 많이 외우는 것이 아니라, **실패 가능한 자원을 안전하게 다루는 습관**을 익히는 데 있습니다.

#### 이 장의 중심 주제

##### 1. 예외

예외는 파일, 네트워크, DB에서 발생하는 실패를 코드로 드러내는 기본 구조입니다. 그래서 이 장에서는 가장 먼저 예외를 봅니다. 예외를 이해하지 못하면 이후의 모든 입출력 코드가 그저 `try-catch` 문법처럼만 보이게 됩니다.

##### 2. 파일 입출력

파일 처리는 가장 가까운 외부 자원입니다. 텍스트 파일, 바이너리 파일, 큰 파일을 다루는 방식이 각각 다르고, 읽기/쓰기 방식에 따라 메모리 사용과 성능이 달라집니다.

##### 3. 네트워크 통신

네트워크 코드는 파일보다 더 불안정합니다. 연결 실패, 지연, 타임아웃, 상대 서버 장애 같은 변수가 항상 존재합니다. 그래서 통신 코드는 정상 흐름보다 실패 흐름을 더 자주 의식해야 합니다.

> JDBC(데이터베이스 연결)는 7장 앞부분으로 옮겼습니다([[java-study-ch07]]).

#### 권장 읽는 순서

1. `Java 예외 종류 정리`
1. `예외와 사용자 정의 예외`
1. `파일 읽기와 쓰기 기초`
1. `여러 형식의 파일 처리`
1. `네트워크 프로그래밍 기초`
이 순서는 난이도보다도 공통 모델을 기준으로 잡은 순서입니다. 먼저 실패를 이해하고, 그다음 파일, 네트워크로 확장하는 방식입니다.

#### 이 장에서 계속 반복되는 질문

이 장의 세부 문서를 읽을 때는 아래 질문을 계속 붙잡는 편이 좋습니다.

- 이 코드는 어떤 외부 자원에 의존하는가
- 실패 가능성은 어디에서 생기는가
- 예외를 지금 처리해야 하는가, 상위로 보내야 하는가
- 자원이 반드시 닫히는 구조인가
- 한 번에 메모리에 올리는 방식이 안전한가
이 질문이 있어야 예제 코드를 단순 실행 예제가 아니라, 구조 예제로 읽을 수 있습니다.

#### 한 줄 정리

`입출력과 네트워크` 장의 핵심은 API 개수가 아니라, **외부 자원을 실패까지 포함해 안전하게 다루는 기본기**를 익히는 것입니다.

---

## 5.1 Java 예외 종류 정리

**🎯 목표**: Checked·Unchecked 예외를 구분해 적절히 처리한다.

#### 개요

이 문서는 Java에서 자주 만나는 예외를 범주별로 빠르게 정리한 참조 문서입니다. 핵심은 예외 이름을 외우는 것이 아니라, 어떤 계층에서 왜 발생하는지 연결해서 읽는 것입니다.

#### 왜 중요한가

파일, 네트워크, JDBC처럼 외부 자원과 연결되는 코드는 실패를 정상 흐름 밖으로 밀어내기 위해 예외를 사용합니다. 예외 계층을 이해하면 로그를 읽는 속도와 복구 지점 판단이 빨라집니다.

#### 1. 체크 예외와 언체크 예외

##### 체크 예외

컴파일 시점에 처리 여부를 강제하는 예외입니다.

- `IOException`
- `SQLException`
- `ClassNotFoundException`
주로 파일, 소켓, DB처럼 외부 자원 실패를 표현할 때 등장합니다.

##### 언체크 예외

런타임에 발생하며, 주로 잘못된 입력이나 상태 위반과 연결됩니다.

- `NullPointerException`
- `IllegalArgumentException`
- `NumberFormatException`
- `IndexOutOfBoundsException`
- `IllegalStateException`
주로 프로그래밍 실수, 검증 누락, 객체 상태 위반을 드러낼 때 등장합니다.

#### 2. 외부 자원 코드는 왜 체크 예외가 많은가

Java 7에서 도입된 `try-with-resources`는 자원 해제를 자동화하고, 닫는 과정에서 추가 예외가 발생하면 이를 `suppressed exception`으로 보존합니다. 그래서 파일, 네트워크, JDBC 예제에서는 `finally`보다 `try-with-resources`가 기본입니다.

```java
try (BufferedReader reader = new BufferedReader(new FileReader("data.txt"))) {
    System.out.println(reader.readLine());
} catch (FileNotFoundException e) {
    System.err.println("파일이 없습니다.");
} catch (IOException e) {
    System.err.println("읽기 중 오류가 발생했습니다.");
}
```

```text
예상 결과
파일이 없으면 `FileNotFoundException`이 먼저 분기된다.
파일은 열렸지만 읽는 중 문제가 생기면 `IOException`으로 분기된다.
자원 해제는 자동으로 수행되고, 닫는 중 오류가 나면 원래 예외에 suppressed exception으로 붙는다.
```

#### 3. 자주 만나는 예외를 범주로 읽기

##### 파일과 입출력

- `FileNotFoundException`: 경로가 잘못되었거나 파일이 없음
- `EOFException`: 읽을 데이터가 예상보다 빨리 끝남
- `IOException`: 입출력 작업 전반의 일반 예외
##### 네트워크

- `UnknownHostException`: 호스트 이름 해석 실패
- `ConnectException`: 연결 거부 또는 서버 미기동
- `SocketException`: 소켓 통신 중 일반 오류
##### 데이터 변환과 상태

- `NumberFormatException`: 문자열을 숫자로 바꾸지 못함
- `ClassCastException`: 잘못된 타입 변환
- `IllegalArgumentException`: 잘못된 입력값
- `IllegalStateException`: 현재 상태에서 허용되지 않는 호출
##### 데이터베이스

- `SQLException`: JDBC 작업 전반의 기본 예외
- `SQLTimeoutException`: 쿼리 시간 초과
- `SQLIntegrityConstraintViolationException`: 제약 조건 위반
#### 4. 예외 이름보다 더 중요한 것

로그를 볼 때는 아래 순서로 읽는 편이 좋습니다.

1. 예외 타입
1. 메시지
1. 최초 발생 위치
1. 외부 자원과의 연결 지점
1. 원인 예외와 suppressed exception 존재 여부
#### 5. 실무 프로젝트에서는 어떻게 읽히는가

실무 Spring 프로젝트에서는 외부 자원 실패 자체를 세세한 체크 예외로 위로 올리기보다, 서비스 계층에서 도메인 의미가 있는 런타임 예외로 바꾸는 경우가 많습니다. 이 체크/언체크 구분은 Spring `@Transactional`이 기본으로 언체크 예외(`RuntimeException`·`Error`)에서만 롤백하고 체크 예외에서는 커밋하는 정책과 그대로 이어집니다([[concept-transactional-rollback-policy]]). 반면 이 장의 저수준 예제는 학습 목적상 `IOException`, `SQLException`, 사용자 정의 체크 예외를 그대로 드러내어 저수준 흐름을 보여줍니다.

즉 이 장에서는 다음처럼 읽으면 됩니다.

- 이 장의 저수준 예제: 예외가 어디서 직접 발생하는지 보여주는 입문 예제
- 실무 Spring 프로젝트: 예외 의미를 도메인과 API 응답으로 번역하는 실전 구조
#### 6. 빠른 판단 기준

- 파일, 네트워크, JDBC와 직접 맞닿아 있습니다: 체크 예외 또는 그 래핑 예외를 먼저 의심합니다.
- 입력값이나 상태가 잘못되었습니다: `IllegalArgumentException`, `IllegalStateException`, 도메인 런타임 예외를 먼저 의심합니다.
- 컨트롤러 응답이 실패했습니다: 예외 자체보다 전역 예외 처리기에서 어떤 HTTP 응답으로 번역했는지 함께 봅니다.

### ✏️ Java 예외 종류 정리 직접 해보기

Checked·Unchecked 예외를 각각 발생시키고 처리 방식의 차이를 확인하라.

!!! example "실습 순서"

    1. **파일 생성** — `hello-java` 프로젝트에 `src/main/java/dev/wonslab/ch05/exceptions/ExceptionKindsDemo.java`를 만듭니다.
    2. **뼈대 입력** — 아래 뼈대를 그대로 입력합니다.

        ```java
        package dev.wonslab.ch05.exceptions;

        public class ExceptionKindsDemo {
            public static void main(String[] args) {
                // 1) Checked — new FileReader("없는파일.txt") 를 try-catch로 감싸 IOException 처리 (컴파일러가 처리를 강제)
                // 2) Unchecked — Integer.parseInt("abc") 로 NumberFormatException을 발생시키고 try-catch로 처리
                // 3) 2)의 try-catch를 지우고 컴파일해 보기 — Unchecked는 처리하지 않아도 컴파일이 되는지 확인
            }
        }
        ```

    3. **하나씩 구현** — 주석의 과제를 한 항목씩 구현합니다.
    4. **실행·확인** — `mvn compile exec:java -Dexec.mainClass="dev.wonslab.ch05.exceptions.ExceptionKindsDemo"` — 추가할 때마다 다시 실행해 출력을 확인합니다.


#### 정리

예외 분류의 목적은 암기가 아니라 진단 속도를 높이는 데 있습니다. 예외를 자원 실패, 입력 실패, 상태 실패, 도메인 실패로 나누어 보면 로그와 코드가 훨씬 빨리 읽힙니다.

#### 한 줄 정리

예외 정리의 핵심은 **예외 이름을 외우는 것이 아니라, 어떤 계층에서 왜 발생하는지 연결해서 이해하는 것**입니다.

---

## 5.2 예외와 사용자 정의 예외

**🎯 목표**: 의미 있는 사용자 정의 예외를 설계한다.

### 개요
이 문서는 Java에서 예외를 어떻게 처리하고, 언제 사용자 정의 예외를 만들어야 하는지 정리한 문서입니다. 표준 예외를 그대로 쓰는 경우와 도메인에 맞는 예외를 직접 만드는 경우를 구분해서 이해하는 데 목적이 있습니다.

### 왜 중요한가
예외 처리는 프로그램이 죽지 않게 만드는 기술이 아니라, 실패의 의미를 설계하는 작업에 가깝습니다. 같은 실패라도 어디에서, 어떤 이름으로, 어떤 응답으로 번역하느냐에 따라 코드의 읽기 난이도가 달라집니다.

### 1. 기본 예외 처리 구조
`try`, `catch`, `finally` 세 블록이 모두 등장하는 가장 기본적인 형태부터 봅니다.
```java
try {
    int value = Integer.parseInt("ABC");
    System.out.println(value);
} catch (NumberFormatException e) {
    System.err.println("숫자 변환에 실패했습니다: " + e.getMessage());
} finally {
    System.out.println("정리 작업 실행");
}
```
```text
예상 결과
숫자 변환에 실패했습니다: For input string: "ABC"
정리 작업 실행
```

#### 핵심 포인트
- `try`: 예외가 발생할 수 있는 코드
- `catch`: 예외를 처리하거나 번역하는 코드
- `finally`: 예외 발생 여부와 상관없이 수행할 정리 코드

### 2. 외부 자원은 try-with-resources를 기본으로 본다
`AutoCloseable` 자원을 다룰 때는 `try-with-resources`(Java 7 도입, Java 9부터는 이미 선언한 `final` 변수도 괄호에 넣을 수 있음)를 기본으로 잡는 편이 안전합니다.
```java
try (BufferedReader reader = new BufferedReader(new FileReader("data.txt"))) {
    System.out.println(reader.readLine());
} catch (IOException e) {
    System.err.println("파일 읽기 실패: " + e.getMessage());
}
```
```text
예상 결과
정상 경로에서는 첫 줄이 출력된다.
파일이 없거나 읽기 실패가 나면 `IOException` 계열 메시지가 출력된다.
자원 해제는 finally 없이 자동으로 처리된다.
```

### 3. 사용자 정의 예외가 필요한 시점
표준 예외만으로 상황을 설명하기 어렵다면 사용자 정의 예외를 고려합니다.

- 비즈니스 규칙 위반을 명확히 표현하고 싶을 때
- 호출하는 쪽에서 예외 종류에 따라 분기해야 할 때
- 같은 `IllegalArgumentException`만으로는 의미가 흐려질 때
- 컨트롤러에서 일관된 에러 코드를 내려야 할 때

### 4. 체크 예외 기반 사용자 정의 예외
이 장의 파일 처리 예제처럼, 외부 자원 실패를 호출자에게 명시적으로 알리고 싶을 때는 체크 예외가 적합할 수 있습니다.
```java
class FileProcessingException extends Exception {
    FileProcessingException(String msg) {
        super(msg);
    }
}

static void processFile(String filename) throws FileProcessingException {
    if (!new File(filename).exists()) {
        throw new FileProcessingException("파일 처리 불가 - 파일이 존재하지 않음: " + filename);
    }
}
```
```text
예상 결과
호출자는 `throws FileProcessingException`를 통해 실패 가능성을 컴파일 시점에 확인한다.
파일이 없으면 예외 메시지에 파일명까지 포함되어 원인 추적이 쉬워진다.
```

### 5. 런타임 예외 기반 사용자 정의 예외
실무 프로젝트에서는 도메인 규칙 위반을 `BusinessException` 계열 런타임 예외로 표현하는 경우가 많습니다.
```java
public class BusinessException extends RuntimeException {
    private final String errorCode;

    public BusinessException(String errorCode, String message) {
        super(message);
        this.errorCode = errorCode;
    }
}

public static class DuplicateIsbnException extends BusinessException {
    public DuplicateIsbnException(String isbn) {
        super("DUPLICATE_ISBN", "이미 존재하는 ISBN입니다: " + isbn);
    }
}
```
```text
예상 결과
서비스 계층에서는 메서드 시그니처를 복잡하게 만들지 않고 예외를 던질 수 있다.
대신 호출자는 문서, 테스트, 전역 예외 처리 규칙을 통해 어떤 실패가 내려오는지 알아야 한다.
```

### 6. 현재 Spring 프로젝트의 실무 구조
현재 저장소에서는 서비스 계층이 도메인 의미를 가진 런타임 예외를 던지고, `GlobalExceptionHandler`가 이를 HTTP 응답으로 변환합니다.
```java
@ExceptionHandler(BusinessException.class)
public ResponseEntity<ErrorResponse> handleBusiness(BusinessException ex, HttpServletRequest request) {
    return buildErrorResponse(HttpStatus.BAD_REQUEST, ex.getErrorCode(), ex.getMessage(), request.getRequestURI());
}
```
```text
예상 결과
POST /api/books 요청에서 ISBN이 중복되면 서비스 계층에서 `DuplicateIsbnException`이 발생한다.
`GlobalExceptionHandler`는 이를 `400 Bad Request`와 `errorCode=DUPLICATE_ISBN` 형태의 JSON으로 변환한다.
독자는 예외가 단순히 터지는 것이 아니라 API 계약의 일부로 번역된다는 점을 볼 수 있다.
```

### 7. 좋은 예외 메시지의 조건
- 무엇이 잘못됐는지 드러나야 합니다.
- 가능하면 입력값, 식별자, 상태 같은 재현 단서가 있어야 합니다.
- 너무 추상적인 메시지는 피하는 편이 좋습니다.

```java
throw new IllegalArgumentException("age는 0 이상이어야 합니다. 입력값=" + age);
```

### 8. 자주 하는 실수
- `Exception`을 너무 넓게 잡는 것
- 예외를 잡고 로그도 없이 삼키는 것
- 복구할 수 없는 예외까지 모두 무조건 `try-catch`로 막는 것
- 의미 없는 사용자 정의 예외를 과하게 늘리는 것
- 저수준 예외를 상위 계층으로 그대로 노출해 API 의미를 흐리는 것

### 정리
좋은 예외 처리는 예외를 많이 만드는 것이 아니라, 실패를 올바른 계층에서 올바른 이름으로 표현하는 것입니다. 입문 단계에서는 체크 예외와 `try-with-resources`를 통해 실패 지점을 익히고, 실무 구조에서는 도메인 예외와 전역 예외 처리기로 응답 의미를 일관되게 만드는 흐름까지 함께 보아야 합니다.

### 한 줄 정리
사용자 정의 예외의 핵심은 **새 예외를 많이 만드는 것이 아니라, 실패의 의미를 더 정확하게 표현하는 것**입니다.

### ✏️ 예외와 사용자 정의 예외 직접 해보기

도메인 규칙 위반을 표현하는 사용자 정의 예외를 만들어 던져 보라.

!!! example "실습 순서"

    1. **파일 생성** — `hello-java` 프로젝트에 `src/main/java/dev/wonslab/ch05/exceptions/CustomExceptionDemo.java`를 만듭니다. 예외 클래스는 non-public으로 같은 파일에 둡니다.
    2. **뼈대 입력** — 아래 뼈대를 그대로 입력합니다.

        ```java
        package dev.wonslab.ch05.exceptions;

        public class CustomExceptionDemo {
            public static void main(String[] args) {
                // 1) non-public class InsufficientBalanceException extends RuntimeException — 메시지를 받는 생성자 추가
                // 2) withdraw(int balance, int amount) — 잔액보다 큰 금액이면 위 예외를 던지는 메서드 작성
                // 3) 잔액 초과 출금을 try-catch로 잡아 예외 메시지 출력
            }
        }
        ```

    3. **하나씩 구현** — 주석의 과제를 한 항목씩 구현합니다.
    4. **실행·확인** — `mvn compile exec:java -Dexec.mainClass="dev.wonslab.ch05.exceptions.CustomExceptionDemo"` — 추가할 때마다 다시 실행해 출력을 확인합니다.


## 5.3 파일 읽기와 쓰기 기초

**🎯 목표**: 파일 읽기·쓰기를 try-with-resources로 안전하게 한다.

#### 개요

이 문서는 Java에서 파일을 읽고 쓰는 가장 기본적인 흐름을 정리한 가이드입니다. 전통적인 IO와 NIO를 함께 보되, 초중급 Java 개발자가 실제로 자주 쓰는 형태에 집중합니다.

#### 왜 중요한가

파일 입출력은 문법보다 실패 가능성이 더 중요합니다. 경로, 권한, 인코딩, 자원 해제 문제가 자주 얽히기 때문에, 단순 예제라도 안전한 패턴으로 익혀두는 편이 좋습니다.

#### 1. 가장 먼저 기억할 것

- 외부 자원은 반드시 닫혀야 합니다.
- 인코딩을 명확히 하는 편이 안전합니다.
- 큰 파일은 한 번에 모두 읽기보다 스트림 방식이 유리합니다.
#### 현재 예제 소스와 먼저 연결하기

이 장에는 전통적인 IO와 NIO 예제가 함께 나옵니다. 새 코드의 기본값은 `Path` + `Files` + `try-with-resources` 쪽으로 이해하는 편이 좋고, 레거시 코드를 읽을 때는 `BufferedReader`, `FileReader` 흐름을 같이 볼 수 있어야 합니다.

**전통 IO — 한 줄씩 읽기**:

```java
try (BufferedReader br = new BufferedReader(new FileReader("output.txt"))) {
    String line;
    while ((line = br.readLine()) != null) {
        System.out.println(line);
    }
}
```

**NIO — 같은 파일에 내용 덧붙이기**:

```java
Path filePath = Path.of("output.txt");
Files.writeString(filePath, "\n추가 내용: NIO 를 사용한 파일 내용 추가", StandardOpenOption.APPEND);
```

```text
예상 결과
전통적인 IO 예제는 한 줄씩 읽는 패턴과 자원 해제를 보여준다.
NIO 예제는 같은 작업을 더 간결하게 표현하지만, `APPEND` 사용 시 파일 존재 여부를 먼저 고려해야 한다.
```

#### 2. 텍스트 파일 쓰기

가장 단순한 쓰기는 `Files.writeString` 한 줄로 끝납니다.

```java
Path path = Path.of("output.txt");
Files.writeString(path, "Hello Java\n", StandardCharsets.UTF_8);
```

##### 설명

- `Path`는 경로를 표현합니다.
- `Files.writeString`은 간단한 텍스트 파일 작성에 적합합니다.
- 인코딩은 가능하면 명시합니다.
#### 3. 텍스트 파일 읽기

읽기는 쓰기와 짝을 이루는 `Files.readString`으로 시작합니다.

```java
Path path = Path.of("output.txt");
String content = Files.readString(path, StandardCharsets.UTF_8);
System.out.println(content);
```

작은 파일은 `readString`으로 충분하지만, 큰 파일은 라인 단위로 읽는 쪽이 낫습니다.

#### 4. 라인 단위 읽기

파일이 커지면 전체를 한 번에 읽는 대신 `Files.lines`로 한 줄씩 스트리밍합니다.

```java
try (Stream<String> lines = Files.lines(Path.of("app.log"), StandardCharsets.UTF_8)) {
    lines.filter(line -> line.contains("ERROR"))
         .forEach(System.out::println);
}
```

로그 파일처럼 큰 텍스트 파일은 이 패턴이 더 실용적입니다.

#### 5. 내용 추가하기

이미 있는 파일 뒤에 덧붙일 때는 열기 옵션(`StandardOpenOption`)을 함께 지정합니다.

```java
Files.writeString(
    Path.of("output.txt"),
    "추가 내용\n",
    StandardCharsets.UTF_8,
    StandardOpenOption.CREATE,
    StandardOpenOption.APPEND
);
```

`APPEND`만 쓰면 파일이 없을 때 실패할 수 있으므로 `CREATE`를 함께 쓰는 편이 안전합니다.

#### 6. 바이너리 파일 다루기

텍스트가 아닌 파일은 문자열 대신 바이트 배열로 읽고 씁니다.

```java
byte[] data = Files.readAllBytes(Path.of("image.png"));
Files.write(Path.of("copy.png"), data);
```

이미지나 압축 파일처럼 텍스트가 아닌 데이터는 바이트 배열 기반으로 다룹니다.

#### 7. 기존 IO와 NIO를 어떻게 고를까

예전 예제에서는 `FileInputStream`, `FileReader`, `BufferedReader` 같은 전통적인 IO 클래스가 많이 등장합니다. 이 흐름을 이해하는 것은 중요하지만, 새 코드의 기본값은 보통 `Path`, `Files`, `try-with-resources`를 중심으로 잡는 편이 더 낫습니다.

- 간단한 텍스트 파일 읽기/쓰기: `Files.readString`, `Files.writeString`
- 큰 파일 라인 처리: `Files.lines`
- 바이너리 파일 복사: `Files.readAllBytes`, `Files.copy`
- 레거시 API를 읽어야 할 때: `FileInputStream`, `FileReader`, `BufferedReader`
즉, IO를 버리는 것이 아니라 **레거시 코드를 읽을 줄 알되, 새 코드는 NIO 중심으로 작성하는 것**이 실무적인 기준입니다.

##### 보강: NIO의 Buffer와 Channel은 언제 떠올릴까

`Files` API만으로도 대부분의 파일 처리는 충분하지만, NIO를 더 깊게 이해하려면 `Buffer`와 `Channel`의 역할도 같이 알아두는 편이 좋습니다.

- `Buffer`는 읽고 쓸 데이터를 잠시 담아 두는 메모리 공간입니다.
- `Channel`은 파일이나 소켓 같은 외부 자원과 데이터를 주고받는 통로입니다.
- 작은 학습 예제에서는 `Files.readString`이 더 단순하지만, 큰 파일 복사나 네트워크 처리, Direct Buffer 같은 주제로 넘어가면 `ByteBuffer`, `FileChannel` 개념이 다시 등장합니다.

```java
try (FileChannel channel = FileChannel.open(Path.of("data.bin"), StandardOpenOption.READ)) {
    ByteBuffer buffer = ByteBuffer.allocate(1024);

    while (channel.read(buffer) > 0) {
        buffer.flip();
        while (buffer.hasRemaining()) {
            System.out.print((char) buffer.get());
        }
        buffer.clear();
    }
}
```

핵심은 API를 많이 외우는 것이 아니라, **스트림 기반 IO보다 더 낮은 수준에서 버퍼를 직접 다루는 모델이 NIO**라는 점을 이해하는 데 있습니다.

#### 8. 파일 검색과 경로 작업

파일 처리는 읽기와 쓰기에서 끝나지 않습니다. 실제로는 파일을 찾고, 디렉터리를 만들고, 안전하게 삭제하는 작업도 자주 섞입니다.

```java
try (Stream<Path> paths = Files.walk(Path.of("logs"))) {
    paths.filter(path -> path.getFileName().toString().endsWith(".log"))
         .forEach(System.out::println);
}
```

디렉터리 생성은 `Files.createDirectories`, 삭제는 `Files.deleteIfExists`처럼 NIO API를 쓰는 편이 예외 처리와 의도가 더 분명합니다.

#### 9. 대용량 파일은 어떻게 다를까

작은 파일 예제는 이해하기 쉽지만, 실무에서는 파일 전체를 메모리에 올리지 않고 **한 줄씩 읽으면서 통계를 누적하는 방식**이 더 중요합니다.

```java
record CsvStats(long count, int ageSum, double scoreSum, long highScoreCount) {}

Path path = Path.of("sample_data.csv");
long count = 0;
int ageSum = 0;
double scoreSum = 0;
long highScoreCount = 0;

try (Stream<String> lines = Files.lines(path, StandardCharsets.UTF_8)) {
    for (String line : (Iterable<String>) lines.skip(1)::iterator) {
        String[] tokens = line.split(",");
        int age = Integer.parseInt(tokens[2]);
        double score = Double.parseDouble(tokens[3]);

        count++;
        ageSum += age;
        scoreSum += score;
        if (score >= 90.0) {
            highScoreCount++;
        }
    }
}
```

이 패턴의 핵심은 `readAllLines`로 전부 읽는 것이 아니라, **스트리밍 처리로 필요한 집계만 즉시 계산**하는 데 있습니다.

#### 10. 자주 반복되는 작업 패턴

파일 처리 예제를 많이 풀다 보면 결국 반복되는 작업은 몇 가지로 압축됩니다.

- 복사: `Files.copy`
- 병합: 여러 입력 파일을 순서대로 읽어 하나의 출력 파일에 쓰기
- 필터링: CSV나 로그에서 조건에 맞는 줄만 통과시키기
- 검색: 특정 디렉터리에서 파일명이나 확장자 기준으로 찾기
- 정리: 오래된 파일 삭제, 이름 변경, 다른 디렉터리로 이동
즉, API를 많이 외우는 것보다 `읽기 → 변환/필터링 → 쓰기` 흐름을 익히는 것이 더 중요합니다.

#### 11. 자주 하는 실수

- 상대 경로 기준이 어디인지 확인하지 않는 것
- 파일이 크다고 생각하지 않고 `readAllBytes`를 남용하는 것
- 인코딩을 생략해서 운영 환경에서 깨지는 것
- 스트림을 열고 닫지 않는 것
- `File` 기반 예제를 그대로 새 코드 기본값처럼 사용하는 것
- 대용량 파일 문제를 작은 파일 예제처럼 한 번에 읽는 방식으로 푸는 것
#### 실무 연결 포인트

- 로그 분석
- 설정 파일 로드
- CSV 내보내기
- 업로드 파일 저장
- 디렉터리 스캔과 파일 검색
- 임시 파일 생성과 정리
- 대용량 CSV/로그 통계 계산
- 여러 파일 병합과 이동 자동화
이 모두가 결국 파일 입출력 패턴을 안전하게 다루는 문제로 이어집니다.

### ✏️ 파일 읽기와 쓰기 기초 직접 해보기

텍스트 파일을 한 줄씩 읽어 출력하고 새 파일에 써 보라(자원 자동 닫기).

!!! example "실습 순서"

    1. **파일 생성** — `hello-java` 프로젝트에 `src/main/java/dev/wonslab/ch05/fileio/FileReadWriteDemo.java`를 만들고, 읽을 `input.txt`(아무 텍스트 몇 줄)를 프로젝트 루트에 만듭니다.
    2. **뼈대 입력** — 아래 뼈대를 그대로 입력합니다.

        ```java
        package dev.wonslab.ch05.fileio;

        public class FileReadWriteDemo {
            public static void main(String[] args) {
                // 1) try-with-resources + BufferedReader 로 input.txt 를 한 줄씩 읽어 출력
                // 2) try-with-resources + BufferedWriter 로 읽은 줄을 output.txt 에 쓰기
                // 3) input.txt 를 지우고 실행해 IOException 이 어떻게 나는지 확인
            }
        }
        ```

    3. **하나씩 구현** — 주석의 과제를 한 항목씩 구현합니다.
    4. **실행·확인** — `mvn compile exec:java -Dexec.mainClass="dev.wonslab.ch05.fileio.FileReadWriteDemo"` — 추가할 때마다 다시 실행해 출력과 `output.txt` 생성 여부를 확인합니다.


#### 정리

파일 입출력의 핵심은 API를 많이 아는 것이 아니라, 어떤 상황에서 어떤 방식이 안전한지 구분하는 것입니다. 작은 파일, 큰 파일, 텍스트, 바이너리 파일을 나눠서 생각하면 구조가 훨씬 단순해집니다.

#### 한 줄 정리

파일 처리의 핵심은 **읽고 쓰는 코드보다, 자원 해제와 인코딩과 크기 조건을 먼저 생각하는 것**입니다.

---

## 5.4 여러 형식의 파일 처리

**🎯 목표**: CSV·JSON 등 여러 형식의 파일을 처리한다.

#### 개요

이 문서는 CSV, JSON, 엑셀, 로그 파일처럼 실제 업무에서 자주 마주치는 여러 형식의 파일을 어떻게 바라봐야 하는지 정리한 문서입니다. 각 형식의 기술적 차이보다, 어떤 상황에서 어떤 선택을 해야 하는지에 초점을 둡니다.

#### 왜 중요한가

실무에서는 파일을 단순히 읽고 쓰는 것보다, 형식에 맞는 처리 전략을 고르는 일이 더 자주 발생합니다. 같은 파일 처리라도 CSV와 JSON, 엑셀은 목적과 도구가 모두 다릅니다.

#### 1. CSV 파일

##### 언제 자주 쓰는가

- 대량 데이터 업로드와 다운로드
- 간단한 표 형식 교환
- 분석용 데이터 내보내기
##### 장점

- 구조가 단순합니다.
- 사람이 열어보기 쉽습니다.
- 엑셀과도 호환이 좋습니다.
##### 주의할 점

- 쉼표와 줄바꿈이 값 안에 들어갈 수 있습니다.
- 헤더 유무를 팀 안에서 합의해야 합니다.
#### 2. JSON 파일

##### 언제 자주 쓰는가

- 설정 파일
- API 응답 저장
- 구조화된 데이터 교환
##### 장점

- 계층 구조 표현이 쉽습니다.
- 객체 모델과 연결하기 좋습니다.
##### 주의할 점

- 필드 이름이 바뀌면 파싱 코드가 쉽게 깨집니다.
- 유연해 보이지만 스키마 관리는 여전히 중요합니다.
#### 3. 엑셀 파일

##### 언제 자주 쓰는가

- 보고서
- 운영 데이터 정리
- 다중 시트 기반 자료 공유
##### 장점

- 현업 사용자에게 익숙합니다.
- 셀 단위 편집과 서식이 가능합니다.
##### 주의할 점

- 자바 표준 라이브러리만으로는 충분하지 않고 보통 Apache POI 같은 라이브러리가 필요합니다.
- `Workbook`, `Sheet`, `Row`, `Cell` 같은 공통 인터페이스를 먼저 이해하고, `.xlsx`는 `XSSFWorkbook`, 대용량 쓰기는 `SXSSF`를 고려하는 편이 좋습니다.
- 실무에서는 경로 조회, 헤더 작성, 셀 타입 변환 같은 반복 코드를 `ExcelUtils` 같은 유틸로 묶어 두면 예제와 운영 코드를 분리하기 쉬워집니다.
- 셀 타입, 날짜 형식, 공백 처리에서 자주 실수합니다.
#### 4. 로그 파일

##### 언제 자주 쓰는가

- 장애 분석
- 사용자 행동 추적
- 배치 작업 기록
##### 핵심 포인트

로그 파일은 저장 그 자체보다 검색과 필터링이 중요합니다. 따라서 형식이 일정해야 하고, 시간 정보와 레벨이 함께 남아야 합니다.

#### 5. 객체 데이터를 여러 포맷으로 저장할 때

같은 `Person` 목록 같은 데이터를 저장하더라도 포맷에 따라 목적이 다릅니다.

- CSV: 단순 표 데이터 교환, 엑셀 호환이 중요할 때
- JSON: 시스템 간 교환, API 응답 저장, 계층 구조 표현이 필요할 때
- Properties: 소수의 설정 값 저장처럼 키-값 구조가 단순할 때
- ZIP: 데이터 자체보다 묶음과 전달이 중요할 때
- Java 직렬화(`ObjectOutputStream`): 학습용으로는 볼 수 있지만, 장기 저장 포맷의 기본값으로 삼기에는 주의가 필요할 때
핵심은 "무슨 데이터를 저장하느냐"보다 **누가 읽고, 얼마나 오래 유지하며, 어떤 도구로 다시 처리할지**를 먼저 보는 것입니다.

#### 6. Java 직렬화와 구조화 포맷을 어떻게 구분할까

초반 예제에서는 `Serializable`과 `ObjectOutputStream`으로 객체를 그대로 저장하는 실습을 자주 합니다. 이 방식은 Java 내부 구조를 빠르게 체험하는 데는 좋지만, 실무 기본값으로 두기에는 제약이 많습니다.

- 클래스 구조가 바뀌면 호환성이 깨지기 쉽습니다.
- 다른 언어나 도구에서 읽기 어렵습니다.
- 데이터가 사람이 읽기 좋은 형태가 아닙니다.
반대로 JSON, CSV, Properties는 사람이 읽거나 다른 시스템과 교환하기가 더 쉽습니다. 그래서 실무에서는 **직렬화 자체를 이해하되, 교환 포맷은 JSON/CSV 같은 구조화 포맷을 우선 검토**하는 편이 자연스럽습니다.

##### 보강: `serialVersionUID`와 `transient`는 왜 같이 보나

직렬화 예제를 볼 때는 `Serializable`만 외우기보다, 클래스 변경과 민감 정보 제외라는 두 문제를 같이 봐야 합니다.

```java
class Person implements Serializable {
    private static final long serialVersionUID = 1L;

    private String name;
    private transient String password;
}
```

- `serialVersionUID`는 클래스 구조가 바뀌었을 때 역직렬화 호환성을 통제하는 데 도움을 줍니다.
- `transient`는 비밀번호처럼 저장하면 안 되는 필드를 직렬화 대상에서 제외할 때 씁니다.
- 즉, Java 직렬화는 객체 저장 원리를 배우기에는 좋지만, **장기 보관 포맷의 기본값**으로 쓰기보다는 학습용 또는 제한된 내부 용도로 보는 편이 안전합니다.
- 특히 신뢰할 수 없는 바이트를 `ObjectInputStream`으로 역직렬화하면 원격 코드 실행으로 이어질 수 있습니다. 위험의 원리와 방어 패턴(역직렬화 필터 등)은 [[concept-java-serialization-risk]]에서 다룹니다.
#### 7. XML, YAML, HTML, Markdown은 어떻게 볼까

이 형식들도 파일 처리 예제에는 자주 나오지만, 핵심은 문자열을 손으로 파싱하는 데 있지 않습니다.

- XML: DOM, SAX, JAXB, Jackson XML 같은 도구를 통해 구조적으로 다뤄야 합니다. DOM·SAX는 JDK에 들어 있지만, JAXB는 Java 11에서 JDK에서 제거됐으므로(JEP 320) 쓰려면 Jakarta XML Binding 의존성을 따로 추가해야 합니다.
- YAML: 설정 파일로는 유용하지만, 임의 문자열 파싱보다 전용 라이브러리 사용이 안전합니다.
- HTML: 파일 포맷이라기보다 문서 포맷에 가깝고, 읽을 때는 보통 Jsoup 같은 파서를 씁니다.
- Markdown: 사람이 읽는 문서를 만들 때는 좋지만 데이터 저장 포맷 기본값은 아닙니다.
즉, 이런 형식의 실습은 "문자열 다루기 연습"보다 **포맷마다 적합한 도구와 목적이 다르다**는 감각을 익히는 쪽으로 읽어야 합니다.

#### 8. 이미지와 압축 파일

이미지, ZIP, PDF는 텍스트 파일처럼 다룰 수 없습니다. 보통은 바이트 단위 처리, 메타데이터 관리, 변환 라이브러리 사용이 핵심입니다.

#### 예시 선택 기준

- 사람이 표로 수정해야 한다면 엑셀
- 시스템 간 구조화된 교환이라면 JSON
- 대량 행 데이터 교환이라면 CSV
- 소수의 설정 키-값이라면 Properties
- 묶어서 전달해야 한다면 ZIP
- 장애 추적이라면 로그 파일
#### 실무 연결 포인트

파일 형식을 고르는 일은 구현 세부사항이 아니라 인터페이스 설계에 가깝습니다. 어떤 사용자가 읽는지, 사람이 열어볼지, 시스템이 파싱할지 먼저 정하면 구현 선택이 훨씬 쉬워집니다.

### ✏️ 여러 형식의 파일 처리 직접 해보기

CSV 한 줄을 읽어 객체로 파싱하는 코드를 작성하라.

!!! example "실습 순서"

    1. **파일 생성** — `hello-java` 프로젝트에 `src/main/java/dev/wonslab/ch05/formats/CsvLineParseDemo.java`를 만듭니다.
    2. **뼈대 입력** — 아래 뼈대를 그대로 입력합니다.

        ```java
        package dev.wonslab.ch05.formats;

        public class CsvLineParseDemo {
            public static void main(String[] args) {
                String line = "1,alice,alice@example.com";
                // 1) line.split(",") 으로 세 필드를 분리해 출력
                // 2) non-public record User(int id, String name, String email) 를 만들어 파싱 결과를 담기
                // 3) 필드가 3개가 아니면 IllegalArgumentException 을 던지고, 잘못된 줄로 확인
            }
        }
        ```

    3. **하나씩 구현** — 주석의 과제를 한 항목씩 구현합니다.
    4. **실행·확인** — `mvn compile exec:java -Dexec.mainClass="dev.wonslab.ch05.formats.CsvLineParseDemo"` — 추가할 때마다 다시 실행해 파싱 결과를 확인합니다.


#### 정리

여러 형식의 파일 처리는 API를 많이 아는 것보다 목적에 맞는 형식을 고르는 감각이 더 중요합니다. 파일 포맷은 곧 데이터 전달 방식이기 때문에, 읽는 사람과 사용하는 시스템을 함께 고려해야 합니다.

#### 한 줄 정리

여러 형식의 파일 처리의 핵심은 **파일을 어떻게 읽을지가 아니라, 왜 그 형식을 선택하는지 먼저 판단하는 것**입니다.

---

## 5.5 네트워크 프로그래밍 기초

**🎯 목표**: 소켓 기반 네트워크 통신의 기초를 익힌다.

#### 개요

이 문서는 Java에서 네트워크 통신 프로그램을 처음 구조적으로 이해하기 위한 가이드입니다. 네트워크 코드는 문법보다도 **연결이 언제 열리고 닫히는지, 읽기와 쓰기가 언제 멈출 수 있는지, 어떤 단위로 메시지를 구분할 것인지**가 더 중요합니다.

입문 단계에서는 TCP와 UDP 예제를 각각 한 번씩 따라 하는 것보다, `소켓 = 네트워크 통신의 끝점`, `스트림 = 데이터를 주고받는 방식`, `프로토콜 = 메시지를 해석하는 규칙`이라는 큰 구조를 먼저 잡는 편이 훨씬 도움이 됩니다.

#### 왜 네트워크 코드는 따로 공부해야 하는가

파일 처리도 외부 자원을 다루지만, 네트워크는 더 불안정합니다.

- 상대 서버가 꺼져 있을 수 있습니다.
- 연결이 거부될 수 있습니다.
- 응답이 늦어질 수 있습니다.
- 메시지가 한 번에 도착하지 않을 수 있습니다.
- 읽기 작업이 생각보다 오래 블로킹될 수 있습니다.
그래서 네트워크 코드는 정상 동작 예제보다, **실패와 지연이 기본이라는 전제**로 읽어야 합니다.

#### 1. 네트워크 통신의 최소 단위

입문 단계에서 꼭 구분해야 할 것은 세 가지입니다.

##### 1.1 IP 주소

통신 상대가 누구인지 식별하는 주소입니다.

##### 1.2 포트 번호

한 컴퓨터 안에서 어떤 서비스가 통신을 받는지 구분하는 번호입니다.

##### 1.3 소켓

프로그램이 실제로 네트워크 통신을 하기 위해 여는 끝점입니다. Java에서는 `Socket`, `ServerSocket`, `DatagramSocket` 같은 타입으로 표현됩니다.

즉, 네트워크 통신은 "어느 주소의 어느 포트에, 어떤 방식의 소켓으로 연결할 것인가"를 정하는 일에서 시작합니다.

#### 2. TCP와 UDP는 무엇이 다른가

##### 2.1 TCP

TCP는 연결 기반 통신입니다.

- 연결을 맺고 통신합니다.
- 데이터 순서를 보장합니다.
- 손실된 데이터를 재전송할 수 있습니다.
- 대신 연결과 상태를 관리해야 합니다.
Java 애플리케이션에서 요청-응답 구조를 이해하는 입문용 예제로는 TCP가 더 적합한 경우가 많습니다.

##### 2.2 UDP

UDP는 비연결 기반 통신입니다.

- 별도 연결 과정 없이 데이터그램을 보냅니다.
- 빠르지만 순서와 도착을 보장하지 않습니다.
- 메시지 단위가 더 분명합니다.
- 대신 손실과 순서 문제를 애플리케이션이 감당해야 할 수 있습니다.
입문 단계에서는 TCP로 흐름을 먼저 이해하고, UDP는 "왜 메시지 단위와 손실 가능성을 더 의식해야 하는가"를 비교하는 정도로 보는 편이 자연스럽습니다.

#### 3. 서버와 클라이언트는 역할이 다르다

TCP 기준으로 보면 서버와 클라이언트의 차이는 분명합니다.

- 서버: 포트를 열고 연결을 기다립니다.
- 클라이언트: 서버 주소와 포트로 접속을 시도합니다.
흐름은 아래처럼 이해하면 됩니다.

![TCP 서버·클라이언트 연결 흐름 — ServerSocket 생성부터 데이터 송수신까지](assets/diagrams/java-study-ch05-tcp-flow.svg){ loading=lazy }

서버가 `ServerSocket`으로 포트를 열고 `accept()`로 연결을 기다립니다. 클라이언트가 `Socket`으로 접속해 연결이 성립하면, 양쪽은 입출력 스트림으로 데이터를 주고받습니다.

여기서 중요한 점은 `accept()`도, `read()`도 **블로킹 호출**일 수 있다는 것입니다. 즉, 상대가 오지 않거나 데이터를 보내지 않으면 해당 지점에서 대기할 수 있습니다.

#### 4. 네트워크 통신은 결국 스트림을 다루는 일이다

TCP 소켓을 열고 나면 결국 입력 스트림과 출력 스트림을 다루게 됩니다.

```java
try (Socket socket = new Socket("127.0.0.1", 12345);
     BufferedReader reader = new BufferedReader(
         new InputStreamReader(socket.getInputStream()));
     PrintWriter writer = new PrintWriter(socket.getOutputStream(), true)) {

    writer.println("ping");
    String response = reader.readLine();
    System.out.println(response);
}
```

이 코드에서 핵심은 아래입니다.

- 연결은 `Socket`이 담당합니다.
- 읽기는 입력 스트림이 담당합니다.
- 쓰기는 출력 스트림이 담당합니다.
- `println`과 `readLine`을 같이 쓰려면 줄바꿈 규칙이 프로토콜 일부가 됩니다.
즉, 네트워크 코드는 단순히 소켓 API를 쓰는 것이 아니라, **메시지를 어떤 형식으로 경계 지을지**까지 함께 설계해야 합니다.

#### 5. 아주 작은 TCP 에코 서버 예제로 흐름 보기

아래는 TCP 에코 서버와 클라이언트의 핵심 흐름만 발췌한 참고 코드입니다. 파일로 만들어 실제로 실행하는 완성본은 뒤의 "실제로 띄워 보기"에서 `EchoServer`·`EchoClient`로 다룹니다.

##### 서버

```java
ServerSocket serverSocket = new ServerSocket(8888);
System.out.println("서버 시작. 클라이언트 대기 중...");

Socket clientSocket = serverSocket.accept();
System.out.println("클라이언트 연결됨: " + clientSocket.getInetAddress());

BufferedReader in = new BufferedReader(new InputStreamReader(clientSocket.getInputStream()));
PrintWriter out = new PrintWriter(clientSocket.getOutputStream(), true);
```

##### 클라이언트

```java
Socket socket = new Socket("127.0.0.1", 8888);
System.out.println("서버에 연결됨");

BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
PrintWriter out = new PrintWriter(socket.getOutputStream(), true);

out.println("hello");
System.out.println("서버 응답: " + in.readLine());
```

```text
예상 결과
서버를 먼저 띄우면 "서버 시작. 클라이언트 대기 중..."가 출력된다.
클라이언트 연결 후 서버는 연결 IP와 메시지를 출력하고, 클라이언트는 "서버 응답: ..." 형태의 응답을 받는다.
이 예제는 `accept()`와 `readLine()`이 블로킹될 수 있다는 점까지 함께 보여준다.
```

이 예제는 단순하지만 네트워크 통신의 핵심이 다 들어 있습니다.

- 서버는 포트를 열고 대기합니다.
- 클라이언트는 접속합니다.
- 양쪽은 스트림으로 데이터를 주고받습니다.
- 읽기와 쓰기 규칙이 맞아야 합니다.
- 자원은 반드시 닫혀야 합니다.
#### 6. 블로킹을 이해하지 못하면 통신 코드가 자주 멈춘다

네트워크 코드 초보 단계에서 가장 흔한 혼란은 "왜 프로그램이 멈춘 것처럼 보이는가"입니다. 실제로는 멈춘 것이 아니라 읽기나 연결 대기에서 블로킹 중인 경우가 많습니다.

대표적인 블로킹 지점:

- `serverSocket.accept()`
- `reader.readLine()`
- `socket.connect()`
그래서 네트워크 코드에서는 아래 질문을 항상 붙여야 합니다.

- 지금 이 호출은 상대가 없으면 얼마나 기다리는가
- 타임아웃을 둘 것인가
- 한 줄이 오기를 기다리는가, 바이트 단위로 읽는가
#### 7. 예외는 정상 흐름처럼 다뤄야 한다

네트워크 코드에서는 예외가 드문 일이 아닙니다. 오히려 설계의 일부입니다.

자주 보게 되는 예외는 아래와 같습니다.

- `UnknownHostException`: 호스트 이름을 찾지 못함
- `ConnectException`: 연결 거부
- `SocketTimeoutException`: 제한 시간 초과
- `SocketException`: 소켓 종료나 연결 문제
- `IOException`: 입출력 전반 문제
중요한 점은 네트워크 예외를 `e.printStackTrace()`로 끝내지 말고, **연결 실패인지, 읽기 실패인지, 상대 종료인지** 문맥을 나눠 해석하는 습관입니다.

#### 8. UDP는 "메시지 단위"를 더 분명히 본다

UDP에서는 `DatagramPacket` 단위로 송수신하기 때문에, TCP보다 메시지 경계가 더 분명합니다.

```java
byte[] buffer = new byte[1024];
DatagramPacket packet = new DatagramPacket(buffer, buffer.length);
socket.receive(packet);
```

입문 단계에서 기억할 기준은 아래입니다.

- TCP는 스트림 기반이라 메시지 경계를 직접 정해야 합니다.
- UDP는 데이터그램 단위라 한 번의 송신이 한 메시지처럼 보이기 쉽습니다.
- 대신 UDP는 도착과 순서를 보장하지 않습니다.
즉, UDP는 빠르지만 애플리케이션이 더 많은 가정을 직접 다뤄야 합니다.

#### 9. 프로토콜이 없으면 통신은 금방 꼬인다

서버와 클라이언트가 연결되었다고 해서 통신이 완성된 것은 아닙니다. 서로 **어떤 형식으로 말할지** 정해야 합니다.

예를 들어 아래 항목이 모두 프로토콜 일부가 됩니다.

- 메시지를 줄바꿈으로 끝낼지
- JSON 한 덩어리를 보낼지
- 길이 정보를 먼저 보낼지
- 요청 하나에 응답 하나인지
- 종료 신호를 어떻게 표현할지
초보 단계에서는 `println`과 `readLine` 기반의 간단한 텍스트 프로토콜로 시작하는 편이 좋습니다. 핵심은 복잡한 포맷보다, **양쪽이 같은 규칙을 공유하는 것**입니다.

#### 10. 통신 코드에서 꼭 지켜야 할 기본 습관

지금까지 본 내용을 습관 다섯 가지로 압축하면 아래와 같습니다.

- `try-with-resources`로 소켓과 스트림을 닫기
- 포트와 호스트를 상수나 설정으로 분리하기
- 예외 메시지에 연결 대상과 상황을 함께 남기기
- 블로킹 가능 지점을 의식하기
- 메시지 경계를 명확히 정하기
이 다섯 가지가 잡히면 네트워크 예제가 단순 장난감 코드에서 실무형 코드로 넘어가기 쉬워집니다.

#### 실제로 띄워 보기 — 서버 먼저, 클라이언트는 다른 터미널

소켓 실습의 핵심은 **서버를 먼저 띄우고, 클라이언트를 별도 터미널에서 실행**하는 것입니다. 이 실습은 `hello-java` 프로젝트에 넣지 않고, 빈 작업 디렉터리에 단일 파일로 저장해 `javac`로 바로 컴파일합니다. 아래 두 파일을 만들어 그대로 실행해 봅니다.

**파일**: EchoServer.java

```java
import java.io.*;
import java.net.*;

public class EchoServer {
    public static void main(String[] args) throws IOException {
        try (ServerSocket server = new ServerSocket(8888)) {
            System.out.println("서버 시작 — 8888에서 클라이언트 대기 중...");
            try (Socket socket = server.accept();
                 BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
                 PrintWriter out = new PrintWriter(socket.getOutputStream(), true)) {
                System.out.println("클라이언트 연결됨: " + socket.getInetAddress());
                String line = in.readLine();
                System.out.println("받음: " + line);
                out.println("echo: " + line);
            }
        }
    }
}
```

**파일**: EchoClient.java

```java
import java.io.*;
import java.net.*;

public class EchoClient {
    public static void main(String[] args) throws IOException {
        try (Socket socket = new Socket("127.0.0.1", 8888);
             PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
             BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()))) {
            out.println("hello");
            System.out.println("서버 응답: " + in.readLine());
        }
    }
}
```

컴파일과 실행은 터미널 두 개에서 순서대로 진행합니다.

```bash
# 터미널 1 — 서버 (먼저 실행, 포그라운드로 계속 떠 있음)
javac EchoServer.java
java EchoServer
# → "서버 시작 — 8888에서 대기 중..." 출력 후 멈춘 듯 보이면 정상
```

서버가 대기 상태로 들어간 것을 확인한 뒤, 두 번째 터미널에서 클라이언트를 실행합니다.

```bash
# 터미널 2 — 클라이언트 (별도 창)
javac EchoClient.java
java EchoClient
# → 클라이언트: "서버 응답: echo: hello"
#   서버 창:   "클라이언트 연결됨: /127.0.0.1", "받음: hello"
```

> ⚠️ **서버가 멈춘 듯 보이는 건 오류가 아닙니다.** `accept()`가 연결을 기다리는 정상 상태입니다. 그래서 클라이언트는 **반드시 다른 터미널**에서 실행합니다(같은 터미널은 서버가 점유 중).

```bash
# 클라이언트 코드 없이 서버만 빠르게 확인 (한 줄 입력 후 Enter)
nc 127.0.0.1 8888          # Mac/Linux
# Windows: ncat 127.0.0.1 8888   (telnet은 기본 비활성일 수 있음)
```

- `javac`/`java`는 Mac·Windows 공통입니다. 빠른 확인 도구만 `nc`(Mac/Linux) ↔ `ncat`(Windows)로 다릅니다.
- `Address already in use` → 8888을 이미 다른 프로세스가 사용 중입니다. 포트를 바꾸거나 기존 프로세스를 종료합니다.

---

### ✏️ 네트워크 프로그래밍 기초 직접 해보기

에코 서버와 클라이언트를 만들어 한 줄을 주고받은 뒤, 보내는 메시지나 응답 형식을 바꿔 다시 실행해 보라.

!!! example "실습 순서"

    1. **파일 작성** — 프로젝트 없이, 빈 작업 디렉터리에 위 `EchoServer.java`·`EchoClient.java`(5.5)를 단일 파일로 저장합니다.
    2. **실행** — 위 절의 명령 재사용: 터미널 1에서 `javac EchoServer.java` 후 `java EchoServer`, 터미널 2에서 `javac EchoClient.java` 후 `java EchoClient`로 한 줄을 주고받습니다.
    3. **수정** — 클라이언트가 보내는 메시지나 서버 응답 형식(예: `echo:` 대신 대문자 변환)을 바꿉니다.
    4. **재실행** — 바꾼 파일을 다시 컴파일해 두 터미널에서 실행하고, 달라진 응답을 확인합니다.


#### 공식 문서 기준으로 더 보면 좋은 자료

- [Socket API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/net/Socket.html)
- [ServerSocket API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/net/ServerSocket.html)
- [DatagramSocket API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/net/DatagramSocket.html)
- [DatagramPacket API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/net/DatagramPacket.html)

#### 정리

네트워크 프로그래밍 기초의 핵심은 TCP와 UDP 예제를 각각 외우는 데 있지 않습니다. 서버와 클라이언트의 역할, 블로킹 호출, 스트림과 메시지 경계, 예외 처리, 자원 해제를 하나의 구조로 이해해야 실제 통신 코드를 읽고 고칠 수 있습니다.

#### 한 줄 정리

네트워크 입문의 핵심은 소켓 문법이 아니라, **연결과 메시지와 실패를 한 흐름으로 보는 감각**을 만드는 것입니다.

---

> JDBC는 7장 앞부분으로 옮겼습니다([[java-study-ch07]]).

> 이 장의 파일 처리 설계 실습과 실전문제·풀이는 [[guide-java-practice-io-files]]에 모았습니다.

---
