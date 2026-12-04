---
title: "실습 — Java Core 연습문제(객체지향·알고리즘·함수형)"
type: synthesis
tags: [java, practice, oop, abstract-class, algorithm, lambda, stream, ch02, ch03]
sources: [java-study-ch02, java-study-ch03, java-study/java-study-ch02-문법과객체.md, java-study/java-study-ch03-컬렉션과함수형.md]
created: 2026-12-04
updated: 2026-12-04
description: "2장 객체지향·제어문 연습문제와 3장 알고리즘·함수형 연습문제를 풀이와 함께 모은 실습 페이지입니다."
---

# 실습 — Java Core 연습문제(객체지향·알고리즘·함수형)

> 이 페이지는 [[java-study-ch02]]와 [[java-study-ch03]] 본문을 읽은 뒤 손으로 풀어 보는 연습문제 모음입니다. 1~4절은 2장(추상 클래스 추가 예제, 객체지향 실전문제, 게임 시나리오, 제어문 예제), 5~7절은 3장(알고리즘 기초와 풀이, 함수형 인터페이스·스트림 연습 문제)에 대응합니다. 각 절은 해당 장의 절을 마친 뒤 바로 풀어도 됩니다.

---

## 1. 추상 클래스 활용 예제 3~10

[[java-study-ch02]] 2.5 추상 클래스 활용 예제의 앞부분(템플릿 메서드 기본형, 예제 1·2)에 이어지는 추가 예제입니다. 실행 방법은 2.5와 같고, `-Dexec.mainClass` 값만 각 Demo 클래스로 바꿉니다.

#### 예제 3: 템플릿 메서드 패턴의 응용

##### 데이터 처리 과정의 추상화

읽기→처리→저장 순서는 고정하고 처리 단계만 CSV·XML별로 갈라지는 구조입니다. [[java-study-ch02]] 2.5 첫머리의 `CsvProcessorDemo`와 같은 템플릿 메서드 패턴을 두 형식으로 확장한 예제입니다.

**파일**: src/main/java/dev/wonslab/ch02/DataProcessorDemo.java

```java
package dev.wonslab.ch02;

abstract class DataProcessor {
    // 템플릿 메서드
    public final void process() {
        readData();
        processData();
        saveData();
    }

    // 공통 구현 메서드
    public void readData() {
        System.out.println("데이터를 읽습니다.");
    }

    // 하위 클래스에서 구현할 추상 메서드
    public abstract void processData();

    // 공통 구현 메서드
    public void saveData() {
        System.out.println("데이터를 저장합니다.");
    }
}

// CSV 데이터 처리 클래스
class CSVDataProcessor extends DataProcessor {
    @Override
    public void processData() {
        System.out.println("CSV 데이터를 처리합니다.");
    }
}

// XML 데이터 처리 클래스
class XMLDataProcessor extends DataProcessor {
    @Override
    public void processData() {
        System.out.println("XML 데이터를 처리합니다.");
    }
}

// 사용 예시
public class DataProcessorDemo {
    public static void main(String[] args) {
        DataProcessor csvProcessor = new CSVDataProcessor();
        csvProcessor.process();
        /*
        출력:
        데이터를 읽습니다.
        CSV 데이터를 처리합니다.
        데이터를 저장합니다.
        */

        DataProcessor xmlProcessor = new XMLDataProcessor();
        xmlProcessor.process();
        /*
        출력:
        데이터를 읽습니다.
        XML 데이터를 처리합니다.
        데이터를 저장합니다.
        */
    }
}

```

**설명:** 

`DataProcessor` 추상 클래스는 데이터 처리 흐름을 정의하는 템플릿 메서드 `process()`를 제공. 세부적인 데이터 처리 부분은 하위 클래스에서 구현.

---

#### 예제 4: 게임 캐릭터의 능력 정의

##### 추상 클래스와 인터페이스의 조합

모든 캐릭터가 공유하는 동작은 추상 클래스로, 마법사만 가지는 능력은 인터페이스로 나누는 조합입니다. 상속 계층 하나로 다 담지 않고 역할별 계약을 분리하는 감각을 봅니다.

**파일**: src/main/java/dev/wonslab/ch02/GameCharacterDemo.java

```java
package dev.wonslab.ch02;

// 추상 클래스
abstract class Character {
    protected String name;

    public Character(String name) {
        this.name = name;
    }

    // 추상 메서드
    public abstract void attack();

    // 공통 메서드
    public void move() {
        System.out.println(name + "이(가) 이동합니다.");
    }
}

// 인터페이스
interface Magic {
    void castSpell();
}

// 전사 클래스
class Warrior extends Character {
    public Warrior(String name) {
        super(name);
    }

    @Override
    public void attack() {
        System.out.println(name + "이(가) 검으로 공격합니다.");
    }
}

// 마법사 클래스
class Wizard extends Character implements Magic {
    public Wizard(String name) {
        super(name);
    }

    @Override
    public void attack() {
        System.out.println(name + "이(가) 지팡이로 공격합니다.");
    }

    @Override
    public void castSpell() {
        System.out.println(name + "이(가) 마법을 시전합니다.");
    }
}

// 사용 예시
public class GameCharacterDemo {
    public static void main(String[] args) {
        Character warrior = new Warrior("아서");
        warrior.move();
        warrior.attack();

        Wizard wizard = new Wizard("메르린");
        wizard.move();
        wizard.attack();
        wizard.castSpell();
    }
}

```

**설명:** `Character` 추상 클래스는 게임 캐릭터의 기본 동작을 정의하고, `Magic` 인터페이스는 마법사만의 능력을 정의. `Warrior`와 `Wizard` 클래스는 각각 이를 구현하여 캐릭터의 특성을 나타냄.

> **이름 가림 주의** — 직접 만든 `Character` 클래스는 같은 패키지(`dev.wonslab.ch02`) 안에서 표준 클래스 `java.lang.Character`를 가립니다. 이 패키지의 다른 파일에서 `Character.isDigit(c)`처럼 표준 메서드를 부르면 컴파일 오류가 나므로, 그때는 `java.lang.Character.isDigit(c)`로 전체 이름을 쓰거나 클래스 이름을 `GameCharacter`처럼 바꿉니다.

---

#### 예제 5: 가전 제품의 전원 관리

##### 추상 클래스의 기본 구현 제공

전원 켜기·끄기 같은 공통 동작은 추상 클래스가 완성된 구현으로 제공하고, 제품별 기능만 추상 메서드로 남기는 구조입니다. 전원이 꺼진 상태의 분기까지 함께 봅니다.

**파일**: src/main/java/dev/wonslab/ch02/ApplianceDemo.java

```java
package dev.wonslab.ch02;

abstract class Appliance {
    protected boolean isOn = false;

    // 전원 켜기
    public void turnOn() {
        isOn = true;
        System.out.println(getClass().getSimpleName() + " 전원이 켜졌습니다.");
    }

    // 전원 끄기
    public void turnOff() {
        isOn = false;
        System.out.println(getClass().getSimpleName() + " 전원이 꺼졌습니다.");
    }

    // 추상 메서드: 기능 수행
    public abstract void performFunction();
}

// 냉장고 클래스
class Refrigerator extends Appliance {
    @Override
    public void performFunction() {
        if(isOn) {
            System.out.println("냉장고가 냉각을 시작합니다.");
        } else {
            System.out.println("냉장고 전원이 꺼져 있습니다.");
        }
    }
}

// 세탁기 클래스
class WashingMachine extends Appliance {
    @Override
    public void performFunction() {
        if(isOn) {
            System.out.println("세탁기가 세탁을 시작합니다.");
        } else {
            System.out.println("세탁기 전원이 꺼져 있습니다.");
        }
    }
}

// 사용 예시
public class ApplianceDemo {
    public static void main(String[] args) {
        Appliance fridge = new Refrigerator();
        fridge.turnOn();
        fridge.performFunction();

        Appliance washer = new WashingMachine();
        washer.performFunction();
        washer.turnOn();
        washer.performFunction();
    }
}

```

**설명:** `Appliance` 추상 클래스는 가전 제품의 공통 동작(전원 관리)을 구현하고, 구체적인 기능은 추상 메서드 `performFunction()`을 통해 하위 클래스에서 정의.

---

#### 예제 6: 온라인 주문 처리 시스템

##### 추상 클래스의 부분 구현 활용

주문 흐름 가운데 결제 방법은 반드시 자식이 정하고, 선물 포장 여부는 필요한 자식만 재정의하는 구조입니다. 기본값을 돌려주다가 선택적으로 바꾸는 후크(hook) 메서드가 처음 등장하는 예제입니다.

**파일**: src/main/java/dev/wonslab/ch02/OrderProcessorDemo.java

