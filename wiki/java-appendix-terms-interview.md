---
title: "부록 D. 용어와 면접 질문"
type: synthesis
tags: [java, spring-security, interview, cs, glossary, appendix]
sources:
  - wiki/java-study-ch08.md
  - wiki/java-study-ch11.md
  - java-study/java-study-ch08-서버와인증.md
  - java-study/java-study-ch11-부록.md
created: 2026-12-04
updated: 2026-12-04
description: "Spring Security 핵심 용어와 CS·Java 면접 질문을 짧은 답변으로 모아 둔 찾아보기용 부록입니다."
---

# 부록 D. 용어와 면접 질문

> 본문을 읽다가 용어가 헷갈리거나, 면접 형식으로 빠르게 점검하고 싶을 때 찾아보는 부록입니다. 1절의 Spring Security 용어는 [[java-study-ch08]]의 인증 흐름과 함께 읽고, 2·3절의 면접 질문은 각 질문 끝의 연결 문서로 돌아가 자세한 설명을 확인합니다.

## 1. Spring Security 용어 정리

### 개요

이 문서는 Spring Security를 읽을 때 반복해서 등장하는 핵심 용어를 정리한 책 본문 보조 문서입니다. 설정 코드가 어려운 이유는 문법보다 용어가 낯설기 때문입니다. 그래서 이 문서에서는 단어 뜻만 나열하지 않고, **각 용어가 인증 흐름에서 어디에 등장하는지**를 함께 설명합니다.

### 왜 용어 정리가 먼저 필요한가

Spring Security 문서를 읽다 보면 `Authentication`, `Principal`, `SecurityContextHolder`, `AuthenticationManager`, `GrantedAuthority` 같은 이름이 계속 나옵니다. 이 단어들을 흐름 없이 외우면 설정 코드가 암기 과목처럼 느껴집니다. 반대로 용어의 위치를 알고 나면 코드가 훨씬 덜 복잡해 보입니다.

### 가장 먼저 구분할 두 개념

- 인증(Authentication): 누구인지 확인하는 과정
- 인가(Authorization): 무엇을 할 수 있는지 판단하는 과정
이 두 개념을 섞어 이해하면 대부분의 보안 설정이 흐려집니다.

### 핵심 용어

| 용어 | 뜻 | 인증 흐름에서 어디에 등장하나 |
|------|-----|------------------------------|
| `Authentication` | 인증 요청·결과를 담는 객체 (누구 + 권한) | 검증 결과가 담겨 요청 문맥에 저장됨 |
| `Principal` | 인증된 주체(보통 로그인 사용자) | `Authentication` 안의 "누구" 부분 |
| `GrantedAuthority` | 부여된 권한 (`ROLE_USER`·`ROLE_ADMIN` 등) | 인가(무엇을 할 수 있나) 판단 기준 |
| `UserDetails` | 사용자 정보 + 권한의 표준 인터페이스 | 로그인 시 조회한 회원을 표현 |
| `UserDetailsService` | 사용자를 조회하는 서비스 | 로그인 검증 단계에서 회원 조회 |
| `AuthenticationManager` | 자격(이메일/비밀번호)을 검증하는 관문 | 로그인 요청에서 인증 수행 |
| `SecurityContextHolder` | 현재 요청의 인증 객체 보관소 | 검증 끝난 `Authentication` 저장·조회 |
| `SecurityFilterChain` | 요청이 통과하는 보안 필터들의 사슬 | 모든 보호 요청이 지나감 |
| `AuthenticationFilter`(JWT) | 요청의 토큰을 읽어 `Authentication` 재구성 | 보호 API의 모든 요청 |

### 참고 — 실무 저장소에서 특히 구분할 용어

참고로 실무 저장소에서는 아래 구분이 특히 중요합니다.

- `AuthenticationManager`: 로그인 요청에서 이메일/비밀번호를 검증할 때 사용
- `JwtAuthenticationFilter`: 보호된 요청에서 Bearer 토큰을 읽고 검증할 때 사용
- `UserDetailsService`: 로그인 시 회원을 조회할 때 사용
- `SecurityContextHolder`: 검증이 끝난 인증 객체를 현재 요청 문맥에 저장할 때 사용

**로그인 시점의 코드** — `AuthenticationManager`가 자격을 검증하고 토큰을 발급합니다:

```java
Authentication authentication = authenticationManager.authenticate(authenticationToken);
String jwt = jwtTokenProvider.createToken(authentication);
```

