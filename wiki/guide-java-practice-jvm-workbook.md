---
title: "실습 — JVM 워크북"
type: synthesis
tags: [java, practice, jvm, memory, gc, workbook]
sources:
  - wiki/java-study-ch11.md
  - java-study/java-study-ch11-부록.md
created: 2026-12-04
updated: 2026-12-04
description: "JVM 기본·메모리 구조·GC 연습문제 20개와 메모리 모니터 프로젝트, 메모리 실전 시나리오 5개를 모은 실습 페이지입니다."
---

# 실습 — JVM 워크북

> [[java-study-ch10]]의 JVM 구성 원리·메모리·GC 내용을 문제와 작은 프로젝트로 굳히는 워크북입니다. 10장을 10.0→10.1→10.2 순서로 읽은 뒤 1절 연습문제부터 풉니다.

## 목차
1. 핵심 연습문제 (20문제)
1. 간단한 메모리 모니터 프로젝트
1. 실전 시나리오 (5문제)

---

## 1. 핵심 연습문제

### JVM 기본 (1-5)
**1. JVM의 주요 역할 3가지는?**
**정답:** 바이트코드 실행, 자동 메모리 관리, 플랫폼 독립성 제공

---
**2. .java 파일과 .class 파일의 차이는?**
**정답:**

- .java: 사람이 작성한 소스 코드
- .class: 컴파일된 바이트코드

---
**3. 다음 출력 순서는?**
```java
class A {
    static { System.out.println("A 로드"); }
}

class Main {
    public static void main(String[] args) {
        System.out.println("1");
        A a = new A();
        System.out.println("2");
    }
}

```
**정답:** `1` → `A 로드` → `2`

---
**4. JVM, JRE, JDK의 차이는?**
**정답:**

- JVM: 실행 환경
- JRE: JVM + 라이브러리
- JDK: JRE + 개발 도구

이 포함 관계는 개념상의 구분입니다. Java 11부터 Oracle·OpenJDK는 JRE를 따로 배포하지 않으므로, 실제로는 JDK를 설치합니다([[java-study-ch01]] 참고).

---
**5. 클래스는 언제 로드되나요?**
**정답:** 처음 사용될 때 (new, static 접근 시)

---

### 메모리 구조 (6-12)
**6. 다음 변수들의 메모리 위치는?**
```java
public class Test {
    static int a = 10;      // ?
    int b = 20;             // ?

    public void method() {
        int c = 30;         // ?
        String s = new String("Hi");  // ?
    }
}

```
**정답:**

- `a`: 클래스 변수 — JVM 명세의 개념상으로는 Method Area에 속한다고 설명합니다. 다만 현재 HotSpot JVM은 static 필드 값을 힙에 있는 그 클래스의 `Class` 객체(클래스 미러) 안에 저장하므로, 실제 위치는 힙입니다.
- `b`: Heap (객체 안)
- `c`: Stack
- `s` 변수: Stack, "Hi" 객체: Heap

---
**7. 힙과 스택의 차이는?**
**정답:**

- 힙: 객체 저장, 크고 느림, GC가 정리
- 스택: 지역변수 저장, 작고 빠름, 자동 정리

---
**8. 다음 중 힙에 저장되는 것은?**
```java
a) int age = 25;
b) String name = new String("Kim");
c) int[] arr = new int[10];

```
**정답:** b, c (객체와 배열)

---
**9. StackOverflowError는 왜 발생하나요?**
**정답:** 무한 재귀 호출로 스택 메모리가 가득 찰 때

---
**10. String Pool 위치는? (Java 7+)**
**정답:** Heap 영역

---
**11. 다음 코드의 출력은?**
```java
String s1 = "Hello";
String s2 = "Hello";
String s3 = new String("Hello");

System.out.println(s1 == s2);
System.out.println(s1 == s3);

```
**정답:** `true`, `false`

---
**12. 메소드 종료 시 지역 변수는?**
**정답:** 자동으로 삭제됨

---

### 가비지 컬렉션 (13-20)
**13. 가비지 컬렉션이란?**
**정답:** 안 쓰는 객체를 자동으로 메모리에서 제거하는 기능