```java
package dev.wonslab.ch02;

abstract class OrderProcessor {
    // 주문 처리 전체 흐름
    public void processOrder() {
        selectItem();
        makePayment();
        if(isGift()) {
            wrapGift();
        }
        shipItem();
    }

    // 공통 구현 메서드
    public void selectItem() {
        System.out.println("상품을 선택했습니다.");
    }

    // 추상 메서드
    public abstract void makePayment();

    // 후크 메서드 (필요에 따라 오버라이드)
    public boolean isGift() {
        return false;
    }

    // 공통 구현 메서드
    public void wrapGift() {
        System.out.println("선물 포장을 합니다.");
    }

    // 공통 구현 메서드
    public void shipItem() {
        System.out.println("상품을 배송합니다.");
    }
}

// 신용카드 결제 클래스
class CreditCardOrder extends OrderProcessor {
    @Override
    public void makePayment() {
        System.out.println("신용카드로 결제합니다.");
    }
}

// 페이팔 결제 클래스
class PayPalOrder extends OrderProcessor {
    @Override
    public void makePayment() {
        System.out.println("PayPal로 결제합니다.");
    }

    @Override
    public boolean isGift() {
        return true;
    }
}

// 사용 예시
public class OrderProcessorDemo {
    public static void main(String[] args) {
        OrderProcessor order1 = new CreditCardOrder();
        order1.processOrder();
        /*
        출력:
        상품을 선택했습니다.
        신용카드로 결제합니다.
        상품을 배송합니다.
        */

        OrderProcessor order2 = new PayPalOrder();
        order2.processOrder();
        /*
        출력:
        상품을 선택했습니다.
        PayPal로 결제합니다.
        선물 포장을 합니다.
        상품을 배송합니다.
        */
    }
}

```

**설명:** `OrderProcessor` 추상 클래스는 주문 처리의 전체 흐름을 정의하며, 결제 방법과 선물 포장 여부는 하위 클래스에서 결정.

---

#### 예제 7: 교육 과정 관리

##### 추상 클래스에서 공통 동작과 추상화된 동작 정의

수강 흐름 다섯 단계 중 시험 방식 하나만 온라인·오프라인별로 달라지는 구조입니다. 고정 단계가 많고 가변 지점이 하나뿐일 때 템플릿이 얼마나 단순해지는지 봅니다.

**파일**: src/main/java/dev/wonslab/ch02/CourseDemo.java

```java
package dev.wonslab.ch02;

abstract class Course {
    public void takeCourse() {
        enroll();
        attendLectures();
        submitAssignments();
        takeExams();
        getCertificate();
    }

    // 공통 구현 메서드
    public void enroll() {
        System.out.println("과정에 등록했습니다.");
    }

    public void attendLectures() {
        System.out.println("강의를 듣습니다.");
    }

    public void submitAssignments() {
        System.out.println("과제를 제출합니다.");
    }

    // 추상 메서드
    public abstract void takeExams();

    // 공통 구현 메서드
    public void getCertificate() {
        System.out.println("수료증을 받습니다.");
    }
}

// 온라인 과정 클래스
class OnlineCourse extends Course {
    @Override
    public void takeExams() {
        System.out.println("온라인 시험을 봅니다.");
    }
}

// 오프라인 과정 클래스
class OfflineCourse extends Course {
    @Override
    public void takeExams() {
        System.out.println("오프라인 시험을 봅니다.");
    }
}

// 사용 예시
public class CourseDemo {
    public static void main(String[] args) {
        Course onlineCourse = new OnlineCourse();
        onlineCourse.takeCourse();
        /*
        출력:
        과정에 등록했습니다.
        강의를 듣습니다.
        과제를 제출합니다.
        온라인 시험을 봅니다.
        수료증을 받습니다.
        */

        Course offlineCourse = new OfflineCourse();
        offlineCourse.takeCourse();
        /*
        출력:
        과정에 등록했습니다.
        강의를 듣습니다.
        과제를 제출합니다.
        오프라인 시험을 봅니다.
        수료증을 받습니다.
        */
    }
}

```

**설명:** `Course` 추상 클래스는 교육 과정의 일반적인 흐름을 정의하고, 시험 방식은 추상 메서드로 선언하여 하위 클래스에서 구체화.

---

#### 예제 8: 파일 시스템 구성

##### 추상 클래스와 재귀적 구조 표현

파일과 디렉터리를 같은 부모 타입으로 묶어, 중첩된 트리 구조를 재귀 호출 한 번으로 출력하는 예제입니다. 디렉터리가 자기 안의 구성 요소에게 같은 `display`를 위임하는 지점이 핵심입니다.

**파일**: src/main/java/dev/wonslab/ch02/FileSystemDemo.java

```java
package dev.wonslab.ch02;

import java.util.ArrayList;
import java.util.List;

abstract class FileSystemComponent {
    protected String name;

    public FileSystemComponent(String name) {
        this.name = name;
    }

    // 추상 메서드
    public abstract void display(String indent);
}

// 파일 클래스
class File extends FileSystemComponent {
    public File(String name) {
        super(name);
    }

    @Override
    public void display(String indent) {
        System.out.println(indent + "파일: " + name);
    }
}

// 디렉토리 클래스
class Directory extends FileSystemComponent {
    private List<FileSystemComponent> components = new ArrayList<>();

    public Directory(String name) {
        super(name);
    }

    public void addComponent(FileSystemComponent component) {
        components.add(component);
    }

    @Override
    public void display(String indent) {
        System.out.println(indent + "디렉토리: " + name);
        for(FileSystemComponent component : components) {
            component.display(indent + "    ");
        }
    }
}

// 사용 예시
public class FileSystemDemo {
    public static void main(String[] args) {
        Directory root = new Directory("루트");
        File file1 = new File("파일1.txt");
        File file2 = new File("파일2.txt");

        Directory subDir = new Directory("서브디렉토리");
        File file3 = new File("파일3.txt");

        root.addComponent(file1);
        root.addComponent(file2);
        root.addComponent(subDir);

        subDir.addComponent(file3);

        root.display("");
        /*
        출력:
        디렉토리: 루트
            파일: 파일1.txt
            파일: 파일2.txt
            디렉토리: 서브디렉토리
                파일: 파일3.txt
        */
    }
}

```

**설명:** `FileSystemComponent` 추상 클래스는 파일과 디렉터리의 공통 동작을 정의하며, 재귀적인 구조를 표현하기 위해 디렉터리 내에 구성 요소를 추가. import 문은 한 파일 규칙에 맞게 맨 위로 올렸습니다.

---

#### 예제 9: 메시지 전송 시스템

##### 추상 클래스의 계층 구조 확장

이메일·SMS처럼 전송 수단이 달라도 보낸 사람·받는 사람 구조는 같은 상황입니다. 공통 필드는 부모가 들고, 전송 방식만 자식이 구현합니다.

**파일**: src/main/java/dev/wonslab/ch02/MessageSenderDemo.java

```java
package dev.wonslab.ch02;

abstract class MessageSender {
    protected String sender;
    protected String receiver;

    public MessageSender(String sender, String receiver) {
        this.sender = sender;
        this.receiver = receiver;
    }

    // 추상 메서드
    public abstract void sendMessage(String message);
}

// 이메일 전송 클래스
class EmailSender extends MessageSender {
    public EmailSender(String sender, String receiver) {
        super(sender, receiver);
    }

    @Override
    public void sendMessage(String message) {
        System.out.println("이메일 전송");
        System.out.println("보낸 사람: " + sender);
        System.out.println("받는 사람: " + receiver);
        System.out.println("메시지: " + message);
    }
}

// SMS 전송 클래스
class SMSSender extends MessageSender {
    public SMSSender(String sender, String receiver) {
        super(sender, receiver);
    }

    @Override
    public void sendMessage(String message) {
        System.out.println("SMS 전송");
        System.out.println("보낸 사람: " + sender);
        System.out.println("받는 사람: " + receiver);
        System.out.println("메시지: " + message);
    }
}

// 사용 예시
public class MessageSenderDemo {
    public static void main(String[] args) {
        MessageSender email = new EmailSender("admin@example.com", "user@example.com");
        email.sendMessage("안녕하세요, 이메일입니다.");

        MessageSender sms = new SMSSender("010-1234-5678", "010-8765-4321");
        sms.sendMessage("안녕하세요, SMS입니다.");
    }
}

```

**설명:** `MessageSender` 추상 클래스는 메시지 전송의 공통 인터페이스를 정의하고, `EmailSender`와 `SMSSender` 클래스는 각각 이메일과 SMS 전송 방법을 구현.

---

#### 예제 10: 추상 클래스의 다중 수준 상속

##### 추상 클래스의 계층적 설계