**JWT 요청 시점의 코드** — 토큰에 담긴 사용자 정보(이를 클레임이라고 부릅니다 — [[java-study-ch08]]의 토큰 기반 인증에서 다룹니다)로 principal을 만들어 `Authentication`을 재구성합니다:

```java
UserDetails principal = new CustomUserDetails(memberId, email, name, authorities);
return new UsernamePasswordAuthenticationToken(principal, token, authorities);
```

```text
예상 결과
로그인 시에는 이메일/비밀번호 검증이 수행되고,
JWT 요청 시에는 토큰 클레임으로 Authentication이 다시 구성된다.
이 실무 구조의 JWT 요청 흐름은 매 요청마다 DB 재조회를 강제하는 구조가 아니라 토큰 클레임 기반 재구성에 가깝다.
```

### 1. `Authentication`은 가장 자주 등장하는 중심 객체다

`Authentication`은 단순히 "로그인 여부"만 담는 값이 아닙니다. 보통 아래 정보를 함께 가집니다.

- principal: 현재 사용자 식별 정보
- credentials: 자격 증명
- authorities: 권한 목록
- authenticated: 인증 여부
중요한 점은 `Authentication`이 인증 전 입력값으로도 쓰이고, 인증 후 결과 객체로도 쓰인다는 점입니다.

### 2. `Principal`과 사용자 엔티티는 같은 것이 아니다

실무에서 자주 하는 오해가 이것입니다. `principal`은 현재 인증된 사용자를 대표하는 보안 관점의 정보이고, 애플리케이션의 회원 엔티티와 완전히 동일한 개념은 아닙니다.

즉, 보안 계층이 필요로 하는 사용자 표현과 도메인 모델은 연결될 수는 있어도 항상 같지는 않습니다.

### 3. `AuthenticationManager`와 `AuthenticationProvider`

Spring Security는 인증을 한 클래스가 전부 처리하지 않습니다.

- `AuthenticationManager`: 인증 요청을 받아 적절한 처리로 위임
- `AuthenticationProvider`: 실제 인증 로직 수행
이 구조 덕분에 인증 방식이 달라도 큰 흐름은 유지됩니다.

- 폼 로그인
- 세션 기반 로그인
- JWT 기반 요청 인증
- OAuth2 기반 인증
즉, 어떤 방식을 쓰더라도 "누가 인증을 총괄하고, 누가 실제 검증을 수행하는가"를 분리해서 볼 수 있습니다.

### 4. `UserDetailsService`는 회원 조회와 시큐리티 구조를 연결한다

`UserDetailsService`는 보통 사용자 이름이나 이메일을 기준으로 회원 정보를 불러오는 역할을 맡습니다.

실무에서 로그인 문제가 생기면 아래를 먼저 점검하게 됩니다.

- 사용자를 제대로 찾는가
- 비밀번호 비교가 올바른가
- 권한 목록이 기대대로 붙는가
즉, `UserDetailsService`는 DB 회원 정보와 시큐리티 인증 구조가 만나는 접점입니다.

### 5. `PasswordEncoder`는 비밀번호를 안전하게 다루기 위한 기본 장치다

비밀번호는 평문 그대로 저장하면 안 됩니다. Spring Security에서는 `PasswordEncoder`를 통해 해시 기반 저장과 비교를 수행합니다.

실무에서는 보통 아래 질문을 같이 보게 됩니다.

- 회원가입 시 해시가 올바르게 적용되는가
- 로그인 시 같은 인코더로 비교하는가
- 테스트 코드가 평문 기준으로 오해를 만들고 있지 않은가
### 6. `SecurityContextHolder`는 현재 요청의 인증 상태를 보관한다

인증이 성공하면 결과는 `SecurityContextHolder`를 통해 현재 실행 문맥에 저장됩니다.

```java
Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
```

이 구조 덕분에 컨트롤러나 서비스에서 현재 사용자를 조회할 수 있습니다. 그래서 인증의 핵심은 로그인 API를 성공시키는 데서 끝나지 않고, **그 결과가 현재 요청 문맥에 반영되는가**까지 포함합니다.

### 7. `GrantedAuthority`는 권한 판단의 기본 단위다

인가에서 핵심은 역할 이름 자체보다, 현재 사용자가 어떤 권한 목록을 갖고 있는가입니다. Spring Security는 이를 `GrantedAuthority`로 표현합니다.

`ROLE_ADMIN`, `ROLE_USER` 같은 문자열을 보게 되는 이유도 이 구조 때문입니다. `hasRole`, `hasAuthority` 차이도 결국 이 권한 표현 방식과 연결됩니다.

### 8. 인증 실패와 인가 실패는 처리 지점이 다르다

이 부분은 운영에서 특히 중요합니다.

