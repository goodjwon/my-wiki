---
title: "Java 스터디 — 환경과 실행"
type: source
tags: [java, study, ch01]
sources: [java-study/java-study-ch01-환경과실행.md]
created: 2026-04-18
updated: 2026-12-04
---

# 환경과 실행

## 🎯 이 장에서 배우는 것

- JDK·JRE·JVM의 차이와 개발 환경(IDE·계정) 세팅
- "한 번 작성, 어디서나 실행"이 가능한 이유
- 첫 프로그램 실행 → **빌드 도구(Maven·Gradle)로 첫 프로젝트 생성·빌드·실행**

**단계**: 1단계 — Java Core · **앞 장**: [[java-study-ch00]] · **다음 장**: [[java-study-ch02]]

> **따라 하는 법**: 위에서 아래로 읽으며 코드를 직접 쳐본다. 설치 → Hello World → **1.2에서 Maven/Gradle로 진짜 프로젝트를 만들어 빌드·실행**까지 명령으로 한 바퀴 돌린다.

---

## 1.0 개발 환경과 계정 준비

**🎯 목표**: JDK 설치·IDE·계정까지 개발 환경을 끝까지 세팅한다.

### 개요
이 문서는 **초중급 Java 개발자**가 스터디나 프로젝트를 시작하기 전에 필요한 개발 환경과 계정을 한 번에 준비할 수 있도록 정리한 가이드입니다. 설치 링크만 모으는 것이 아니라, 무엇을 왜 먼저 준비해야 하는지를 중심으로 설명합니다.

### 왜 먼저 준비해야 하는가
학습 초반에는 문법보다 환경 차이로 더 자주 막힙니다. GitHub, JDK, IDE, 협업 도구가 미리 준비되어 있으면 이후 실습 문서와 프로젝트 셋업을 훨씬 부드럽게 따라갈 수 있습니다.

### 대상 독자
- Java와 Spring 학습을 시작하는 초중급 개발자
- 스터디 또는 팀 프로젝트에 처음 참여하는 개발자
- 개발 도구와 계정을 한 번에 정리하고 싶은 개발자

### 이 교재의 실습 프로젝트
이 교재는 외부 저장소를 내려받지 않습니다. 독자가 직접 만드는 아래 두 프로젝트로 처음부터 끝까지 따라가는 구성입니다.

#### ① Java 실습 프로젝트 — 1.2에서 직접 생성
- 1.2에서 Maven 또는 Gradle로 직접 만드는 순수 Java 프로젝트 `hello-java`입니다.
- Java 문법, 객체, 함수형, 예외, 파일 처리, 네트워크, 패턴처럼 **작게 실행해 볼 수 있는 예제**(2~5장·9장 실습)의 기준입니다.

#### ② Spring `demo` 프로젝트 — 6.1에서 직접 생성
- 6장 6.1에서 Spring 공식 프로젝트 생성 사이트인 start.spring.io로 직접 만드는 Spring Boot 4.1.1(start.spring.io 기본값), Java 21 기준 프로젝트입니다.
- 설정, 실행, 보안, 테스트, 데이터 접근처럼 **프로젝트형 설명**(6~8장·10장)의 기준선입니다.

#### 독자가 먼저 맞춰야 할 기준
- 두 실습 프로젝트를 따라가려면 Java 21 환경이 가장 안전합니다.
- 예제 대부분은 Java 17에서도 동작하지만, 문서를 읽는 기준선은 우선 Java 21로 맞추는 편이 흐름이 덜 흔들립니다.