추상 클래스가 추상 클래스를 상속하며 계약을 단계적으로 넓히고, 맨 아래 구체 클래스가 전부 구현하는 구조입니다. 중간 계층을 언제 추상으로 남길지 감을 잡는 예제입니다.

**파일**: src/main/java/dev/wonslab/ch02/MultiLevelInheritanceDemo.java

```java
package dev.wonslab.ch02;

// 최상위 추상 클래스
abstract class Transport {
    public abstract void move();
}

// 중간 추상 클래스
abstract class AirTransport extends Transport {
    public abstract void fly();
}

// 구체 클래스
class Airplane extends AirTransport {
    @Override
    public void move() {
        System.out.println("비행기가 활주로를 이동합니다.");
    }

    @Override
    public void fly() {
        System.out.println("비행기가 하늘을 납니다.");
    }
}

// 사용 예시
public class MultiLevelInheritanceDemo {
    public static void main(String[] args) {
        Airplane airplane = new Airplane();
        airplane.move();
        airplane.fly();
    }
}

```

**설명:** `Transport` 추상 클래스를 상속한 `AirTransport` 추상 클래스는 추가적인 추상 메서드를 정의하며, `Airplane` 클래스는 이를 모두 구현. ([[java-study-ch02]] 2.4 상속 절의 `Vehicle`과 겹치지 않게 이름을 바꿔 두었습니다.)

---

## 2. 객체지향 실전문제

**🎯 목표**: 앞에서 배운 객체지향을 요구사항 분해에 직접 적용한다.

### 개요
이 문서는 `객체지향 프로그래밍` 장을 읽은 뒤 바로 이어서 푸는 실전문제입니다. 클래스와 객체, 생성자, 캡슐화, 상속, 다형성, 추상화, 인터페이스, 예외 처리까지 Java 학습의 기초 주제를 다시 확인하는 데 목적이 있습니다.

### 어떻게 활용하면 좋은가
- 각 문제를 먼저 스스로 풀어봅니다.
- 코드만 작성하지 말고, 왜 그런 구조를 선택했는지 설명해봅니다.
- 정답 예시는 한 가지 구현 방식일 뿐이며, 더 나은 이름이나 구조가 가능한지 비교해봅니다.

### 문제 구성

#### 1. 객체 모델링과 OOP 개념 정리
- 현실 세계의 대상을 클래스로 옮기는 문제
- 캡슐화, 상속, 다형성, 추상화의 의미를 설명하는 문제

#### 2. 클래스와 객체
- 필드와 메서드를 정의하고 객체를 생성하는 문제
- 여러 객체를 만들어 공통 구조를 확인하는 문제

#### 3. 생성자
- 기본 생성자와 매개변수 생성자를 비교하는 문제
- `this`를 활용해 상태를 초기화하는 문제

#### 4. 캡슐화
- `private` 필드와 getter, setter의 역할을 확인하는 문제
- 잘못된 입력을 방어하는 검증 로직을 추가하는 문제

#### 5. 상속과 다형성
- 부모 클래스와 자식 클래스의 공통점과 차이를 설계하는 문제
- 메서드 오버라이딩과 다형적 호출을 확인하는 문제

#### 6. 추상화와 인터페이스
- 추상 클래스와 인터페이스의 역할 차이를 구분하는 문제
- 구현체가 공통 계약을 어떻게 따르는지 확인하는 문제

#### 7. 예외 처리
- 실행 중 발생 가능한 오류를 다루는 문제
- `try-catch-finally`의 흐름을 이해하는 문제

### 예시 문제

#### 문제 1. Wallet 클래스를 캡슐화 방식으로 수정하기

상태를 외부에서 직접 바꿀 수 있던 지갑 클래스를, 객체 스스로 입출금 규칙을 지키는 형태로 고치는 문제입니다. 아래는 수정을 마친 정답 예시입니다(참고 코드).

```java
class Wallet {
    private int balance;

    public void deposit(int amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("입금 금액은 0보다 커야 합니다.");
        }
        balance += amount;
    }

    public void withdraw(int amount) {
        if (amount <= 0 || amount > balance) {
            throw new IllegalArgumentException("출금 금액이 올바르지 않습니다.");
        }
        balance -= amount;
    }

    public int getBalance() {
        return balance;
    }
}
```
이 문제의 핵심은 상태를 외부에서 직접 바꾸지 못하게 막고, 객체 스스로 자신의 규칙을 지키게 만드는 것입니다.

#### 문제 2. 다형성을 이용한 급여 계산

정규직과 시간제 직원의 급여를 같은 메서드 호출 `calculatePay()`로 계산하도록 설계하는 문제입니다. 아래는 정답 예시입니다(참고 코드).

```java
abstract class Worker {
    abstract int calculatePay();
}

class FullTimeWorker extends Worker {
    private final int monthlySalary;

    FullTimeWorker(int monthlySalary) {
        this.monthlySalary = monthlySalary;
    }

    @Override
    int calculatePay() {
        return monthlySalary;
    }
}

class PartTimeWorker extends Worker {
    private final int hourlyRate;
    private final int hours;

    PartTimeWorker(int hourlyRate, int hours) {
        this.hourlyRate = hourlyRate;
        this.hours = hours;
    }

    @Override
    int calculatePay() {
        return hourlyRate * hours;
    }
}
```
이 문제는 같은 메시지 `calculatePay()`를 서로 다른 객체가 각자의 방식으로 처리한다는 점을 이해하는 데 의미가 있습니다.

### 함께 보면 좋은 추가 문제
- 게임 관련 시나리오(→ 3)는 객체 모델링, 상속, 추상 클래스, 제네릭을 한 번에 묶어 연습하는 확장 문제 모음입니다.

### 풀이 전 체크 포인트
- 클래스가 자신의 상태를 스스로 관리하고 있는가
- 상속이 단순 코드 재사용이 아니라 관계를 표현하고 있는가
- 인터페이스와 추상 클래스를 구분해서 쓰고 있는가
- 예외 처리가 흐름 제어가 아니라 오류 처리라는 점을 이해하고 있는가

### 정리
객체지향 기초 문제는 문법 연습이 아니라 구조 감각을 기르는 훈련에 가깝습니다. 정답을 외우기보다, 왜 이 문제에서 캡슐화나 다형성이 필요한지 설명할 수 있어야 다음 단계 설계 문서를 읽을 때도 흔들리지 않습니다.

### 한 줄 정리
객체지향 기초 문제의 목적은 정답 코드 작성보다, 객체가 어떤 책임을 가져야 하는지 판단하는 눈을 기르는 데 있습니다.

## 3. 게임 관련 시나리오

**🎯 목표**: 캐릭터·아이템·전투를 객체 협력으로 모델링한다. 상속 vs 합성 판단이 핵심.

> 게임에 필요한 요소들에 대해서 고민해 보고 객체화 하는 연습을 통해 객체 활용에 대한 이해를 높입니다.

각 문제 아래의 코드 펜스는 구현을 마쳤을 때 콘솔에 나와야 하는 예상 출력입니다. 정답 코드는 제시하지 않으므로, 출력이 똑같이 나오도록 클래스를 직접 설계합니다. 파일은 `hello-java` 프로젝트에 `dev.wonslab.ch02.game`처럼 별도 하위 패키지를 만들어 두면 [[java-study-ch02]] 2.4·2.5 예제의 `Character`·`Goblin` 같은 클래스와 이름이 겹치지 않습니다.

**문제**: 게임 캐릭터를 나타내는 `Character` 클래스를 작성하세요. 이 클래스는 `name`, `health`, `level` 등의 속성을 가지며, `attack()`과 `defend()` 메서드를 포함합니다. 이 클래스를 기반으로 여러 캐릭터 객체를 생성하고, 각 캐릭터의 행동을 구현하세요
```javascript
용사이(가) 공격합니다!
악당이(가) 방어합니다!
```

**문제**: `Character` 클래스를 상속하는 `Warrior`, `Mage`, `Archer` 클래스를 작성하세요. 각 하위 클래스는 고유한 속성(예: `mana` 또는 `range`)과 메서드(예: `castSpell()`, `shootArrow()`)를 추가합니다.
```javascript
전사이(가) 공격합니다!
전사이(가) 강력한 공격을 합니다! 남은 스태미나: 40
마법사이(가) 공격합니다!
마법사이(가) 마법을 시전합니다! 남은 마나: 80
궁수이(가) 공격합니다!
궁수이(가) 화살을 발사합니다! 남은 화살: 29
```

**문제**: `Enemy` 클래스를 만들고, 이를 상속하는 `Goblin`, `Troll`, `Dragon` 클래스를 작성하세요. 각 클래스에서 `attack()` 메서드를 오버라이딩하여 적들이 서로 다른 공격 방식을 가지도록 하세요.
```javascript
고블린이 단검으로 찌릅니다!
트롤이 몽둥이로 내리칩니다!
드래곤이 불을 뿜습니다!
```