- `AuthenticationEntryPoint`: 인증이 안 된 요청을 처리
- `AccessDeniedHandler`: 인증은 되었지만 권한이 부족한 요청을 처리
이 둘을 구분해야 401과 403을 제대로 해석할 수 있습니다.

### 설정에서 자주 보이는 메서드

- `authorizeHttpRequests()`: 요청별 인가 규칙 시작
- `requestMatchers()`: 경로 패턴 지정
- `permitAll()`: 인증 없이 허용
- `authenticated()`: 인증된 사용자만 허용
- `hasRole()`: 특정 역할 요구
- `formLogin()`: 폼 로그인 설정
- `logout()`: 로그아웃 흐름 설정
- `sessionManagement()`: 세션 생성 정책 제어
- `addFilterBefore()`: 커스텀 필터 순서 조정
### 실무 연결 포인트

- 로그인 실패는 `UserDetailsService`와 `PasswordEncoder`부터 봅니다.
- 권한 문제는 `GrantedAuthority`, `requestMatchers`, `hasRole`을 먼저 봅니다.
- JWT를 쓰더라도 `Authentication`과 `SecurityContextHolder` 구조는 그대로 유지됩니다.
- 필터 순서를 잘못 잡으면 인증이 되기도 전에 요청이 차단될 수 있습니다.
### 자주 헷갈리는 지점

- 인증 객체와 회원 엔티티는 같은 것이 아닙니다.
- `permitAll()`은 인증 없이 허용하는 것이지, 보안이 아예 없는 설정과는 다릅니다.
- JWT를 도입한다고 해서 시큐리티 용어가 사라지지 않습니다.
- `SecurityContextHolder`는 로그인 컨트롤러 안에서만 쓰는 것이 아닙니다.
### 공식 문서 기준으로 더 보면 좋은 자료