### 1. GitHub
- GitHub 계정을 생성합니다.
- 학생이라면 Education Pack 신청 여부를 확인합니다.
- 로컬 PC에 Git을 설치합니다.
[GitHub](https://github.com/)

### 2. Notion
- 스터디 자료를 읽고 협업 문서를 정리하기 위해 Notion 계정을 준비합니다.
- 학생 요금제나 교육용 플랜이 필요한지 확인합니다.

### 3. Java
- JDK 21 또는 학습 기준 버전을 설치합니다.
- `JAVA_HOME`과 PATH를 함께 점검합니다.
- Windows라면 환경 변수 설정을 반드시 확인합니다.
[Eclipse Temurin (Adoptium)](https://adoptium.net/)

### 4. IDE

#### IntelliJ IDEA
- JetBrains Toolbox App으로 설치하면 버전 관리가 편합니다.
- IntelliJ IDEA는 Community·Ultimate 두 판으로 나뉘던 배포가 하나의 통합판으로 합쳐졌습니다. 구독 없이도 Java 학습에 필요한 기본 기능은 무료로 쓸 수 있습니다.
[JetBrains](https://www.jetbrains.com/ko-kr/)

#### VS Code
- 가벼운 편집기 용도로 유용합니다.
- 필요한 확장은 최소한으로 설치하는 편이 좋습니다.
- 예: Live Server, Live Share
[VS Code](https://code.visualstudio.com/)

### 5. 협업 도구
- Slack: 공지, 질문, 빠른 커뮤니케이션
- Google Meet: 원격 회의
- Google 원격 데스크톱: 원격 지원이 필요할 때 사용

### 6. Docker
- 컨테이너 기반 실습이나 로컬 개발 환경 통일이 필요하다면 Docker Desktop을 준비합니다.
[Docker Desktop](https://www.docker.com/products/docker-desktop/)

### 7. MySQL
- 로컬 DB 실습이 필요하면 MySQL을 설치합니다.
- 초반에는 설치 없이 쓰는 경량 자바 DB인 H2로 시작해도 되지만, DB 차이를 경험하려면 MySQL 설치가 도움이 됩니다.
- 장기 지원판인 MySQL 8.4 LTS를 기준으로 하고, 설치가 번거로우면 Docker로 띄워도 됩니다(`docker run -d --name mysql -e MYSQL_ROOT_PASSWORD=비밀번호 -p 3306:3306 mysql:8.4`). 예전 Windows용 MySQL Installer는 8.0 이후 버전에서 제공되지 않으므로 아래 Community Server 다운로드 페이지를 씁니다.
[MySQL Community Server](https://dev.mysql.com/downloads/mysql/)

### 8. 짝코딩과 협업 준비
- GitHub 저장소 초대 여부를 확인합니다.
- JetBrains 또는 VS Code 기반 짝코딩 도구를 확인합니다.
- 협업 전에는 같은 JDK와 Git 버전을 사용하는지 먼저 맞춥니다.

### 자주 하는 실수
- 계정만 만들고 실제 로그인과 접근 권한 확인을 하지 않는 것
- JDK 설치 후 환경 변수 설정을 확인하지 않는 것
- IDE와 Git 설치를 미루다가 실습 중간에 막히는 것
- 협업 도구를 나중에 맞추려다 초기 세팅을 반복하는 것

### ✏️ 개발 환경과 계정 준비 직접 해보기

JDK를 설치하고 IDE에서 새 프로젝트를 만들어 `main` 메서드를 실행해 보라. 마지막으로 터미널에서 `java -version`·`javac -version`이 정상 출력되는지도 확인하라.

!!! example "실습 순서"

    1. **프로젝트 생성** — IntelliJ의 *New Project*로 아무 작업 디렉터리(예: `~/hello-check`)에 새 프로젝트를 만듭니다.
    2. **파일 생성** — 프로젝트의 `src` 디렉터리에 `HelloCheck.java`를 만들고 아래 뼈대를 그대로 입력합니다.

        ```java
        public class HelloCheck {
            public static void main(String[] args) {
                // 1) 아무 문장이나 출력해 콘솔 출력이 찍히는지 확인한다
            }
        }
        ```

    3. **실행** — IDE 실행 버튼(▶)으로 실행해 콘솔 출력을 확인합니다.
    4. **마무리 확인** — 터미널에서 `java -version`·`javac -version`이 정상 출력되는지 확인합니다.

### 정리
개발 환경과 계정 준비는 단순한 사전 작업이 아니라, 이후 학습과 협업 흐름을 결정하는 기반입니다. 한 번만 정리해두면 다음 문서들을 훨씬 적은 마찰로 따라갈 수 있습니다.

### 한 줄 정리
학습 시작 전에는 **계정, JDK, IDE, 협업 도구를 먼저 맞춰서 실습 흐름이 끊기지 않게 만드는 것**이 중요합니다.

## 1.1 Java 소개와 개발 환경

**🎯 목표**: Java가 JVM 위에서 도는 원리와 "한 번 작성, 어디서나 실행"의 의미를 이해한다.

#### 개요

이 문서는 Java가 어떤 언어인지 간단히 소개하고, 학습을 시작하기 위한 최소 개발 환경을 정리한 문서입니다. 초중급 Java 개발자가 실습에 바로 들어가기 전에 꼭 맞춰야 할 기준만 담았습니다.

#### 왜 중요한가

Java는 문법만 익힌다고 끝나는 언어가 아닙니다. JDK, IDE, 실행 방식까지 함께 이해해야 예제 코드가 왜 그렇게 동작하는지 자연스럽게 연결됩니다.

#### 1. Java란 무엇인가

Java는 객체지향 프로그래밍 언어이며, JVM 위에서 실행된다는 점이 큰 특징입니다.

##### Java의 핵심 특징

- 플랫폼 독립성
- 객체지향 구조
- 풍부한 표준 라이브러리
- 멀티스레드 지원

즉, 운영체제가 달라도 JVM만 맞으면 같은 프로그램을 실행할 수 있습니다.

#### 2. JDK와 JRE의 차이

##### JDK

개발자가 코드를 작성하고 컴파일하고 실행하기 위한 도구 모음입니다.

##### JRE

작성된 프로그램을 실행하기 위한 환경입니다.

Java 11부터 Oracle·OpenJDK는 JRE를 따로 배포하지 않습니다. 실행에 필요한 런타임은 JDK 안에 들어 있으므로, 학습과 개발에는 JDK를 설치하면 됩니다(일부 배포판이 런타임 전용 패키지를 따로 제공하지만 개발에는 쓸 수 없습니다).

#### 3. JDK 설치

현재 학습 흐름에서는 JDK 21 기준으로 맞추는 편이 가장 안정적입니다.

##### 확인 방법

```bash
java -version
javac -version
```

두 명령이 모두 정상 출력되어야 개발 환경이 제대로 준비된 것입니다.

#### 4. IDE 선택

##### IntelliJ IDEA

Java와 Spring 학습에 가장 무난한 선택입니다.

##### VS Code

가볍게 편집하거나 간단한 실습을 할 때 유용합니다.

핵심은 도구를 많이 설치하는 것이 아니라, 하나의 IDE로 컴파일과 실행을 안정적으로 반복할 수 있게 만드는 것입니다.

#### 5. 첫 Java 프로그램

가장 단순한 출발점은 콘솔에 한 줄을 출력하는 프로그램입니다. 아직 프로젝트를 만들기 전 단계이므로, 아무 작업 디렉터리(예: `~/hello-first`)에 **파일 하나**만 만들어 시작합니다. package 선언도 아직 필요 없습니다(프로젝트 구조로 옮기는 것은 1.2에서 다룹니다).

**파일**: HelloJava.java

```java
public class HelloJava {
    public static void main(String[] args) {
        System.out.println("Hello world!");
    }
}
```

파일이 있는 디렉터리에서 컴파일하고 실행합니다.

```bash
javac HelloJava.java
java HelloJava
```

```text
예상 결과
Hello world!
```

##### 여기서 먼저 볼 것

- 클래스 이름과 파일 이름이 같아야 합니다.
- `main` 메서드는 프로그램의 시작점입니다.
- `System.out.println`은 콘솔 출력입니다.
- 중요한 것은 문장을 외우는 것이 아니라, **작성 -> 컴파일 -> 실행 -> 출력 확인** 흐름을 직접 한 번 닫아보는 것입니다.

#### 6. 실행 흐름 이해하기

1. `.java` 파일 작성
1. `javac`로 컴파일
1. `.class` 파일 생성
1. `java` 명령으로 JVM에서 실행

이 흐름을 이해하면 IDE가 내부에서 해주는 일도 더 잘 보입니다.

##### 자주 나는 에러

| 에러 | 원인 확인 |
|------|----------|
| `class HelloJava is public, should be declared in a file named HelloJava.java` | 클래스명과 파일명이 다름 — 파일명을 `HelloJava.java`로 맞춤 |
| `javac: command not found` (Windows: `'javac'은(는) ... 인식할 수 없습니다`) | JDK 미설치 또는 PATH 미설정 — `javac -version`으로 확인 |
| `Error: Could not find or load main class HelloJava` | `.class`가 없는 디렉터리에서 실행했거나 `java HelloJava.class`처럼 확장자를 붙임 |

#### 자주 하는 실수

- 런타임 전용 패키지(JRE)만 설치하고 JDK를 설치하지 않는 것
- `JAVA_HOME` 또는 PATH 확인을 생략하는 것
- 클래스 이름과 파일 이름을 다르게 두는 것
- IDE에서만 실행하고 실제 명령행 실행은 확인하지 않는 것

### ✏️ Java 소개와 개발 환경 직접 해보기

Hello World를 `javac`로 컴파일하고 `java`로 실행한 뒤, 생성된 `.class` 파일을 확인하라.

!!! example "실습 순서"

    1. **파일 준비** — 위 5번에서 만든 `~/hello-first` 디렉터리의 `HelloJava.java`를 그대로 사용합니다.
    2. **컴파일·실행** — 파일이 있는 디렉터리에서 위 실행 명령(`javac HelloJava.java` → `java HelloJava`)을 재사용합니다.
    3. **확인** — 같은 디렉터리에서 `ls`(Windows는 `dir`)로 `HelloJava.class` 생성을 확인합니다.

#### 정리

Java 학습 초반에는 언어 소개보다 실행 가능한 환경을 먼저 만드는 것이 중요합니다. `java -version`, `javac -version`, Hello World 실행까지 확인되면 다음 단계 문서를 안정적으로 따라갈 수 있습니다.

#### 한 줄 정리

Java 입문의 핵심은 **언어 특징을 아는 것보다, JDK 설치와 첫 실행 흐름을 직접 확인하는 것**입니다.

## 1.2 첫 프로젝트 만들기 (Maven·Gradle)

**🎯 목표**: 단일 파일 실행에서 벗어나, **빌드 도구로 표준 구조의 프로젝트를 생성·빌드·실행**하고 git으로 버전관리를 시작한다.

#### 개요

1.1의 `javac HelloJava.java` 한 줄은 파일 하나짜리입니다. 하지만 실제 프로젝트는 **여러 소스·테스트·외부 라이브러리**를 다뤄야 하고, 그걸 사람이 손으로 관리할 수 없습니다. 그래서 **빌드 도구**(Maven 또는 Gradle)가 표준 구조·의존성·빌드·실행을 대신 관리합니다. 이 스터디는 Spring 단계에서 **Maven**을 쓰지만, 현업에서 **Gradle**도 널리 쓰이므로 둘 다 익혀 둡니다.

> IDE(IntelliJ)의 *New Project*로도 같은 프로젝트를 만들 수 있습니다. 하지만 **구조를 이해하려면 먼저 명령으로 한 번** 만들어 보는 편이 낫습니다. 아래는 CLI 기준입니다.

> **Mac·Linux ↔ Windows** — 명령은 대부분 공통이고, 세 가지만 다릅니다:
>
> | | Mac · Linux | Windows |
> |---|---|---|
> | 래퍼 실행 | `./gradlew` · `./mvnw` | `gradlew` · `mvnw` (PowerShell은 `.\gradlew`) |
> | 여러 줄 명령 | 줄 끝 `\` 로 이어쓰기 | `\` 안 됨 → **한 줄로** 붙여 실행 (PowerShell은 백틱 `` ` ``) |
> | 파일 만들기 | `cat > 파일 << 'EOF'` 가능 | 안 됨 → **편집기/IDE로** 파일 생성 |
>
> 아래 예시는 한 줄 명령으로 적어 두 OS에서 모두 동작합니다. (`mvn`·`java`·`git`·`mkdir`·`cd`는 양쪽 공통) 표의 래퍼(`gradlew`·`mvnw`)는 빌드 도구를 프로젝트에 동봉해 실행하는 스크립트입니다 — 아래 3번 표준 구조에서 다시 봅니다.

#### 1. 왜 빌드 도구인가

| 손으로 하면 | 빌드 도구가 해주는 것 |
|------------|---------------------|
| 라이브러리 jar를 직접 내려받아 classpath에 추가 | 좌표(`group:artifact:version`) 한 줄로 자동 다운로드 |
| `javac` 여러 파일 일일이 컴파일 | 표준 명령 하나로 컴파일·테스트·패키징 |
| 프로젝트마다 구조가 제각각 | `src/main/java`·`src/test/java` 표준 구조 |

#### 2. 프로젝트 생성

**Maven** — 아키타입(archetype, 프로젝트 뼈대를 찍어내는 Maven의 템플릿) 중 quickstart로 생성 (한 줄):

```bash
mvn archetype:generate -DgroupId=dev.wonslab -DartifactId=hello-java -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.5 -DinteractiveMode=false
cd hello-java
```

**생성 직후, Maven의 빌드 설정 파일인 pom.xml의 컴파일 버전이 21인지 확인합니다.** 아키타입이 정한 기본 컴파일 버전이 21보다 낮으면 이 교재의 뒤쪽 예제가 컴파일되지 않습니다. 이 프로젝트는 2~5장·9장에서 그대로 이어 쓰고 5.9-1·9.2에서 record(Java 16+) 문법을 쓰므로 21 지정이 필수입니다. **편집기/IDE로** `pom.xml`의 `<properties>` 안 컴파일 버전 값을 21로 맞춥니다(JDK 9+ 권장 방식인 `maven.compiler.release` 한 줄):

```xml
<properties>
  <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  <maven.compiler.release>21</maven.compiler.release>
</properties>
```

> 예전 quickstart 1.4로 만든 pom.xml은 `maven.compiler.source/target`이 1.7로 고정돼 있어 `Source option 7 is no longer supported` 오류가 납니다. 이 경우 두 줄을 지우고 위 `release` 한 줄로 바꿉니다.

**Gradle** — `gradle init` 로 생성 (프롬프트가 뜨면 기본값 Enter):

```bash
mkdir hello-java
cd hello-java
gradle init --type java-application --dsl groovy --test-framework junit-jupiter --package dev.wonslab --project-name hello-java --java-version 21
```

> `--java-version 21`을 주지 않으면 대화형 프롬프트에서 Java 버전을 묻습니다. 그때 21을 입력합니다.

#### 3. 표준 프로젝트 구조

두 도구 모두 `src/main/java`·`src/test/java` 표준 레이아웃을 만듭니다. 다만 `gradle init`은 소스를 루트가 아니라 **`app/` 하위 프로젝트** 안에 둡니다.

```text
hello-java/                      ← Maven
├── pom.xml                      ← Maven 설정
└── src/
    ├── main/java/dev/wonslab/App.java     ← 실제 코드
    └── test/java/dev/wonslab/AppTest.java ← 테스트

hello-java/                      ← Gradle (gradle init)
├── settings.gradle              ← 하위 프로젝트 목록 (app 포함)
├── gradle/libs.versions.toml    ← 의존성 버전 목록 (version catalog)
├── gradlew                      ← 래퍼 스크립트 (버전 고정용)
└── app/
    ├── build.gradle             ← Gradle 빌드 설정
    └── src/
        ├── main/java/dev/wonslab/App.java
        └── test/java/dev/wonslab/AppTest.java
```

> Maven quickstart 아키타입은 래퍼(`mvnw`)를 **만들지 않습니다** — Maven 쪽은 시스템 `mvn` 명령을 그대로 씁니다. (6장 Spring Initializr 프로젝트에는 `mvnw`가 포함됩니다.)

- `src/main/java` = 프로덕션 코드, `src/test/java` = 테스트 코드. 이 분리가 표준입니다.
- 패키지 `dev.wonslab` = 디렉터리 경로와 일치해야 합니다 (2장에서 자세히).

#### 4. 빌드 → 실행 사이클

**Maven**:

```bash
mvn compile                                   # 컴파일 → target/classes (2번의 타깃 21 수정을 안 했다면 여기서 실패)
mvn test                                      # 테스트 실행
mvn package                                   # jar → target/*.jar (Main-Class 지정이 없어 java -jar로는 실행 안 됨)
java -cp target/classes dev.wonslab.App       # 직접 실행
```

**Gradle**:

```bash
./gradlew build          # 컴파일 + 테스트 + jar 한 번에 (산출물은 app/build/ 아래)
./gradlew run            # 실행 (application 플러그인의 mainClass)
```

> 처음엔 `run`/`java -cp`로 콘솔에 "Hello" 한 줄이 찍히는 것만 확인하면 됩니다. 중요한 건 **"소스 → 빌드 → 실행" 사이클을 도구로 한 바퀴 실행해 보는 것**입니다.

#### 5. 의존성 추가 (예: Guava)

외부 라이브러리는 빌드 파일에 좌표 한 줄만 적으면 자동으로 받아집니다. 예시로 쓰는 Guava는 Google이 만든 자바 유틸리티 라이브러리입니다.

**Maven** — `pom.xml` 의 `<dependencies>` 안:

```xml
<dependency>
  <groupId>com.google.guava</groupId>
  <artifactId>guava</artifactId>
  <version>33.8.0-jre</version>
</dependency>
```

**Gradle** — `gradle init`으로 만든 프로젝트에는 Guava가 이미 들어 있습니다. `gradle/libs.versions.toml`에 버전이, `app/build.gradle`의 `dependencies`에 아래 한 줄이 있습니다:

```groovy
implementation libs.guava
```

버전 목록 없이 직접 적는다면 `app/build.gradle`의 `dependencies` 안에 좌표를 씁니다:

```groovy
implementation 'com.google.guava:guava:33.8.0-jre'
```

> Guava 같은 범용 라이브러리를 언제 쓰고 언제 표준 API로 충분한지는 [[java-appendix-libraries]]에서 정리합니다.

#### 6. git 버전관리 시작

빌드 산출물은 커밋하지 않습니다. 먼저 저장소를 초기화하고:

```bash
git init
```

**편집기/IDE로** 프로젝트 루트에 `.gitignore` 파일을 만들어 아래 내용을 넣습니다 (gitignore 주석은 줄 전체 `#`만 인식하므로 값 옆에 쓰지 않습니다):

```text
# 빌드 산출물 (커밋 안 함)
target/
build/
.gradle/
*.class

# IDE
.idea/
```

그다음 첫 커밋:

```bash
git add .
git commit -m "chore: 첫 Java 프로젝트 셋업"
```

#### 자주 하는 실수

- `target/`·`build/`(빌드 산출물)를 git에 커밋하는 것 → `.gitignore` 필수
- 패키지 디렉터리 경로와 `package` 선언을 다르게 두는 것
- IDE에서만 실행해 보고 `mvn`/`gradlew` 명령 빌드는 실행해 보지 않는 것
- 의존성을 손으로 jar 받아 넣는 것 (빌드 파일에 좌표로 선언해야 함)

### ✏️ 첫 프로젝트 만들기 (Maven·Gradle) 직접 해보기

Maven **또는** Gradle 중 하나로 `hello-java` 프로젝트를 만들고, `App.java`가 콘솔에 문장을 출력하도록 고친 뒤 **빌드→실행**을 명령으로 한 바퀴 돌려라. 그다음 `.gitignore`를 만들고 첫 커밋까지 남겨라.

!!! example "실습 순서"

    1. **파일 열기** — 위 2번으로 생성한 `hello-java` 프로젝트의 `src/main/java/dev/wonslab/App.java` (Gradle은 `app/src/main/java/dev/wonslab/App.java`)
    2. **수정** — `main`이 원하는 문장을 콘솔에 출력하도록 고칩니다.
    3. **재실행** — 위 4번 명령 재사용 — `mvn compile` + `java -cp target/classes dev.wonslab.App` 또는 `./gradlew run`
    4. **마무리** — 위 6번대로 `.gitignore`를 만들고 첫 커밋을 남깁니다.

#### 정리

첫 프로젝트의 핵심은 언어가 아니라 **"빌드 도구가 잡아 주는 표준 구조 위에서 소스를 빌드·실행하는 흐름"**입니다. Maven·Gradle 어느 쪽이든 `생성 → 구조 확인 → 빌드 → 실행 → 의존성 → git` 한 바퀴를 실행해 보면, 이후 Spring 프로젝트(6장)도 같은 골격의 확장임을 알게 됩니다.

1.1의 `HelloJava.java`를 이 구조로 옮긴다면 `src/main/java/dev/wonslab/HelloJava.java`에 두고 첫 줄에 `package dev.wonslab;`을 선언하면 됩니다. 이후 장(2장~)의 실습도 이 프로젝트의 `dev.wonslab.chNN` 패키지에서 이어집니다.

#### 한 줄 정리

단일 파일 실행을 넘어 **빌드 도구로 프로젝트를 만들고 빌드·실행 사이클을 손에 익히는 것**이 진짜 프로젝트의 출발점입니다.

---

> **참고**: Java와 운영체제의 관계, C/C++과의 비교는 [[java-appendix-cs-basics]] 4절에 있습니다.