**문제**: 캐릭터의 경험치와 레벨을 관리하는 `Player` 클래스를 작성하세요. `experience`와 `level` 필드는 private으로 설정하고, 공개 메서드 `gainExperience(int amount)`를 통해서만 경험치를 증가시킬 수 있도록 하세요.
```javascript
Jwon이(가) 경험치 1000점을 획득했습니다.
Jwon이(가) 레벨 2로 상승했습니다!
Jwon이(가) 레벨 3로 상승했습니다!
Jwon이(가) 레벨 4로 상승했습니다!
Jwon이(가) 레벨 5로 상승했습니다!
```

**문제**: 추상 클래스 `Item`을 만들고, **`Player` 객체를 매개변수로 받는** 추상 메서드 `use(Player player)`를 정의하세요. 이를 상속하는 `HealthPotion`과 `ManaPotion` 클래스를 작성하고, 각각의 `use(Player player)` 메서드를 구현하여 **플레이어의 체력과 마나를 회복**시키는 로직을 포함하세요.

```javascript
Jwon이(가) 체력을 20 회복했습니다.
Jwon이(가) 마나를 15 회복했습니다.
```

**문제**: 위의 모든 코드를 조합하여 아래 결과를 완성 하세요
```javascript
Jwon이(가) 경험치 1000점을 획득했습니다.
Jwon이(가) 레벨 2로 상승했습니다!
Jwon이(가) 레벨 3로 상승했습니다!
Jwon이(가) 레벨 4로 상승했습니다!
Jwon이(가) 레벨 5로 상승했습니다!
Jwon의 체력이 -30만큼 변경되어 현재 체력: 70
Jwon의 마나가 -20만큼 변경되어 현재 마나: 30
Jwon의 현재 체력: 70
Jwon의 현재 마나: 30
Jwon이(가) 체력을 20 회복했습니다.
Jwon이(가) 마나를 15 회복했습니다.
Jwon의 현재 체력: 70
Jwon의 현재 마나: 30
```

**문제**: `Movable` 인터페이스를 정의하고 `move(int x, int y)` 메서드를 선언하세요. 이 인터페이스를 구현하는 `Player`와 `NPC` 클래스를 작성하여 캐릭터들이 게임 맵에서 이동할 수 있도록 하세요.
```javascript
용사이(가) 위치 (10, 20)로 이동했습니다.
NPC 상인이(가) 위치 (15, 25)로 이동했습니다.
용사이(가) 위치 (30, 40)로 이동했습니다.
NPC 상인이(가) 위치 (35, 45)로 이동했습니다.
```

**문제**: `Weapon` 클래스를 만들고 `attack()` 메서드를 정의하세요. 이 클래스를 상속하는 `Sword`, `Bow`, `Staff` 클래스를 작성하고, 각 무기에서 `attack()` 메서드를 오버라이딩하여 다른 공격 방식을 구현하세요.

```javascript
무기로 공격합니다.
검으로 베기 공격을 합니다!
활로 화살을 발사합니다!
지팡이로 마법 공격을 합니다!

무기 배열을 사용하여 공격합니다:
무기로 공격합니다.
검으로 베기 공격을 합니다!
활로 화살을 발사합니다!
지팡이로 마법 공격을 합니다!

```

**문제**: `Spell` 클래스를 작성하고, 같은 이름의 `cast()` 메서드를 다양한 매개변수로 오버로딩하세요.

```javascript
파이어볼 마법을 시전합니다.
아이스 스피어 마법을 위력 5로 시전합니다.
고블린에게 썬더 스트라이크 마법을 위력 10로 시전합니다.
```

**문제**: 아이템을 저장하는 `Inventory<T>` 제네릭 클래스를 작성하세요. 제네릭 문법은 [[java-study-ch03]] 3.1에서 자세히 다루므로, 아직 배우지 않았다면 3장을 마친 뒤 돌아와 풀어도 됩니다.
```javascript
무기: 전설의 검이(가) 인벤토리에 추가되었습니다.
물약: 체력 회복 물약이(가) 인벤토리에 추가되었습니다.

```

## 4. 제어문: 조건문, 반복문 예제

**🎯 목표**: 제어문을 반복 문제로 손에 익힌다.

열 문제 모두 정답 코드 없이 문제 설명과 출력 예시만 제시합니다. [[java-study-ch02]] 2.1에서 익힌 조건문·반복문만으로 풀 수 있으며, 파일은 ✏️ 직접 해보기와 같은 `dev.wonslab.ch02.practice` 패키지에 자유롭게 만들면 됩니다.

#### 문제 1: 1부터 100까지의 숫자 출력
**문제 설명**: 1부터 100까지의 숫자를 출력하는 프로그램 작성.
**출력 예시**:
```text
1
2
3
...
100

```

---

#### 문제 2: 짝수만 출력하기
**문제 설명**: 1부터 50까지의 숫자 중 짝수만 출력하는 프로그램 작성.
**출력 예시**:
```text
2
4
6
...
50

```

---

#### 문제 3: 숫자의 합 계산하기
**문제 설명**: 1부터 10까지의 숫자를 더한 합계를 출력하는 프로그램 작성.
**출력 예시**:
```text
1부터 10까지의 합: 55

```

---

#### 문제 4: 구구단 출력
**문제 설명**: 사용자가 입력한 숫자의 구구단을 출력하는 프로그램 작성.
**출력 예시**:
```text
사용자가 입력한 숫자가 5인 경우:
5 * 1 = 5
5 * 2 = 10
...
5 * 9 = 45

```

---

#### 문제 5: 홀수의 합 구하기
**문제 설명**: 1부터 100까지의 숫자 중 홀수의 합을 구하는 프로그램 작성.
**출력 예시**:
```text
1부터 100까지 홀수의 합: 2500

```

---

#### 문제 6: 팩토리얼 계산
**문제 설명**: 사용자가 입력한 숫자의 팩토리얼 값을 구하는 프로그램 작성.
**출력 예시**:
```text
사용자가 입력한 숫자가 5인 경우:
5의 팩토리얼 값: 120

```

---

#### 문제 7: 배열 요소 합 계산
**문제 설명**: 정수 배열이 주어졌을 때, 배열의 모든 요소의 합을 구하는 프로그램 작성.
**출력 예시**:
```text
배열의 요소 합: 150 (배열 요소가 {10, 20, 30, 40, 50}일 경우)

```

---

#### 문제 8: 숫자 역순 출력
**문제 설명**: 100부터 1까지 역순으로 숫자를 출력하는 프로그램 작성.
**출력 예시**:
```text
100
99
98
...
1

```

---

#### 문제 9: 최대값 찾기
**문제 설명**: 주어진 정수 배열에서 가장 큰 숫자를 찾는 프로그램 작성.
**출력 예시**:
```text
가장 큰 값: 9 (배열 요소가 {3, 9, 5, 1, 7}일 경우)

```

---

#### 문제 10: 구간 합 구하기
**문제 설명**: 사용자가 입력한 두 숫자 사이의 모든 숫자의 합을 구하는 프로그램 작성.
**출력 예시**:
```text
10부터 20까지의 합: 165 (사용자가 입력한 숫자가 10과 20인 경우)

```

---

## 5. 알고리즘 기초: 시간복잡도와 탐색/정렬

**🎯 목표**: 시간복잡도와 기본 탐색·정렬을 이해한다.

### 알고리즘 기초: 시간복잡도와 탐색/정렬

#### 개요

이 문서는 자료구조를 배운 다음, 알고리즘을 어떤 관점으로 읽어야 하는지 잡아 주는 입문 가이드입니다. 핵심은 어려운 알고리즘을 많이 외우는 것이 아니라, **입력 크기와 데이터 구조에 따라 어떤 선택이 자연스러운지** 판단하는 기준을 만드는 데 있습니다.

#### 왜 중요한가

초중급 Java 학습에서 알고리즘은 코딩 테스트 전용 과목처럼 보이기 쉽습니다. 하지만 실제 서비스 코드에서도 검색, 집계, 정렬, 중복 제거, 우선순위 처리 같은 문제는 계속 나타납니다. 그래서 알고리즘 학습은 문제 풀이 기술보다 **자료구조 선택과 성능 감각**을 기르는 쪽으로 읽는 편이 더 오래 갑니다.

#### 1. 시간복잡도는 무엇을 보나

시간복잡도는 입력 크기 `n`이 커질 때 연산량이 어떻게 증가하는지 표현하는 기준입니다.