---
**14. 어떤 객체가 가비지가 되나요?**
**정답:** 아무도 참조하지 않는 객체

---
**15. 다음 코드에서 가비지가 되는 시점은?**
```java
String str1 = new String("A");
str1 = new String("B");  // ?

```
**정답:** `new String("B")` 할당 시 "A" 객체가 가비지

---
**16. Young 영역과 Old 영역의 차이는?**
**정답:**

- Young: 새 객체, 자주 GC (빠름)
- Old: 오래된 객체, 가끔 GC (느림)

---
**17. 다음 코드의 문제점은?**
```java
public class Cache {
    private static List<String> data = new ArrayList<>();

    public static void add(String item) {
        data.add(item);
    }
}

```
**정답:** 메모리 누수 (데이터가 계속 쌓임, 제거 안됨)

---
**18. try-with-resources의 장점은?**
**정답:** 리소스를 자동으로 닫아줌 (메모리 누수 방지)

---
**19. 다음 코드를 개선하세요.**
```java
String result = "";
for (int i = 0; i < 1000; i++) {
    result += i;
}

```
**정답:**
```java
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++) {
    sb.append(i);
}
String result = sb.toString();

```

---
**20. System.gc()를 호출하면?**
**정답:** GC를 "요청"만 할 뿐 강제 실행은 안 됨

---

## 2. 메모리 모니터 프로젝트

### 간단한 메모리 모니터

패키지 선언 없는 단일 파일 실습입니다. 아무 디렉터리에나 아래 파일 하나를 만들어 컴파일·실행합니다.

**파일**: MemoryMonitor.java

```java
import java.util.*;

public class MemoryMonitor {

    public static void printMemory() {
        Runtime rt = Runtime.getRuntime();
        long total = rt.totalMemory() / 1024 / 1024;
        long free = rt.freeMemory() / 1024 / 1024;
        long used = total - free;

        System.out.println("=== 메모리 상태 ===");
        System.out.println("전체: " + total + " MB");
        System.out.println("사용: " + used + " MB");
        System.out.println("여유: " + free + " MB");
        System.out.printf("사용률: %.1f%%\n",
            (double)used/total * 100);
    }

    public static void loadTest() {
        List<String> list = new ArrayList<>();

        System.out.println("\n10만 개 객체 생성 중...");
        for (int i = 0; i < 100000; i++) {
            list.add("데이터" + i);
        }

        printMemory();

        System.out.println("\n객체 제거 중...");
        list.clear();
        list = null;
        System.gc();

        try { Thread.sleep(1000); }
        catch (InterruptedException e) {}

        printMemory();
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        while (true) {
            System.out.println("\n1.메모리 확인  2.부하테스트  3.종료");
            System.out.print("선택: ");
            int choice = sc.nextInt();

            if (choice == 1) printMemory();
            else if (choice == 2) loadTest();
            else if (choice == 3) break;
        }

        sc.close();
    }
}

```

### 실행 방법
```bash
javac MemoryMonitor.java
java -Xmx256m MemoryMonitor

```

```text
예상 결과
1.메모리 확인  2.부하테스트  3.종료
선택: 2

10만 개 객체 생성 중...
=== 메모리 상태 ===
전체: 40 MB
사용: 21 MB
여유: 19 MB
사용률: 52.5%

객체 제거 중...
=== 메모리 상태 ===
전체: 40 MB
사용: 4 MB
여유: 36 MB
사용률: 10.0%
```

(수치는 JVM·힙 설정에 따라 다르며, 부하 테스트 후 `System.gc()` 요청으로 사용 메모리가 줄어드는 흐름만 확인하면 됩니다.)

---

## 3. 실전 시나리오

### 시나리오 1: 메모리 누수
**문제:**
```java
public class CachedUserSession {   // 레거시 JSP 블로그 실습의 DTO UserSession과 별개인 캐시 예시
    private static Map<String, User> sessions = new HashMap<>();

    public static void login(String id, User user) {
        sessions.put(id, user);
    }
    // 로그아웃 없음!
}

```

**해결:** 로그아웃 시 참조를 제거해 static 맵이 무한히 자라지 않게 합니다.

```java
public static void logout(String id) {
    sessions.remove(id);
}
```

---