- [Servlet Authentication Architecture](https://docs.spring.io/spring-security/reference/servlet/authentication/architecture.html)
- [Authorization Architecture](https://docs.spring.io/spring-security/reference/servlet/authorization/architecture.html)
- [Password Storage](https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html)
### 정리

Spring Security 용어는 단어 뜻만 아는 것으로는 부족합니다. 각 용어가 인증 흐름의 어느 지점에서 등장하는지 함께 이해해야 설정과 디버깅이 쉬워집니다.

### 한 줄 정리

Spring Security 용어 학습의 핵심은 **단어 암기**가 아니라, 그 용어가 인증 흐름의 어디에 놓이는지 아는 것입니다.

## 2. 기술면접 예상질문

### 개요
이 문서는 CS 전반을 면접형 질문과 짧은 답변으로 점검하는 참고 문서입니다.
길게 다시 읽고 싶을 때는 개발자 기본 지식([[java-appendix-cs-basics]] 3절)을, 빠르게 확인할 때는 이 문서를 사용합니다.

### 질문과 짧은 답변

#### 1. 프로세스와 스레드의 차이는 무엇인가
프로세스는 독립된 메모리 공간을 가진 실행 단위이고, 스레드는 같은 프로세스 안에서 자원을 공유하며 실행되는 작업 단위입니다.

#### 2. TCP와 UDP의 차이는 무엇인가
TCP는 연결, 순서 보장, 재전송을 제공하는 신뢰성 중심 프로토콜이고, UDP는 연결 없이 빠르게 보내는 속도 중심 프로토콜입니다.

#### 3. HTTP가 스테이트리스라는 말은 무엇인가
각 요청이 독립적으로 처리되고, 서버가 이전 요청의 상태를 기본적으로 기억하지 않는다는 뜻입니다.

#### 4. 인덱스는 왜 성능을 높이는가
조건 검색과 정렬에 필요한 탐색 범위를 줄여 디스크 접근 비용을 낮추기 때문입니다.

#### 5. 정규화는 왜 필요한가
중복 데이터를 줄이고 갱신 이상을 막아 데이터 무결성을 높이기 위해 필요합니다.

#### 6. 캐시가 빠른 이유는 무엇인가
CPU에 더 가까운 빠른 저장소에 자주 쓰는 데이터를 올려 두기 때문입니다. 핵심 원리는 참조 지역성입니다.

#### 7. 교착 상태가 발생하는 대표 조건은 무엇인가
상호 배제, 점유와 대기, 비선점, 환형 대기가 함께 성립할 때 발생할 수 있습니다.

#### 8. 시스템 콜은 왜 필요한가
사용자 프로그램이 파일, 네트워크, 프로세스 같은 운영체제 자원에 안전하게 접근하려면 커널 기능을 호출해야 하기 때문입니다.

#### 9. 트랜잭션의 핵심은 무엇인가
여러 작업을 하나의 논리 단위로 묶고, 모두 성공하거나 모두 실패하게 만들어 데이터 일관성을 지키는 것입니다.

#### 10. 로드 밸런싱은 왜 쓰는가
트래픽을 여러 서버에 분산해 가용성과 처리량을 높이고 특정 서버 과부하를 막기 위해 사용합니다.

### 연결 문서
- 컴퓨터 구조: 컴퓨팅 구조 ([[java-appendix-cs-basics]] 1절)
- 네트워크: 네트워크 구조 ([[java-appendix-cs-basics]] 2절)
- 데이터베이스: 데이터베이스 설계 ([[java-study-ch07]])

### 한 줄 정리
이 문서는 CS 전반을 면접 답변 길이로 빠르게 점검하는 체크리스트입니다.

## 3. Java 면접 질문

### 개요
이 문서는 Java 언어, 객체지향, SOLID, 예외, 메모리 같은 주제를 면접형 질문으로 빠르게 점검하는 참고 문서입니다.
긴 설명이 필요하면 본문 유지본으로 돌아가고, 여기서는 짧고 정확하게 답하는 연습에 집중합니다.

### 질문과 짧은 답변

#### 1. Java의 장점은 무엇인가
JVM 위에서 동작해 운영체제 의존성이 낮고, 라이브러리 생태계가 넓으며, 메모리 관리와 예외 처리 같은 언어 차원의 기본기가 잘 갖춰져 있습니다.

#### 2. 클래스와 객체의 차이는 무엇인가
클래스는 상태와 행동을 정의한 설계도이고, 객체는 그 설계도로부터 생성된 실행 시점의 실체입니다.

#### 3. 캡슐화가 왜 중요한가
객체 내부 상태를 직접 노출하지 않고 책임 있는 메서드로만 다루게 만들어 변경 영향을 줄이고 불변식을 지키기 쉽기 때문입니다.

#### 4. 상속보다 합성을 우선하라는 말은 무슨 뜻인가
코드 재사용을 위해 무리하게 계층을 만들기보다, 필요한 기능을 가진 객체를 조합해 결합도를 낮추라는 뜻입니다.

#### 5. 다형성은 실무에서 어떻게 쓰이는가
같은 인터페이스를 통해 서로 다른 구현을 교체 가능하게 만들어 분기문을 줄이고 확장에 열려 있는 구조를 만들 때 사용합니다.

#### 6. 추상 클래스와 인터페이스는 어떻게 다르게 보아야 하는가
추상 클래스는 공통 상태와 기본 동작을 함께 묶을 때, 인터페이스는 역할과 계약을 분리할 때 더 적합합니다.

#### 7. checked exception과 unchecked exception의 차이는 무엇인가
checked exception은 컴파일 시 처리 여부를 강제하고, unchecked exception은 주로 프로그래밍 오류나 잘못된 상태를 나타냅니다.

#### 8. equals와 hashCode를 함께 재정의해야 하는 이유는 무엇인가
해시 기반 컬렉션에서 같은 객체로 취급되려면 동등성 판단과 해시 계산 규칙이 일치해야 하기 때문입니다.

#### 9. String은 왜 불변인가
공유와 캐싱이 쉬워지고, 해시값 안정성과 보안성이 높아지며, 멀티스레드 환경에서 다루기 쉬워지기 때문입니다.

#### 10. JVM 메모리를 설명할 때 최소 무엇을 말해야 하는가
스택, 힙, 메서드 영역 계열 개념과 객체 생성, 참조, 가비지 컬렉션의 관계를 함께 설명해야 합니다.

### 연결 문서
- 객체지향: 객체지향 프로그래밍 ([[java-study-ch02]])
- 설계 원칙: 객체지향 원칙별 샘플 코드 ([[java-study-ch02]])
- 예외: 예외와 사용자 정의 예외 ([[java-study-ch05]])
- JVM: JVM 기초 가이드 1: 개념과 구성 원리 ([[java-study-ch10]])

### 한 줄 정리
이 문서는 Java와 객체지향을 짧고 정확하게 답하는 연습용 질문집입니다.

## 관련 페이지

- [[java-study-ch08]] — Spring Security 인증 흐름·토큰 기반 인증의 본문
- [[java-appendix-cs-basics]] — 기술면접 질문의 배경이 되는 컴퓨팅·네트워크 기초
- [[java-study-ch10]] — JVM 메모리·동시성 기초
- [[java-study-ch11]] — 부록 안내