- `O(1)`: 크기와 무관하게 거의 일정한 작업
- `O(log n)`: 범위를 절반씩 줄이는 탐색
- `O(n)`: 처음부터 끝까지 한 번 훑는 작업
- `O(n log n)`: 효율적인 정렬 계열
- `O(n^2)`: 이중 반복문이 주가 되는 비교 작업

각 기준을 코드 한 줄에 대응해 보면 다음과 같습니다.

```java
int first = numbers[0];           // O(1)
for (int n : numbers) { }         // O(n)
Arrays.sort(numbers);             // 보통 O(n log n)
```

핵심은 복잡도를 수학 문제처럼 외우는 것이 아니라, **이 코드가 입력이 커질수록 어디서 느려질지** 감을 잡는 것입니다.

#### 2. 선형 검색, 이진 검색, 해시 탐색

같은 검색 문제라도 데이터 상태에 따라 선택이 달라집니다.

##### 선형 검색

정렬되지 않은 목록을 한 번 훑어야 하면 가장 단순합니다.

**파일**: src/main/java/dev/wonslab/ch03/LinearSearchDemo.java

```java
package dev.wonslab.ch03;

public class LinearSearchDemo {
    public static void main(String[] args) {
        int[] data = {5, 3, 8, 4, 2};
        int target = 4;
        int index = -1;
        for (int i = 0; i < data.length; i++) {
            System.out.println("인덱스 " + i + "에서 검사: 값 " + data[i]);
            if (data[i] == target) {
                index = i;
                break;
            }
        }
        System.out.println("결과 인덱스: " + index);
    }
}
```

```bash
mvn compile exec:java -Dexec.mainClass="dev.wonslab.ch03.LinearSearchDemo"
# Gradle 프로젝트: app/build.gradle의 application { mainClass = 'dev.wonslab.ch03.LinearSearchDemo' } 지정 후 ./gradlew run
```

```text
예상 결과
인덱스 0에서 검사: 값 5
인덱스 1에서 검사: 값 3
인덱스 2에서 검사: 값 8
인덱스 3에서 검사: 값 4
결과 인덱스: 3
```

- 장점: 준비 작업이 없습니다.
- 비용: `O(n)`
##### 이진 검색

데이터가 이미 정렬되어 있다면 범위를 절반씩 줄여 빠르게 찾을 수 있습니다.

**파일**: src/main/java/dev/wonslab/ch03/BinarySearchDemo.java

```java
package dev.wonslab.ch03;

public class BinarySearchDemo {
    public static void main(String[] args) {
        int[] data = {2, 3, 5, 7, 11, 13, 17};
        int target = 11;
        int left = 0;
        int right = data.length - 1;
        int result = -1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            System.out.println("중간 인덱스: " + mid + ", 값: " + data[mid]);
            if (data[mid] == target) {
                result = mid;
                break;
            }
            if (data[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        System.out.println("결과 인덱스: " + result);
    }
}
```

실행 명령은 위 `LinearSearchDemo`와 같고, `-Dexec.mainClass` 값만 `dev.wonslab.ch03.BinarySearchDemo`로 바꿉니다.

```text
예상 결과
중간 인덱스: 3, 값: 7
중간 인덱스: 5, 값: 13
중간 인덱스: 4, 값: 11
결과 인덱스: 4
```

- 장점: `O(log n)`
- 전제: 정렬되어 있어야 합니다.
##### 해시 탐색

같은 데이터를 여러 번 찾을 거라면 해시 기반 조회가 더 낫습니다.

```java
Map<Integer, String> users = new HashMap<>();
users.put(1, "Kim");
users.put(2, "Lee");

System.out.println(users.get(2));
```

- 평균 조회: `O(1)`
- 전제: 키로 바로 접근할 수 있어야 합니다.
즉, 검색의 핵심은 "무조건 빠른 알고리즘"이 아니라, **정렬 여부와 반복 조회 여부**를 먼저 보는 것입니다.

#### 3. 정렬은 언제 직접 구현하고 언제 라이브러리를 쓰나

학습 단계에서는 버블, 선택, 삽입, 퀵, 병합 정렬을 보면서 비교와 분할정복 감각을 익히는 것이 중요합니다. 하지만 실무에서는 직접 구현보다 표준 라이브러리의 정렬을 기본값으로 두는 편이 안전합니다.

```java
int[] numbers = {5, 1, 4, 2, 8};
Arrays.sort(numbers);
System.out.println(Arrays.toString(numbers));
```

정렬 계열을 볼 때는 다음 정도만 먼저 잡아 두면 충분합니다.

- 버블/선택/삽입 정렬: 구조 이해용, 대체로 `O(n^2)`
- 퀵/병합 정렬: 더 효율적인 정렬 사고 훈련, 보통 `O(n log n)`
- 실무 기본값: `Arrays.sort`, `Collections.sort`, `Comparator`
#### 4. 복잡도보다 더 중요한 선택 기준

같은 `O(n)`이라도 어떤 자료구조를 쓰느냐에 따라 체감 성능과 코드 구조가 달라집니다. 예를 들어 아래는 반복 조회할 값들을 `HashSet`에 담아 두는 선택입니다.

```java
Set<Integer> lookup = new HashSet<>(List.of(1, 3, 5, 7));
System.out.println(lookup.contains(5));
```

두 배열의 공통 원소를 찾을 때 이중 반복문으로 비교하면 `O(n * m)`이 되지만, 한쪽을 `HashSet`으로 바꾸면 `O(n + m)`에 가까워집니다. 그래서 알고리즘 학습은 결국 자료구조 학습과 같이 가야 합니다.

#### 5. 트리와 그래프는 왜 다시 나오나

알고리즘을 배우다 보면 배열과 리스트를 넘어 트리와 그래프가 등장합니다. 이 둘은 낯설어 보이지만, 결국 **데이터 관계를 어떻게 표현할 것인가**의 문제입니다.

- 트리: 부모-자식으로 내려가는 계층 구조
- 그래프: 순환과 복잡한 연결이 가능한 일반 연결 구조

**참고 코드** (트리 노드의 골격 — 실행 예제는 아닙니다):

```java
class TreeNode {
    int value;
    TreeNode left;
    TreeNode right;

    TreeNode(int value) {
        this.value = value;
    }
}
```

트리는 파일 시스템, 댓글 계층, 카테고리 구조 같은 곳에서 자주 보이고, 그래프는 지도, 추천, 소셜 관계 같은 연결 문제에서 다시 나타납니다.

#### 6. 재귀는 왜 트리와 잘 붙나

재귀는 함수가 자기 자신을 다시 호출하는 방식입니다. 트리처럼 하위 구조가 같은 모양으로 반복될 때 특히 자연스럽습니다.

```java
void preOrder(TreeNode node) {
    if (node == null) {
        return;
    }
    System.out.println(node.value);
    preOrder(node.left);
    preOrder(node.right);
}
```

핵심은 두 가지입니다.

- `base case`: 언제 멈출지
- `recursive case`: 어떤 더 작은 문제로 내려갈지
재귀는 코드가 짧아지기 쉽지만, 호출 깊이가 너무 깊어지면 스택을 많이 사용합니다. 호출이 지나치게 깊어지면 `StackOverflowError`가 나는데, 이 에러는 10장(JVM과 성능)에서 자세히 다룹니다.

#### 7. 동적 프로그래밍은 무엇을 줄이나

재귀 문제를 풀다 보면 같은 하위 문제를 여러 번 계산하는 경우가 많습니다. 동적 프로그래밍은 이 중복 계산을 줄이는 방법입니다.

**파일**: src/main/java/dev/wonslab/ch03/FibonacciDpDemo.java

```java
package dev.wonslab.ch03;

public class FibonacciDpDemo {
    static int fib(int n) {
        int[] dp = new int[n + 1];
        dp[0] = 0;
        if (n > 0) dp[1] = 1;

        for (int i = 2; i <= n; i++) {
            dp[i] = dp[i - 1] + dp[i - 2];
        }
        return dp[n];
    }

    public static void main(String[] args) {
        System.out.println(fib(10));
    }
}
```

실행은 `-Dexec.mainClass` 값만 `dev.wonslab.ch03.FibonacciDpDemo`로 바꿔 같은 방식으로 합니다.

```text
예상 결과
55
```

입문 단계에서는 고난도 DP 문제를 많이 푸는 것보다, **재귀가 왜 느려지는지, 저장하면 무엇이 빨라지는지**를 이해하는 정도가 더 중요합니다.

#### 8. BFS와 DFS는 탐색의 다른 얼굴이다

검색 알고리즘 문서를 보다 보면 선형 검색, 이진 검색뿐 아니라 그래프 탐색인 BFS와 DFS도 같이 등장합니다. 이 둘은 "배열에서 값 찾기"와는 결이 다르지만, **탐색 순서를 설계한다**는 점에서 연결됩니다.