### 시나리오 2: 파일 리소스

파일 스트림을 닫지 않으면 파일 디스크립터가 누적돼 결국 "Too many open files" 오류로 이어집니다.

**문제:**
```java
public void readFile(String path) throws IOException {
    FileInputStream fis = new FileInputStream(path);
    // 읽기...
    // fis.close() 없음!
}
```

**해결:** try-with-resources로 블록을 벗어나면 자동으로 닫히게 합니다 (5장 파일 처리에서 다룬 패턴).

```java
public void readFile(String path) throws IOException {
    try (FileInputStream fis = new FileInputStream(path)) {
        // 읽기...
    }  // 자동으로 close()
}
```

---

### 시나리오 3: 캐시 크기 제한

상한 없는 캐시는 시나리오 1과 같은 구조의 누수입니다 — 넣기만 하고 빼는 규칙이 없기 때문입니다.

**문제:**
```java
private static Map<String, Object> cache = new HashMap<>();

public static void put(String key, Object value) {
    cache.put(key, value);  // 무한 증가
}
```

**해결:** 최대 크기를 정하고, 가득 차면 가장 오래된 항목부터 밀어냅니다.

```java
private static final int MAX_SIZE = 100;
private static Map<String, Object> cache = new LinkedHashMap<>();

public static void put(String key, Object value) {
    if (cache.size() >= MAX_SIZE) {
        String first = cache.keySet().iterator().next();
        cache.remove(first);
    }
    cache.put(key, value);
}
```

---

### 시나리오 4: 문자열 처리

String은 불변이라 `+=` 연결마다 새 객체가 생깁니다. 반복문에서는 임시 객체가 반복 횟수만큼 쌓여 GC 부담이 됩니다.

**문제:**
```java
String result = "";
for (String log : logs) {
    result += log + "\n";  // 매번 새 객체 생성
}
```

**해결:** StringBuilder로 한 버퍼에 이어 붙입니다 (2장 문자열에서 다룬 패턴).

```java
StringBuilder sb = new StringBuilder();
for (String log : logs) {
    sb.append(log).append("\n");
}
String result = sb.toString();
```

---

### 시나리오 5: 컬렉션 초기화

ArrayList는 가득 찰 때마다 내부 배열을 새로 만들어 복사합니다. 최종 크기를 안다면 처음부터 그 크기로 시작하는 편이 낫습니다.

**문제:**
```java
List<String> list = new ArrayList<>();  // 기본 크기 10
for (int i = 0; i < 100000; i++) {
    list.add("data" + i);  // 여러 번 크기 조정
}
```

**해결:**
```java
List<String> list = new ArrayList<>(100000);  // 초기 크기 지정
for (int i = 0; i < 100000; i++) {
    list.add("data" + i);
}
```

---

## 4. 핵심 정리

### 메모리 관리 5대 원칙

1. 필요한 만큼만 할당합니다.
2. 다 쓴 객체를 오래 사는 곳(static 컬렉션·캐시)에 남겨 두지 않습니다. 지역 변수에 `= null`을 넣는 것은 대개 필요 없고, 참조 구조를 이해하는 것이 먼저입니다([[java-study-ch10]] 참고).
3. 리소스는 반드시 닫습니다 (try-with-resources).
4. 문자열 연결은 StringBuilder를 사용합니다.
5. 컬렉션은 초기 크기를 지정합니다.

### 체크리스트

필수:

- [ ] JVM 기본 개념 이해
- [ ] 힙과 스택 차이 이해
- [ ] 가비지 컬렉션 이해
- [ ] 메모리 누수 방지

권장:

- [ ] try-with-resources 사용
- [ ] StringBuilder 사용
- [ ] 컬렉션 초기 크기 지정
- [ ] static 컬렉션 주의

### 다음 단계

- JVM 튜닝 옵션
- 프로파일링 도구 (JDK Flight Recorder + JDK Mission Control — JVisualVM은 JDK 9부터 JDK에 포함되지 않습니다)
- 성능 최적화 기법

## 관련 페이지

- [[java-study-ch10]] — JVM과 성능(이 워크북의 본문)
- [[entity-jvm]] — JVM 개념 정리
- [[java-study-ch11]] — 부록 안내