- DFS: 한 방향으로 깊게 들어갑니다.
- BFS: 가까운 노드부터 넓게 확장합니다.

BFS의 뼈대를 코드로 보면 다음과 같습니다(`start`는 탐색을 시작할 노드입니다).

```java
Queue<Integer> queue = new LinkedList<>();
queue.add(start);
while (!queue.isEmpty()) {
    int node = queue.poll();
    // 인접 노드 방문
}
```

여기서 중요한 것은 BFS가 `Queue`, DFS가 재귀나 `Stack`과 잘 연결된다는 점입니다. 그래서 자료구조와 알고리즘은 분리해서 보기보다 함께 읽는 편이 좋습니다.

#### 9. 실전에서는 어떻게 판단하나

- 한 번만 훑으면 되는가: 선형 탐색
- 이미 정렬되어 있는가: 이진 탐색
- 반복 조회가 많은가: 해시 기반 조회
- 결과 순서가 중요한가: 정렬 필요
- 최단 거리나 레벨 탐색인가: BFS
- 모든 경로를 깊게 내려가야 하는가: DFS

### ✏️ 알고리즘 기초 직접 해보기

선형 탐색과 이진 탐색의 비교 횟수를 직접 세어 비교해 보라.

!!! example "실습 순서"

    1. **파일 열기** — 위 `LinearSearchDemo.java`(5절)와 `BinarySearchDemo.java`(5절)
    2. **수정** — 두 예제에 비교 횟수를 세는 카운터 변수를 추가하고, 탐색 결과와 함께 출력하게 고칩니다.
    3. **재실행** — 이 절(5절)의 실행 명령 재사용 — `-Dexec.mainClass` 값만 각 Demo 클래스로 변경해 두 결과를 비교합니다.

#### 정리

알고리즘 입문의 핵심은 복잡한 문제를 많이 푸는 것이 아니라, **데이터 상태와 요구사항을 보고 자료구조와 탐색/정렬/재귀 전략을 고르는 것**입니다. 시간복잡도는 그 판단을 돕는 기준이고, 트리와 그래프는 그 전략이 더 복잡한 구조로 확장된 모습입니다.

#### 한 줄 정리

알고리즘 학습의 핵심은 **빅 오를 외우는 것**보다, **어떤 데이터에 어떤 탐색·정렬·재귀·자료구조가 맞는지 판단하는 것**입니다.

---

## 6. 알고리즘 기초 실전문제

**🎯 목표**: 알고리즘 기초를 실전 문제로 적용한다.

#### 개요

이 문서는 `알고리즘 기초: 시간복잡도와 탐색/정렬`을 읽은 뒤 이어서 풀어보는 기초 알고리즘 실전문제 모음입니다. Java 문법과 자료구조를 실제 문제 풀이 감각으로 연결하기 위한 문서입니다. 난도는 낮지만, 배열 순회, 정렬, 집계, 빈도 계산, 조건 분기 같은 기본기를 점검하기에 적절한 문제들로 구성했습니다.

#### 문제 0. 대량 배열에서 여러 타깃 찾기

크기 1,000,000의 배열에서 여러 목표 값이 몇 번째 인덱스에 있는지 찾아야 한다고 가정해 보겠습니다.

- 한 번만 찾는다면 선형 검색으로도 충분한가
- 배열이 정렬되어 있다면 이진 검색으로 무엇이 달라지는가
- 같은 배열을 계속 조회한다면 `HashMap<Integer, List<Integer>>` 같은 인덱스를 미리 만드는 편이 나은가
핵심은 정답 하나보다, **입력 상태와 반복 조회 여부에 따라 탐색 전략이 바뀐다는 점을 설명하는 것**입니다.

#### 어떻게 활용하면 좋은가

- 먼저 손으로 입출력을 정리한 뒤 코드를 작성합니다.
- 시간 복잡도와 자료구조 선택 이유를 함께 설명해봅니다.
- 정답이 나온 뒤에는 변수명과 메서드 분리까지 다시 점검합니다.
#### 문제 구성

##### 1. 순회와 조건 분기

- 재고 부족 상품 찾기
- 레벨업 가능한 사용자 찾기
- 사용 가능한 스킬 찾기
##### 2. 집계와 계산

- 드랍 확률 계산
- 장바구니 총액 계산
- 구매 빈도 분석
##### 3. 정렬과 우선순위

- 추천 상품 정렬
- 리더보드 상위 N명 찾기
##### 4. 자료구조 활용

- `HashSet`으로 중복 문자 찾기
- `HashMap`으로 빈도 계산하기
#### 예시 문제

##### 문제 1. 재고가 부족한 상품 찾기

주어지는 입력은 아래와 같습니다. 안쪽 배열 하나가 상품 하나를 뜻합니다.

```java
int[][] inventory = {
    {101, 5},
    {102, 12},
    {103, 8}
};
```

- 상품 ID와 재고 수량이 주어집니다.
- 재고가 10개 미만인 상품의 ID를 반환합니다.
- 출력 예시는 `101, 103`입니다.
##### 문제 2. 추천 상품 정렬

주어지는 입력은 아래와 같습니다. 안쪽 배열은 `{상품 ID, 선호도 점수}`입니다.

```java
int[][] recommendations = {
    {101, 85},
    {102, 95},
    {103, 70}
};
```

- 두 번째 값인 선호도 점수를 기준으로 내림차순 정렬합니다.
- 정렬 기준이 하나인지, 동점일 때 추가 규칙이 필요한지도 함께 생각해봅니다.
#### 문제 목록

##### 1. 재고 관리 시스템

- 재고 수량이 기준보다 작은 상품만 추려냅니다.
##### 2. 유저 레벨업 조건 확인

- 경험치가 기준 이상인 사용자만 반환합니다.
##### 3. 할인 코드 유효성 검증

- 문자열에 중복 문자가 있는지 검사합니다.
##### 4. 아이템 드랍 확률 계산

- 비율 계산과 포맷팅을 연습합니다.
##### 5. 장바구니 최종 가격 계산

- 합계 계산 후 할인율을 적용합니다.
##### 6. 리더보드 업데이트

- 점수 기준 정렬과 상위 N개 추출을 다룹니다.
##### 7. 구매 빈도 분석

- 가장 많이 등장한 값을 찾습니다.
##### 8. 캐릭터 스킬 쿨타임 체크

- 문자열 데이터를 수치로 바꿔 조건 필터링합니다.
##### 9. 추천 상품 정렬

- 2차원 배열 정렬 문제를 다룹니다.
#### 풀이 전 체크 포인트

- 입력과 출력 형식을 먼저 분명히 적었는가
- 배열, 리스트, 맵, 셋 중 어떤 자료구조가 적절한지 판단했는가
- 반복문과 조건문을 최소한으로 유지했는가
- 메서드 이름이 문제 의도를 드러내는가
#### 정리

기초 알고리즘 문제는 고난도 문제 풀이보다, 실무 코드에서도 자주 쓰는 작은 연산들을 안정적으로 다루는 능력을 길러줍니다. 특히 초중급 개발자에게는 복잡한 알고리즘보다 입력 구조를 읽고 적절한 자료구조를 고르는 감각이 더 중요합니다.

#### 한 줄 정리

기초 알고리즘 문제는 어려운 공식을 익히는 과정이 아니라, 데이터를 다루는 기본 동작을 정확하게 익히는 과정입니다.

---

## 6-1. 알고리즘 기초 실전문제 풀이

**🎯 목표**: 실전문제의 풀이 접근을 단계별로 확인한다.

#### 개요

이 문서는 `Java 알고리즘 기초 문제`의 해설서입니다. 정답 코드만 확인하는 데서 그치지 않고, 왜 그 자료구조와 반복 구조를 선택했는지까지 함께 설명하는 것을 목표로 합니다.

#### 풀이를 읽는 방법

- 먼저 문제를 직접 푼 뒤 결과를 비교합니다.
- 정답 여부보다 입력 처리, 자료구조 선택, 반복문의 구조를 점검합니다.
- 더 간결한 메서드 분리나 변수명 개선이 가능한지도 함께 봅니다.
#### 해설 구성

##### 1. 순회와 조건 분기 문제

- 재고 관리 시스템
- 유저 레벨업 조건 확인
- 캐릭터 스킬 쿨타임 체크
##### 2. 집계와 계산 문제

- 할인 코드 유효성 검증
- 아이템 드랍 확률 계산
- 장바구니 최종 가격 계산
##### 3. 정렬과 우선순위 문제

- 리더보드 업데이트
- 추천 상품 정렬
##### 4. 빈도 계산 문제

- 구매 빈도 분석

#### 풀이를 실행하는 방법

아홉 문제의 풀이 메서드는 파일 하나에 모아 실행합니다. 아래 뼈대를 만들면 `main`이 각 풀이를 예시 데이터로 호출합니다. 이어지는 문제별 풀이 메서드를 클래스 몸통(main 아래)에 순서대로 넣습니다. 문제 6은 정렬 한 줄이 풀이의 전부라 `main`에 이미 들어 있습니다.

**파일**: src/main/java/dev/wonslab/ch03/PracticeSolutionsDemo.java

```java
package dev.wonslab.ch03;

import java.util.*;

public class PracticeSolutionsDemo {

    public static void main(String[] args) {
        System.out.println(findLowStockItems(new int[][]{{101, 5}, {102, 12}, {103, 8}}, 10));
        System.out.println(findLevelUpUsers(new int[][]{{1, 1200}, {2, 800}, {3, 1500}}, 1000));
        System.out.println(isUniqueCode("SAVE10"));
        System.out.println(isUniqueCode("BOGO"));
        System.out.println(calculateDropRate(20, 5));
        System.out.println(calculateFinalPrice(new double[][]{{10000, 2}, {5000, 1}}, 25));

        int[][] scores = {{1, 90}, {2, 75}, {3, 88}};
        Arrays.sort(scores, (a, b) -> Integer.compare(b[1], a[1]));          // 문제 6. 리더보드 정렬
        System.out.println(Arrays.deepToString(scores));

        System.out.println(findMostPurchased(new int[]{101, 102, 101, 103, 102, 101}));
        System.out.println(findAvailableSkills(new String[][]{{"파이어볼", "0"}, {"아이스볼트", "3"}, {"힐", "-1"}}));

        int[][] recommendations = {{101, 85}, {102, 95}, {103, 70}};
        sortRecommendations(recommendations);                 // 문제 9
        System.out.println(Arrays.deepToString(recommendations));
    }

    // 아래에 문제 1~9의 풀이 메서드를 순서대로 붙여 넣습니다
}
```

#### 문제 1. 재고 관리 시스템

```java
public static List<Integer> findLowStockItems(int[][] inventory, int threshold) {
    List<Integer> lowStock = new ArrayList<>();
    for (int[] item : inventory) {
        if (item[1] < threshold) {
            lowStock.add(item[0]);
        }
    }
    return lowStock;
}
```

##### 해설

이 문제는 2차원 배열을 순회하면서 두 번째 값인 재고 수량만 조건으로 검사하면 됩니다. 복잡한 자료구조가 필요하지 않으며, 입력 형식을 정확히 읽는지가 핵심입니다.

#### 문제 2. 유저 레벨업 조건 확인

```java
public static List<Integer> findLevelUpUsers(int[][] userStats, int threshold) {
    List<Integer> eligibleUsers = new ArrayList<>();
    for (int[] user : userStats) {
        if (user[1] >= threshold) {
            eligibleUsers.add(user[0]);
        }
    }
    return eligibleUsers;
}
```

##### 해설

문제 1과 같은 순회 구조이지만, 비교 연산만 반대로 바뀝니다. 이런 문제에서 중요한 점은 조건문을 정확히 읽고 공통 구조를 재사용하는 감각입니다.

#### 문제 3. 할인 코드 유효성 검증

```java
public static boolean isUniqueCode(String code) {
    HashSet<Character> seen = new HashSet<>();
    for (char c : code.toCharArray()) {
        if (!seen.add(c)) {
            return false;
        }
    }
    return true;
}
```

##### 해설

중복 검사는 `HashSet`이 가장 자연스럽습니다. 이미 본 문자가 다시 나오면 `add()`가 `false`를 반환하므로, 바로 중복 여부를 판단할 수 있습니다.

#### 문제 4. 아이템 드랍 확률 계산

```java
public static double calculateDropRate(int kills, int drops) {
    return (double) drops / kills * 100;
}
```

##### 해설

정수 나눗셈을 피하기 위해 형변환을 먼저 적용해야 합니다. 출력 형식까지 문제에 포함되어 있다면 `printf` 사용 여부도 함께 확인해야 합니다.

#### 문제 5. 장바구니 최종 가격 계산

```java
public static double calculateFinalPrice(double[][] cart, double discountRate) {
    double total = 0;
    for (double[] item : cart) {
        total += item[0] * item[1];
    }
    return total * (1 - discountRate / 100);
}
```

##### 해설

합계를 먼저 계산한 뒤 할인율을 적용하는 순서가 중요합니다. 문제를 작게 쪼개면 `합계 계산`과 `할인 적용`이라는 두 단계로 나눌 수 있습니다.

#### 문제 6. 리더보드 업데이트

```java
Arrays.sort(scores, (a, b) -> Integer.compare(b[1], a[1]));
```

##### 해설

이 문제의 핵심은 정렬 기준을 두 번째 값으로 두는 것입니다. 이후 상위 `N`개만 출력하면 되므로, 정렬 후 앞부분만 순회하면 충분합니다.

비교자를 `b[1] - a[1]`처럼 뺄셈으로 쓰면 값이 크거나 부호가 섞일 때 `int` 오버플로로 순서가 뒤집힐 수 있습니다. 그래서 `Integer.compare(b[1], a[1])`처럼 비교 메서드를 씁니다(`Comparator.comparingInt((int[] r) -> r[1]).reversed()`도 같은 뜻입니다).

#### 문제 7. 구매 빈도 분석

```java
public static int findMostPurchased(int[] purchases) {
    HashMap<Integer, Integer> frequency = new HashMap<>();
    for (int id : purchases) {
        frequency.put(id, frequency.getOrDefault(id, 0) + 1);
    }

    int maxCount = 0;
    int mostPurchased = Integer.MAX_VALUE;

    for (int id : frequency.keySet()) {
        if (frequency.get(id) > maxCount ||
            (frequency.get(id) == maxCount && id < mostPurchased)) {
            maxCount = frequency.get(id);
            mostPurchased = id;
        }
    }
    return mostPurchased;
}
```

##### 해설

빈도 계산은 `HashMap`이 적절합니다. 동률일 때 더 작은 ID를 선택한다는 추가 조건이 있기 때문에, 단순 최빈값보다 비교 조건을 한 번 더 넣어야 합니다.

#### 문제 8. 캐릭터 스킬 쿨타임 체크

```java
public static List<String> findAvailableSkills(String[][] skills) {
    List<String> available = new ArrayList<>();
    for (String[] skill : skills) {
        if (Integer.parseInt(skill[1]) <= 0) {
            available.add(skill[0]);
        }
    }
    return available;
}
```

##### 해설

문자열을 숫자로 변환해 조건 비교하는 문제입니다. 입력 타입을 먼저 확인하고, 필요한 순간에만 변환하는 습관이 중요합니다.

#### 문제 9. 추천 상품 정렬

```java
public static void sortRecommendations(int[][] recommendations) {
    Arrays.sort(recommendations, (a, b) -> Integer.compare(b[1], a[1]));
}
```

##### 해설

리더보드 문제와 거의 같은 구조입니다. 문제를 여러 개 풀다 보면 정렬 기준과 출력 방식만 바뀌는 문제를 빠르게 인식하게 됩니다.

풀이 메서드를 모두 넣었으면 실행합니다.

```bash
mvn compile exec:java -Dexec.mainClass="dev.wonslab.ch03.PracticeSolutionsDemo"
# Gradle 프로젝트: app/build.gradle의 application { mainClass = 'dev.wonslab.ch03.PracticeSolutionsDemo' } 지정 후 ./gradlew run
```

```text
예상 결과
[101, 103]
[1, 3]
true
false
25.0
18750.0
[[1, 90], [3, 88], [2, 75]]
101
[파이어볼, 힐]
[[102, 95], [101, 85], [103, 70]]
```

#### 체크 포인트

- 입력 형식을 정확히 읽었는가
- 배열, 리스트, 맵, 셋 중 적절한 자료구조를 골랐는가
- 정렬 기준과 동점 처리 규칙을 놓치지 않았는가
- 메서드 이름이 문제 의도를 설명하는가
#### 정리

기초 알고리즘 문제의 해설은 정답을 복사하기 위한 문서가 아니라, 단순한 문제를 어떻게 구조적으로 읽어야 하는지 보여주는 문서입니다. 같은 난도의 문제라도 입력 형식과 조건을 정확히 읽는 습관이 쌓이면 이후 복잡한 문제를 다룰 때도 훨씬 안정적입니다.

#### 한 줄 정리

알고리즘 기초 문제 풀이의 핵심은 정답 코드보다, 문제를 작은 규칙으로 분해해 읽는 습관을 익히는 데 있습니다.

---

## 7. 함수형 인터페이스와 스트림 연습 문제

**🎯 목표**: 함수형 인터페이스와 스트림을 연습 문제로 손에 익힌다.

### 개요

이 문서는 `람다와 스트림` 본문을 읽은 뒤 직접 손으로 풀어보는 **실전문제**입니다. 책 본문에서 다룬 개념을 다시 문제로 확인하고, 스트림과 함수형 인터페이스를 실제 코드 판단으로 연결하는 데 목적이 있습니다.

#### 어떻게 활용하면 좋은가

- 먼저 람다와 스트림([[java-study-ch03]] 3.4)을 읽습니다.
- 정답 코드를 바로 보지 말고, 입력과 출력, 타입 시그니처를 먼저 손으로 적어봅니다.
- 한 문제를 풀 때마다 `입력`, `출력`, `부작용`, `반환 타입`을 같이 점검합니다.
- 가능하면 `for` 문 풀이와 스트림 풀이를 둘 다 작성해봅니다.
#### 이 문서의 목표

- 함수형 인터페이스의 입력과 출력 형태를 구분합니다.
- 스트림 파이프라인의 중간 연산과 최종 연산을 구분합니다.
- `람다를 짧게 쓰는 것`과 `읽기 좋게 쓰는 것`이 다르다는 점을 이해합니다.
- `Optional`, `Comparator`, `groupingBy`, `flatMap` 같은 실전 도구를 한 번씩 직접 써 봅니다.
#### 1. 함수형 인터페이스 기본

##### 문제 1. `Runnable`을 람다식으로 바꾸기

아래 익명 클래스를 람다식으로 바꿔 보세요.

```java
Runnable task = new Runnable() {
    @Override
    public void run() {
        System.out.println("Hello, Lambda!");
    }
};
```

##### 문제 2. `Consumer<String>` 만들기

문자열 하나를 받아 그대로 출력하는 `Consumer<String>`를 작성하세요.

기대 출력:

```text
Hello, Consumer!
```

##### 문제 3. `Supplier<String>` 만들기

입력 없이 `"Hello, Supplier!"`를 반환하는 `Supplier<String>`를 작성하세요.

##### 문제 4. `Function<String, Integer>` 만들기

문자열을 받아 길이를 반환하는 `Function<String, Integer>`를 작성하세요.

입력 예시:

```text
Hello
```

기대 출력:

```text
5
```

##### 문제 5. `Predicate<String>` 만들기

문자열 길이가 5보다 큰지 판별하는 `Predicate<String>`를 작성하세요.

#### 2. 조합과 변환

##### 문제 6. `Function.andThen()` 사용하기

문자열을 대문자로 바꾼 뒤 길이를 구하는 함수를 작성하세요.

입력 예시:

```text
Hello, Function!
```

##### 문제 7. `Consumer.andThen()` 사용하기

이름을 출력하고, 이어서 그 이름의 길이를 출력하는 `Consumer<String>` 조합을 작성하세요.

입력 예시:

```text
Alice
Bob
Charlie
```

기대 출력 예시:

```text
Name: Alice
Length: 5
Name: Bob
Length: 3
Name: Charlie
Length: 7
```

##### 문제 8. 제네릭 메서드와 `Function` 결합하기

아래 시그니처를 만족하는 `process` 메서드를 작성하고, `Integer`를 받아 `String`으로 바꾸는 예제를 만들어 보세요.

```java
public static <T, R> R process(T value, Function<T, R> function)
```

#### 3. 스트림 기본

##### 문제 9. `filter`

문자열 리스트에서 `"b"`만 출력하세요.

입력 예시:

```java
List<String> list = Arrays.asList("a", "b", "c");
```

##### 문제 10. `map`

문자열 리스트를 모두 대문자로 바꿔 출력하세요.

##### 문제 11. `collect`

대문자로 바꾼 결과를 다시 `List<String>`으로 수집하세요.

##### 문제 12. 메서드 참조

`forEach(System.out::println)` 형태로 리스트를 출력하세요.

#### 4. 스트림 중급

##### 문제 13. `flatMap`

중첩된 `List<List<String>>`를 하나의 `List<String>`으로 평탄화하세요.

입력 예시:

```java
List<List<String>> list = Arrays.asList(
    Arrays.asList("a", "b"),
    Arrays.asList("c", "d")
);
```

기대 결과:

```text
[a, b, c, d]
```

##### 문제 14. `reduce`

정수 리스트의 합계를 `reduce`로 계산하세요.

입력 예시:

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4);
```

기대 출력:

```text
10
```

##### 문제 15. `groupingBy`

직원 목록을 부서별로 그룹화하고, 각 부서의 이름 목록만 남기세요.

##### 문제 16. `Comparator`와 람다

문자열 리스트를 오름차순으로 정렬하세요.

#### 5. Optional과 예외

##### 문제 17. `Optional.ifPresent`

값이 있을 때만 출력하는 코드를 작성하세요.

##### 문제 18. `orElseThrow`

값이 없을 때 `IllegalArgumentException`을 던지도록 작성하세요.

핵심 질문:

- `null` 체크와 비교했을 때 무엇이 더 분명해졌는가
- 예외를 던지는 시점을 코드에서 바로 읽을 수 있는가

> 반환값에 `Optional`을 쓰는 것과 별개로, 필드·매개변수가 null일 수 있는지를 타입에 표시해 컴파일 단계에서 잡는 방법은 [[concept-jspecify-null-safety]]에서 다룹니다.

#### 6. 실전 감각 문제

##### 문제 19. `peek`를 어디까지 허용할 것인가

아래 코드를 보고, 왜 `peek`는 디버깅 용도에 가깝다고 하는지 설명해 보세요.

```java
List<String> result = Arrays.asList("apple", "banana", "avocado").stream()
    .filter(s -> s.startsWith("a"))
    .peek(s -> System.out.println("[중간출력] " + s))
    .map(String::toUpperCase)
    .toList();
```

##### 문제 20. 병렬 스트림을 기본값으로 쓰지 않는 이유 설명하기

아래 질문에 문장으로 답해 보세요.

- 병렬 스트림이 항상 더 빠르지 않은 이유는 무엇인가
- 부작용이 있는 코드와 병렬 스트림을 섞으면 왜 위험한가
- 초중급 단계에서 먼저 익혀야 할 것은 병렬화인가, 순차 파이프라인 읽기인가
#### 7. 리팩터링 문제

##### 문제 21. `for` 문을 스트림으로 바꾸기

아래 코드를 스트림으로 바꿔 보세요.

```java
List<String> result = new ArrayList<>();
for (String name : names) {
    if (name.startsWith("K")) {
        result.add(name.toUpperCase());
    }
}
```

바꾼 뒤 아래도 같이 답해 보세요.

- 정말 더 읽기 좋아졌는가
- 예외 처리나 로깅이 추가되면 여전히 스트림이 적합한가
#### 풀이 전 체크 포인트

- 함수형 인터페이스의 입력과 출력 타입을 먼저 적었는가
- 스트림의 최종 결과 타입을 먼저 예상했는가
- `map`과 `forEach`를 혼동하지 않았는가
- `Optional`을 null 감추기 용도로만 쓰지 않았는가
- 람다식 한 줄이 짧다는 이유만으로 좋은 코드라고 판단하지 않았는가

#### 공식 문서 기준으로 더 보면 좋은 자료

문제를 풀다가 동작 원리가 궁금해지면 아래 공식 자료에서 확인합니다.

- [Lambda Expressions](https://dev.java/learn/lambdas/) — dev.java 공식 람다 학습 문서
- [Stream Package Summary](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/package-summary.html) — 스트림 패키지 개요 (지연 평가·파이프라인 규칙)
- [Stream Interface](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html) — 중간·최종 연산 전체 목록
- [Optional 클래스](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Optional.html) — Optional API와 권장 사용 패턴

#### 정리

함수형 스타일 학습의 핵심은 새로운 문법을 많이 외우는 것이 아니라, 입력값이 어떻게 변환되고 어떤 결과 타입이 만들어지는지 읽는 힘을 기르는 데 있습니다. 이 문서는 그 감각을 직접 손으로 확인하기 위한 워크북입니다.

#### 한 줄 정리

이 문서의 목적은 람다와 스트림을 많이 쓰는 것이 아니라, 언제 읽기 좋아지고 언제 복잡해지는지 직접 구분해 보는 것입니다.

---

## 관련 페이지

- [[java-study-ch02]] — Java 문법과 객체 (1~4절의 본문)
- [[java-study-ch03]] — 컬렉션과 함수형 (5~7절의 본문)
- [[guide-java-practice-io-files]] — 파일·입출력 설계 문제와 풀이 (5장)
- [[guide-java-practice-core]] — 실습 과제 1 — 주문 처리 콘솔 앱
