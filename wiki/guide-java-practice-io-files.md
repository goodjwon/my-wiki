---
title: "실습 — 파일·입출력 설계 문제와 풀이"
type: synthesis
tags: [java, practice, file-io, csv, json, excel, ch05]
sources: [java-study-ch05, java-study/java-study-ch05-입출력과네트워크.md]
created: 2026-12-04
updated: 2026-12-04
description: "Person 객체 파일 처리 설계 실습과 CSV·엑셀·JSON 형식별 실전문제를 풀이와 함께 모은 실습 페이지입니다."
---

# 실습 — 파일·입출력 설계 문제와 풀이

> 이 페이지는 [[java-study-ch05]] 5.3 파일 읽기와 쓰기 기초, 5.4 여러 형식의 파일 처리를 읽은 뒤 손으로 풀어 보는 실습 모음입니다. 1절은 설계 실습, 2절은 실전문제 1과 풀이 두 가지, 3절은 CSV·엑셀·JSON 형식별 실전문제와 풀이입니다. 문제를 먼저 풀고, 막히면 바로 아래 풀이 절과 비교합니다.

---

## 1. 파일 처리 설계 실습

**🎯 목표**: 파일 처리 설계를 실습으로 다듬는다.

#### 개요

이 문서는 여러 형식의 파일 처리([[java-study-ch05]] 5.4)를 읽은 뒤, 같은 데이터를 여러 포맷으로 저장하고 다시 읽어 오는 감각을 익히기 위한 워크북입니다.

텍스트, CSV, JSON처럼 자주 쓰는 형식부터 먼저 따라 하고, XML·YAML·ZIP은 비교 실습으로 보는 편이 좋습니다.

#### Person 객체에 대한 파일 정보 처리하기 예제

> 아래 파일은 유틸리티 클래스를 만들어 여러 형태로 처리 하는 연습을 해 봅니다. 한번에 다하지 말고 메소드 하나 하고 결과 보고 하는 식으로 진행 바랍니다.

이 실습은 1장 1.2에서 만든 Maven/Gradle 프로젝트(`hello-java`)에 `dev.wonslab.ch05.files` 패키지로 추가합니다. JSON 처리에는 Gson(구글이 만든, 자바 객체와 JSON을 서로 변환해 주는 라이브러리)을 사용하므로 의존성을 먼저 추가합니다.

```xml
<!-- pom.xml -->
<dependency>
  <groupId>com.google.code.gson</groupId>
  <artifactId>gson</artifactId>
  <version>2.10.1</version>
</dependency>
```

```groovy
// build.gradle
implementation 'com.google.code.gson:gson:2.10.1'
```

---

**파일**: src/main/java/dev/wonslab/ch05/files/Person.java

```java
package dev.wonslab.ch05.files;

import java.io.Serializable;

public class Person implements Serializable {
    private String name;
    private int age;

    // 직렬화를 위한 고정 버전 UID (선택사항)
    private static final long serialVersionUID = 1L;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    // 기본 생성자 (역직렬화 시 필요할 수 있음)
    public Person() {
    }

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }

    // CSV 등에서 사용할 간단한 문자열 변환
    public String toDataString() {
        return name + "," + age;
    }

    // CSV에서 문자열 읽어와 Person 생성
    public static Person fromDataString(String data) {
        String[] tokens = data.split(",");
        String name = tokens[0];
        int age = Integer.parseInt(tokens[1]);
        return new Person(name, age);
    }
}

```

---

**파일**: src/main/java/dev/wonslab/ch05/files/FileIOHandler.java

실제로는 필요한 라이브러리 추가 후 예외처리 등을 상세히 구현해야 함

```java

package dev.wonslab.ch05.files;

import java.io.*;
import java.util.*;
import java.util.zip.*;
import java.util.Properties;

import com.google.gson.Gson;
import com.google.gson.reflect.TypeToken;
// XML 예시: Jackson, JAXB
// YAML 예시: SnakeYAML
// Excel 예시: Apache POI

public class FileIOHandler {

    // 1) 일반 텍스트 파일 쓰기
    public static void writeTextFile(String filename, List<Person> people) {
        try (BufferedWriter bw = new BufferedWriter(new FileWriter(filename))) {
            for (Person p : people) {
                bw.write(p.toDataString());
                bw.newLine();
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    // 2) 일반 텍스트 파일 읽기
    public static List<Person> readTextFile(String filename) {
        List<Person> list = new ArrayList<>();
        try (BufferedReader br = new BufferedReader(new FileReader(filename))) {
            String line;
            while ((line = br.readLine()) != null) {
                Person p = Person.fromDataString(line);
                list.add(p);
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
        return list;
    }

    // 3) CSV 파일 쓰기 (텍스트와 유사하지만 확장자로 csv로 가정)
    public static void writeCSV(String filename, List<Person> people) {
        // 실제 CSV 처리 라이브러리 사용 가능 (opencsv 등)
        // 여기서는 단순히 ','로 구분해 쓰는 예시
        writeTextFile(filename, people);
    }

    // 4) CSV 파일 읽기
    public static List<Person> readCSV(String filename) {
        // 내용은 readTextFile과 동일, CSV 처리를 위해 별도 라이브러리 사용 가능
        return readTextFile(filename);
    }

    // 5) 이진 파일(직렬화) 쓰기
    public static void writeBinary(String filename, List<Person> people) {
        try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream(filename))) {
            oos.writeObject(people);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    // 6) 이진 파일(직렬화) 읽기
    @SuppressWarnings("unchecked")
    public static List<Person> readBinary(String filename) {
        List<Person> list = new ArrayList<>();
        try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream(filename))) {
            list = (List<Person>) ois.readObject();
        } catch (IOException | ClassNotFoundException e) {
            e.printStackTrace();
        }
        return list;
    }

    // 7) JSON 파일 쓰기 (Gson 사용 예시)
    public static void writeJson(String filename, List<Person> people) {
        Gson gson = new Gson();
        String jsonStr = gson.toJson(people);
        try (BufferedWriter bw = new BufferedWriter(new FileWriter(filename))) {
            bw.write(jsonStr);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    // 8) JSON 파일 읽기 (Gson 사용 예시)
    public static List<Person> readJson(String filename) {
        Gson gson = new Gson();
        try (BufferedReader br = new BufferedReader(new FileReader(filename))) {
            StringBuilder sb = new StringBuilder();
            String line;
            while ((line = br.readLine()) != null) {
                sb.append(line);
            }
            return gson.fromJson(sb.toString(), new TypeToken<List<Person>>(){}.getType());
        } catch (IOException e) {
            e.printStackTrace();
        }
        return null;
    }

    // 9) XML 파일 쓰기 (단순 예시, 실제는 JAXB나 JacksonXml 등 사용)
    public static void writeXml(String filename, List<Person> people) {
        try (BufferedWriter bw = new BufferedWriter(new FileWriter(filename))) {
            bw.write("<people>");
            for (Person p : people) {
                bw.write("<person>");
                bw.write("<name>" + p.getName() + "</name>");
                bw.write("<age>" + p.getAge() + "</age>");
                bw.write("</person>");
            }
            bw.write("</people>");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    // 10) XML 파일 읽기 (단순 파싱 예시)
    public static List<Person> readXml(String filename) {
        // 실제 XML 파서는 DOM, SAX, StAX, JAXB 등 사용 가능
        List<Person> list = new ArrayList<>();
        try (BufferedReader br = new BufferedReader(new FileReader(filename))) {
            StringBuilder sb = new StringBuilder();
            String line;
            while ((line = br.readLine()) != null) {
                sb.append(line);
            }
            String all = sb.toString();
            // <person> ~ </person> 블록을 찾아 파싱
            String[] personBlocks = all.split("</person>");
            for (String block : personBlocks) {
                if (block.contains("<person>")) {
                    // 이름 추출
                    String name = extractXmlValue(block, "name");
                    // 나이 추출
                    String ageStr = extractXmlValue(block, "age");
                    Person p = new Person(name, Integer.parseInt(ageStr));
                    list.add(p);
                }
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
        return list;
    }

    // XML 태그값 추출 간단 유틸
    private static String extractXmlValue(String block, String tag) {
        // <tag> 와 </tag> 사이 문자열 추출
        int start = block.indexOf("<" + tag + ">") + tag.length() + 2;
        int end = block.indexOf("</" + tag + ">");
        return block.substring(start, end);
    }

    // 11) YAML 파일 쓰기 (단순 예시, 실제로는 SnakeYAML 등 사용)
    public static void writeYaml(String filename, List<Person> people) {
        // 실제 사용 시 SnakeYAML 라이브러리 필요
        try (BufferedWriter bw = new BufferedWriter(new FileWriter(filename))) {
            for (Person p : people) {
                bw.write("- name: " + p.getName());
                bw.newLine();
                bw.write("  age: " + p.getAge());
                bw.newLine();
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    // 12) YAML 파일 읽기 (단순 예시)
    public static List<Person> readYaml(String filename) {
        // 실제 사용 시 SnakeYAML 라이브러리로 파싱
        List<Person> list = new ArrayList<>();
        try (BufferedReader br = new BufferedReader(new FileReader(filename))) {
            String name = null;
            String age = null;
            String line;
            while ((line = br.readLine()) != null) {
                line = line.trim();
                if (line.startsWith("- name:")) {
                    name = line.substring(line.indexOf(":") + 1).trim();
                } else if (line.startsWith("age:") || line.startsWith("  age:")) {
                    age = line.substring(line.indexOf(":") + 1).trim();
                    if (name != null && age != null) {
                        list.add(new Person(name, Integer.parseInt(age)));
                        name = null;
                        age = null;
                    }
                }
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
        return list;
    }

    // 13) Properties 파일 쓰기 (java.util.Properties 사용)
    public static void writeProperties(String filename, List<Person> people) {
        Properties props = new Properties();
        // 예시로 personX.name, personX.age 저장
        for (int i = 0; i < people.size(); i++) {
            Person p = people.get(i);
            props.setProperty("person" + i + ".name", p.getName());
            props.setProperty("person" + i + ".age", String.valueOf(p.getAge()));
        }
        try (FileOutputStream fos = new FileOutputStream(filename)) {
            props.store(fos, "Person Properties");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    // 14) Properties 파일 읽기
    public static List<Person> readProperties(String filename) {
        List<Person> list = new ArrayList<>();
        Properties props = new Properties();
        try (FileInputStream fis = new FileInputStream(filename)) {
            props.load(fis);
            // person0.name, person0.age, person1.name ...
            // 키 집합을 순회하며 person 인덱스 찾기
            int index = 0;
            while (true) {
                String name = props.getProperty("person" + index + ".name");
                String age = props.getProperty("person" + index + ".age");
                if (name == null || age == null) {
                    break;
                }
                list.add(new Person(name, Integer.parseInt(age)));
                index++;
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
        return list;
    }

    // 15) HTML 파일 쓰기 (간단하게 태그 작성)
    public static void writeHtml(String filename, List<Person> people) {
        try (BufferedWriter bw = new BufferedWriter(new FileWriter(filename))) {
            bw.write("<html><body>");
            bw.newLine();
            bw.write("<h1>Person List</h1>");
            bw.newLine();
            bw.write("<ul>");
            bw.newLine();
            for (Person p : people) {
                bw.write("<li>" + p.getName() + " (" + p.getAge() + ")</li>");
                bw.newLine();
            }
            bw.write("</ul>");
            bw.newLine();
            bw.write("</body></html>");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    // 16) HTML 파일 읽기 (아주 간단한 문자열 파싱 예시)
    public static List<Person> readHtml(String filename) {
        // 현실적으로 HTML 파싱은 Jsoup 등 라이브러리 사용
        // 여기서는 <li>... </li> 태그 기준으로 이름, 나이 추출
        List<Person> list = new ArrayList<>();
        try (BufferedReader br = new BufferedReader(new FileReader(filename))) {
            StringBuilder sb = new StringBuilder();
            String line;
            while ((line = br.readLine()) != null) {
                sb.append(line);
            }
            String all = sb.toString();
            String[] liTags = all.split("</li>");
            for (String li : liTags) {
                if (li.contains("<li>")) {
                    String content = li.substring(li.indexOf("<li>") + 4).trim();
                    // 예: "홍길동 (30)"
                    if (content.contains("(") && content.contains(")")) {
                        String name = content.substring(0, content.indexOf("(")).trim();
                        String ageStr = content.substring(content.indexOf("(") + 1, content.indexOf(")")).trim();
                        list.add(new Person(name, Integer.parseInt(ageStr)));
                    }
                }
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
        return list;
    }

    // 17) Markdown 파일 쓰기 (간단 예시)
    public static void writeMarkdown(String filename, List<Person> people) {
        try (BufferedWriter bw = new BufferedWriter(new FileWriter(filename))) {
            bw.write("# Person List");
            bw.newLine();
            for (Person p : people) {
                bw.write("- **" + p.getName() + "**, " + p.getAge() + "살");
                bw.newLine();
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    // 18) Markdown 파일 읽기 (단순 예시)
    public static List<Person> readMarkdown(String filename) {
        // 예: "- **홍길동**, 30살"
        List<Person> list = new ArrayList<>();
        try (BufferedReader br = new BufferedReader(new FileReader(filename))) {
            String line;
            while ((line = br.readLine()) != null) {
                line = line.trim();
                if (line.startsWith("- **")) {
                    int startName = line.indexOf("**") + 2;
                    int endName = line.indexOf("**", startName);
                    String name = line.substring(startName, endName);
                    String rest = line.substring(endName + 2).trim();
                    // ", 30살" -> 나이 부분만 정수로 파싱
                    if (rest.startsWith(",")) {
                        rest = rest.substring(1).trim();
                        String ageStr = rest.replace("살", "").trim();
                        list.add(new Person(name, Integer.parseInt(ageStr)));
                    }
                }
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
        return list;
    }

    // 19) ZIP 압축 쓰기 (텍스트로 묶는 간단 예시)
    public static void writeZip(String filename, List<Person> people) {
        // ZIP 안에 "persons.txt" 라는 파일을 넣는 예시
        try (ZipOutputStream zos = new ZipOutputStream(new FileOutputStream(filename))) {
            ZipEntry entry = new ZipEntry("persons.txt");
            zos.putNextEntry(entry);
            // person 정보를 문자열로 만들어 ZIP 내에 기록
            StringBuilder sb = new StringBuilder();
            for (Person p : people) {
                sb.append(p.toDataString()).append(System.lineSeparator());
            }
            byte[] data = sb.toString().getBytes();
            zos.write(data, 0, data.length);
            zos.closeEntry();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    // 20) ZIP 압축 읽기 (텍스트 파일 하나 있다고 가정)
    public static List<Person> readZip(String filename) {
        List<Person> list = new ArrayList<>();
        try (ZipInputStream zis = new ZipInputStream(new FileInputStream(filename))) {
            ZipEntry entry;
            while ((entry = zis.getNextEntry()) != null) {
                if (entry.getName().equals("persons.txt")) {
                    BufferedReader br = new BufferedReader(new InputStreamReader(zis));
                    String line;
                    while ((line = br.readLine()) != null) {
                        Person p = Person.fromDataString(line);
                        list.add(p);
                    }
                    zis.closeEntry();
                }
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
        return list;
    }
}

```

---

**파일**: src/main/java/dev/wonslab/ch05/files/FileIOHandlerMain.java

```java
package dev.wonslab.ch05.files;

import java.util.ArrayList;
import java.util.List;

public class FileIOHandlerMain {
    public static void main(String[] args) {
        // Person 리스트 준비
        List<Person> people = new ArrayList<>();
        people.add(new Person("홍길동", 30));
        people.add(new Person("김영희", 25));
        people.add(new Person("박철수", 35));

        // 1) 텍스트 파일 쓰기/읽기
        String textFile = "people.txt";
        FileIOHandler.writeTextFile(textFile, people);
        List<Person> textRead = FileIOHandler.readTextFile(textFile);
        System.out.println("[Text 파일 읽기 결과]");
        for (Person p : textRead) {
            System.out.println(p.getName() + " / " + p.getAge());
        }

        // 2) CSV 파일 쓰기/읽기
        String csvFile = "people.csv";
        FileIOHandler.writeCSV(csvFile, people);
        List<Person> csvRead = FileIOHandler.readCSV(csvFile);
        System.out.println("\n[CSV 파일 읽기 결과]");
        for (Person p : csvRead) {
            System.out.println(p.getName() + " / " + p.getAge());
        }

        // 3) 이진(직렬화) 파일 쓰기/읽기
        String binFile = "people.dat";
        FileIOHandler.writeBinary(binFile, people);
        List<Person> binRead = FileIOHandler.readBinary(binFile);
        System.out.println("\n[Binary 파일 읽기 결과]");
        for (Person p : binRead) {
            System.out.println(p.getName() + " / " + p.getAge());
        }

        // 4) JSON 파일 쓰기/읽기
        String jsonFile = "people.json";
        FileIOHandler.writeJson(jsonFile, people);
        List<Person> jsonRead = FileIOHandler.readJson(jsonFile);
        System.out.println("\n[JSON 파일 읽기 결과]");
        if (jsonRead != null) {
            for (Person p : jsonRead) {
                System.out.println(p.getName() + " / " + p.getAge());
            }
        }

        // 5) XML 파일 쓰기/읽기
        String xmlFile = "people.xml";
        FileIOHandler.writeXml(xmlFile, people);
        List<Person> xmlRead = FileIOHandler.readXml(xmlFile);
        System.out.println("\n[XML 파일 읽기 결과]");
        for (Person p : xmlRead) {
            System.out.println(p.getName() + " / " + p.getAge());
        }

        // 6) YAML 파일 쓰기/읽기
        String yamlFile = "people.yaml";
        FileIOHandler.writeYaml(yamlFile, people);
        List<Person> yamlRead = FileIOHandler.readYaml(yamlFile);
        System.out.println("\n[YAML 파일 읽기 결과]");
        for (Person p : yamlRead) {
            System.out.println(p.getName() + " / " + p.getAge());
        }

        // 7) Properties 파일 쓰기/읽기
        String propFile = "people.properties";
        FileIOHandler.writeProperties(propFile, people);
        List<Person> propRead = FileIOHandler.readProperties(propFile);
        System.out.println("\n[Properties 파일 읽기 결과]");
        for (Person p : propRead) {
            System.out.println(p.getName() + " / " + p.getAge());
        }

        // 8) HTML 파일 쓰기/읽기
        String htmlFile = "people.html";
        FileIOHandler.writeHtml(htmlFile, people);
        List<Person> htmlRead = FileIOHandler.readHtml(htmlFile);
        System.out.println("\n[HTML 파일 읽기 결과]");
        for (Person p : htmlRead) {
            System.out.println(p.getName() + " / " + p.getAge());
        }

        // 9) Markdown 파일 쓰기/읽기
        String mdFile = "people.md";
        FileIOHandler.writeMarkdown(mdFile, people);
        List<Person> mdRead = FileIOHandler.readMarkdown(mdFile);
        System.out.println("\n[Markdown 파일 읽기 결과]");
        for (Person p : mdRead) {
            System.out.println(p.getName() + " / " + p.getAge());
        }

        // 10) ZIP 파일 쓰기/읽기
        String zipFile = "people.zip";
        FileIOHandler.writeZip(zipFile, people);
        List<Person> zipRead = FileIOHandler.readZip(zipFile);
        System.out.println("\n[ZIP 파일(텍스트) 읽기 결과]");
        for (Person p : zipRead) {
            System.out.println(p.getName() + " / " + p.getAge());
        }
    }
}


```

---

**데이터**

- `Person` 객체 리스트

---

세 파일을 모두 저장한 뒤 프로젝트 루트에서 실행합니다.

```bash
mvn compile exec:java -Dexec.mainClass="dev.wonslab.ch05.files.FileIOHandlerMain"
# Gradle 프로젝트: app/build.gradle의 application { mainClass = 'dev.wonslab.ch05.files.FileIOHandlerMain' } 지정 후 ./gradlew run
```

```text
예상 결과
[Text 파일 읽기 결과]
홍길동 / 30
김영희 / 25
박철수 / 35

[CSV 파일 읽기 결과]
홍길동 / 30
김영희 / 25
박철수 / 35

[Binary 파일 읽기 결과]
홍길동 / 30
김영희 / 25
박철수 / 35

[JSON 파일 읽기 결과]
홍길동 / 30
김영희 / 25
박철수 / 35

[XML 파일 읽기 결과]
홍길동 / 30
김영희 / 25
박철수 / 35

[YAML 파일 읽기 결과]
홍길동 / 30
김영희 / 25
박철수 / 35

[Properties 파일 읽기 결과]
홍길동 / 30
김영희 / 25
박철수 / 35

[HTML 파일 읽기 결과]
홍길동 / 30
김영희 / 25
박철수 / 35

[Markdown 파일 읽기 결과]
홍길동 / 30
김영희 / 25
박철수 / 35

[ZIP 파일(텍스트) 읽기 결과]
홍길동 / 30
김영희 / 25
박철수 / 35
```

실행이 끝나면 프로젝트 루트에 `people.txt`, `people.csv`, `people.dat`, `people.json` 등 형식별 파일 10개가 생성됩니다.

---

## 2. 파일 처리 실전문제 1

**🎯 목표**: 파일 처리를 실전 문제로 적용한다.

### 개요
이 문서는 `파일 읽기와 쓰기 기초`와 파일 처리 설계 실습(→ 1)를 읽은 뒤 이어서 푸는 실전문제입니다.
핵심은 파일을 전부 메모리에 올리지 않고, 한 줄씩 읽으면서 통계를 누적하는 방식으로 사고를 바꾸는 데 있습니다.
문제이름: 대용량 파일 처리
파일명: `LargeFileProcessing.java`
데이터 파일명: `sample_data.csv`
출력: 처리된 데이터의 통계 정보 출력

---

#### 문제 설명
주어진 CSV 파일(`sample_data.csv`)에는 5,000개의 데이터 행이 있으며, 첫 줄은 헤더이고 각 데이터 행은 다음 형식으로 구성됩니다:
`ID,이름,나이,점수`
예제 데이터 (일부):
```text
1001,홍길동,25,87.5
1002,김철수,30,92.3
1003,이영희,22,76.8
```

CSV 파일을 읽고 다음의 작업을 수행해야 합니다:

1. 모든 데이터의 평균 나이 및 평균 점수 계산
1. 특정 점수 이상을 받은 사용자 수 카운트 (예: 90점 이상)
1. 이름이 특정 문자로 시작하는 사용자 수 검색 (예: '김')
1. 최연소 및 최고령 사용자 찾기

---
출력 예시는 아래와 같은 형식입니다.
```text
평균 나이: 35.4
평균 점수: 85.2
90점 이상 사용자 수: 1240
'김'으로 시작하는 사용자 수: 1123
최연소 사용자 나이: 18
최고령 사용자 나이: 67

```

#### 실습용 샘플 데이터

원 문제는 5,000행짜리 첨부 파일을 가정하지만, 첨부 없이도 실습할 수 있게 아래 10행 샘플을 사용합니다. 풀이 절과 같은 프로젝트의 `src/main/resources/sample_data.csv`로 저장합니다 — 풀이 코드가 클래스패스에서 파일을 읽기 때문입니다.

**파일**: src/main/resources/sample_data.csv

```text
id,name,age,score
1001,홍길동,25,87.5
1002,김철수,30,92.3
1003,이영희,22,76.8
1004,김민수,41,95.0
1005,박지훈,18,64.2
1006,최수진,35,90.0
1007,김하늘,28,88.9
1008,정우성,52,71.4
1009,한가인,23,93.6
1010,오세훈,47,59.8
```

코드를 다 작성했다면 풀이 절(2-1, 2-2)과 같은 명령으로 실행해 확인합니다.

```bash
mvn compile exec:java -Dexec.mainClass="dev.wonslab.ch05.csv.LargeFileProcessing"
```

위 10행 샘플 기준 예상 결과입니다. 5,000행 원본을 쓰면 수치가 달라지고, 풀이 코드는 평균 점수 항목을 구현하지 않으므로 직접 추가해 보면 좋습니다.

```text
예상 결과
평균 나이: 32
최연소 사용자 나이: 18
최고령 사용자 나이: 52
90점 이상 사용자 수: 4
'김'으로 시작하는 사용자 수: 3
```

## 2-1. 파일 처리 실전문제 1 풀이 1

**🎯 목표**: 파일 처리 실전문제 풀이(1)를 확인한다.

### 개요
이 풀이는 한 클래스 안에서 빠르게 통계를 계산하는 직진형 해설입니다.
처음 문제를 풀 때는 이 방식이 이해하기 쉽고, 두 번째 풀이와 비교하면 구조화의 필요성이 더 잘 보입니다.
`BufferedReader`는 한 번 끝까지 읽으면 되감을 수 없으므로, 이 풀이는 통계마다 파일을 새로 여는 3-pass 방식을 씁니다. 리더 하나로 세 메서드를 이어 부르면 두 번째 메서드부터는 빈 스트림을 읽어 0이 나옵니다 — 한 번만 읽는 풀이 2(→ 2-2)와 비교해 보세요.

**파일**: src/main/java/dev/wonslab/ch05/csv/LargeFileProcessing.java

```java
package dev.wonslab.ch05.csv;

import java.io.BufferedReader;
import java.io.FileNotFoundException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.io.IOException;

public class LargeFileProcessing {

    private static final String FILE_NAME = "sample_data.csv";

    public static void main(String[] args) {
        try {
            // 통계마다 파일을 처음부터 다시 읽는 3-pass 방식.
            // BufferedReader는 한 번 소비하면 되감을 수 없으므로 패스마다 새로 연다.
            int[] ageStats;
            int scoreAbove90Count;
            int kimNameCount;
            try (BufferedReader br = openData()) {
                ageStats = calculateAverageAge(br);
            }
            try (BufferedReader br = openData()) {
                scoreAbove90Count = countHighScores(br, 90);
            }
            try (BufferedReader br = openData()) {
                kimNameCount = countNameOccurrences(br, "김");
            }

            System.out.println("평균 나이: " + ageStats[0]);
            System.out.println("최연소 사용자 나이: " + ageStats[1]);
            System.out.println("최고령 사용자 나이: " + ageStats[2]);
            System.out.println("90점 이상 사용자 수: " + scoreAbove90Count);
            System.out.println("'김'으로 시작하는 사용자 수: " + kimNameCount);
        } catch (IOException e) {
            System.err.println("파일 처리 중 오류 발생: " + e.getMessage());
            e.printStackTrace();
        }
    }

    // 클래스패스에서 데이터 파일을 열고 헤더 한 줄을 건너뛴 리더를 돌려준다
    private static BufferedReader openData() throws IOException {
        InputStream inputStream = LargeFileProcessing.class.getClassLoader().getResourceAsStream(FILE_NAME);
        if (inputStream == null) {
            throw new FileNotFoundException("클래스패스에서 파일을 찾을 수 없습니다: " + FILE_NAME);
        }
        BufferedReader br = new BufferedReader(new InputStreamReader(inputStream));
        br.readLine(); // 첫 줄(헤더) 스킵
        return br;
    }

    private static int[] calculateAverageAge(BufferedReader br) throws IOException {
        String line;
        int totalAge = 0, count = 0;
        int minAge = Integer.MAX_VALUE;
        int maxAge = Integer.MIN_VALUE;

        while ((line = br.readLine()) != null) {
            String[] values = line.split(",");
            int age = Integer.parseInt(values[2]);
            totalAge += age;
            count++;
            minAge = Math.min(minAge, age);
            maxAge = Math.max(maxAge, age);
        }
        return new int[]{totalAge / count, minAge, maxAge};
    }

    private static int countHighScores(BufferedReader br, int threshold) throws IOException {
        String line;
        int count = 0;
        while ((line = br.readLine()) != null) {
            String[] values = line.split(",");
            double score = Double.parseDouble(values[3]);
            if (score >= threshold) {
                count++;
            }
        }
        return count;
    }

    private static int countNameOccurrences(BufferedReader br, String prefix) throws IOException {
        String line;
        int count = 0;
        while ((line = br.readLine()) != null) {
            String[] values = line.split(",");
            if (values[1].startsWith(prefix)) {
                count++;
            }
        }
        return count;
    }
}

```

데이터 파일은 문제 절(→ 2)의 10행 샘플을 `src/main/resources/sample_data.csv`로 둡니다(클래스패스에서 읽기 때문). 프로젝트 루트에서 실행합니다.

```bash
mvn compile exec:java -Dexec.mainClass="dev.wonslab.ch05.csv.LargeFileProcessing"
# Gradle 프로젝트: app/build.gradle의 application { mainClass = '...' } 지정 후 ./gradlew run
```

```text
예상 결과
평균 나이: 32
최연소 사용자 나이: 18
최고령 사용자 나이: 52
90점 이상 사용자 수: 4
'김'으로 시작하는 사용자 수: 3
```

## 2-2. 파일 처리 실전문제 1 풀이 2

**🎯 목표**: 파일 처리 실전문제 풀이(2)를 확인한다.

### 개요
이 풀이는 CSV 읽기, 통계 집계, 결과 표현을 역할별로 나눈 구조화된 해설입니다.
같은 문제라도 도메인 모델과 리포지토리, 분석 서비스로 분리할 수 있다는 점을 보여주기 위해 남깁니다.
풀이 1과 같은 `dev.wonslab.ch05.csv` 패키지에 두면 클래스명이 달라 두 풀이가 공존합니다. 이 풀이는 파일을 한 번만 읽으면서 모든 통계를 동시에 누적하는 1-pass 방식입니다.

**파일**: src/main/java/dev/wonslab/ch05/csv/BigFileProcessingDomain.java

```java
package dev.wonslab.ch05.csv;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;

/**
 * 대용량 CSV 파일을 '스트리밍' 방식으로 처리하는 예시 코드
 * 파일명: BigFileProcessingDomain.java
 */
public class BigFileProcessingDomain {

    // -----------------------------------------------------
    // 1) 도메인 모델: User
    // -----------------------------------------------------
    public static class User {
        private final String id;
        private final String name;
        private final int age;
        private final double score;

        public User(String id, String name, int age, double score) {
            this.id = id;
            this.name = name;
            this.age = age;
            this.score = score;
        }

        public String getId() {
            return id;
        }

        public String getName() {
            return name;
        }

        public int getAge() {
            return age;
        }

        public double getScore() {
            return score;
        }
    }

    // -----------------------------------------------------
    // 2) 인프라스트럭처: CSV 파일을 '스트리밍'으로 읽는 Repository
    // -----------------------------------------------------
    public static class CsvUserRepository {

        /**
         * CSV 파일(헤더 포함)을 '한 줄씩' 읽어 User 객체로 변환한 뒤,
         * 주어진 'UserConsumer'로 넘겨준다.
         *
         * @param inputStream CSV 파일의 입력 스트림
         * @param idIndex     CSV에서 ID가 위치한 컬럼 인덱스
         * @param nameIndex   CSV에서 NAME이 위치한 컬럼 인덱스
         * @param ageIndex    CSV에서 AGE가 위치한 컬럼 인덱스
         * @param scoreIndex  CSV에서 SCORE가 위치한 컬럼 인덱스
         * @param consumer    User 객체를 받아서 처리할 로직(콜백)
         * @throws IOException 파일 IO 예외
         */
        public void streamAllUsers(
                InputStream inputStream,
                int idIndex,
                int nameIndex,
                int ageIndex,
                int scoreIndex,
                UserConsumer consumer
        ) throws IOException {

            try (BufferedReader br = new BufferedReader(new InputStreamReader(inputStream))) {
                // 1) CSV 헤더 스킵
                String header = br.readLine();
                if (header == null) {
                    return;
                }

                // 2) CSV 본문을 한 줄씩 읽으면서 User로 변환 후 consumer에 전달
                String line;
                while ((line = br.readLine()) != null) {
                    String[] values = line.split(",");
                    // 인덱스 범위를 벗어나면 스킵
                    if (values.length <= Math.max(Math.max(idIndex, nameIndex), Math.max(ageIndex, scoreIndex))) {
                        continue;
                    }

                    String id = values[idIndex].trim();
                    String name = values[nameIndex].trim();
                    int age = Integer.parseInt(values[ageIndex].trim());
                    double score = Double.parseDouble(values[scoreIndex].trim());

                    User user = new User(id, name, age, score);
                    consumer.accept(user);
                }
            }
        }
    }

    /**
     * User 객체를 처리하는 함수형 인터페이스 (표준 Consumer<User>로 대체 가능 — 실무에서는 표준 인터페이스를 우선 사용)
     */
    @FunctionalInterface
    public interface UserConsumer {
        void accept(User user);
    }

    // -----------------------------------------------------
    // 3) 도메인 서비스: 통계를 계산하기 위한 UserAnalyticsService
    // -----------------------------------------------------
    public static class UserAnalyticsService {
        private final int scoreThreshold;
        private final String namePrefix;

        // 통계를 누적할 내부 상태
        private int totalAge;
        private int count;
        private int minAge = Integer.MAX_VALUE;
        private int maxAge = Integer.MIN_VALUE;
        private int highScoreCount;
        private int namePrefixCount;

        /**
         * @param scoreThreshold 예: 점수가 90 이상인지 확인
         * @param namePrefix     예: '김'으로 시작하는 사용자
         */
        public UserAnalyticsService(int scoreThreshold, String namePrefix) {
            this.scoreThreshold = scoreThreshold;
            this.namePrefix = namePrefix;
        }

        /**
         * 한 명의 유저에 대해 통계를 누적한다.
         */
        public void aggregate(User user) {
            // 나이 관련 통계
            int age = user.getAge();
            totalAge += age;
            count++;
            minAge = Math.min(minAge, age);
            maxAge = Math.max(maxAge, age);

            // 점수 통계
            if (user.getScore() >= scoreThreshold) {
                highScoreCount++;
            }

            // 이름 통계
            if (user.getName().startsWith(namePrefix)) {
                namePrefixCount++;
            }
        }

        /**
         * 최종 통계를 UserStats로 만들어 반환한다.
         */
        public UserStats getStats() {
            int averageAge = (count > 0) ? totalAge / count : 0;
            // count가 0이면 min/max가 초기값 그대로이므로 별도 처리 필요할 수 있음
            int finalMinAge = (count > 0) ? minAge : 0;
            int finalMaxAge = (count > 0) ? maxAge : 0;

            return new UserStats(averageAge, finalMinAge, finalMaxAge, highScoreCount, namePrefixCount);
        }
    }

    // -----------------------------------------------------
    // 4) 통계 결과 VO (UserStats)
    // -----------------------------------------------------
    public static class UserStats {
        private final int averageAge;
        private final int minAge;
        private final int maxAge;
        private final int highScoreCount;
        private final int namePrefixCount;

        public UserStats(int averageAge, int minAge, int maxAge, int highScoreCount, int namePrefixCount) {
            this.averageAge = averageAge;
            this.minAge = minAge;
            this.maxAge = maxAge;
            this.highScoreCount = highScoreCount;
            this.namePrefixCount = namePrefixCount;
        }

        public int getAverageAge() {
            return averageAge;
        }

        public int getMinAge() {
            return minAge;
        }

        public int getMaxAge() {
            return maxAge;
        }

        public int getHighScoreCount() {
            return highScoreCount;
        }

        public int getNamePrefixCount() {
            return namePrefixCount;
        }
    }

    // -----------------------------------------------------
    // 5) 애플리케이션 계층: 실행 진입점
    // -----------------------------------------------------
    private static final String FILE_NAME = "sample_data.csv";

    public static void main(String[] args) {
        try (InputStream inputStream = BigFileProcessingDomain.class
                .getClassLoader()
                .getResourceAsStream(FILE_NAME)) {

            if (inputStream == null) {
                System.err.println("리소스 파일을 찾을 수 없습니다: " + FILE_NAME);
                return;
            }

            // 1) CSV 리포지토리 준비
            CsvUserRepository repository = new CsvUserRepository();

            // 2) 통계 서비스 준비
            // 예: 점수 90 이상, 이름이 "김"으로 시작하는 사용자
            UserAnalyticsService analyticsService = new UserAnalyticsService(90, "김");

            // 3) CSV 스트리밍: 사용자 한 명씩 읽어 analyticsService에 전달
            //    (idIndex=0, nameIndex=1, ageIndex=2, scoreIndex=3)
            repository.streamAllUsers(inputStream, 0, 1, 2, 3, analyticsService::aggregate);

            // 4) 최종 통계 결과 출력
            UserStats stats = analyticsService.getStats();

            System.out.println("[대용량 CSV 통계 결과]");
            System.out.println("평균 나이: " + stats.getAverageAge());
            System.out.println("최연소 사용자 나이: " + stats.getMinAge());
            System.out.println("최고령 사용자 나이: " + stats.getMaxAge());
            System.out.println("90점 이상 사용자 수: " + stats.getHighScoreCount());
            System.out.println("'김'으로 시작하는 사용자 수: " + stats.getNamePrefixCount());

        } catch (IOException e) {
            System.err.println("파일 처리 중 오류 발생: " + e.getMessage());
            e.printStackTrace();
        }
    }
}

```

풀이 1과 같이 `sample_data.csv`를 `src/main/resources/`에 두고 프로젝트 루트에서 실행합니다.

```bash
mvn compile exec:java -Dexec.mainClass="dev.wonslab.ch05.csv.BigFileProcessingDomain"
# Gradle 프로젝트: app/build.gradle의 application { mainClass = '...' } 지정 후 ./gradlew run
```

```text
예상 결과
[대용량 CSV 통계 결과]
평균 나이: 32
최연소 사용자 나이: 18
최고령 사용자 나이: 52
90점 이상 사용자 수: 4
'김'으로 시작하는 사용자 수: 3
```

## 3. 형식별 파일 처리 실전문제

**🎯 목표**: 형식별 파일 처리를 실전 문제로 적용한다.

### 개요
이 문서는 `여러 형식의 파일 처리` 다음에 푸는 형식별 파일 처리 실전문제 모음입니다. CSV, Excel, JSON은 모두 파일이지만 읽는 방식과 도구와 실수 포인트가 다르므로, 형식별로 따로 연습하는 편이 좋습니다.

### CSV 파일 관련 연습문제
1. **문제 이름:** `부서별 CSV 필터링과 정렬`
  - **파일 이름:** `data.csv`
  - **데이터:** `id,name,age,department`
  - **요구사항:** 헤더를 건너뛰고 데이터를 읽은 뒤, 유효한 행만 객체로 변환하고 `Engineering` 부서만 필터링해 나이 오름차순으로 정렬한 뒤 `filtered_data.csv`로 저장
1. **문제 이름:** `CSV 헤더와 유효성 검사`
  - **파일 이름:** `data.csv`
  - **요구사항:** 필수 컬럼 수가 맞지 않거나 숫자 파싱에 실패하는 행은 건너뛰고, 건너뛴 행 수를 함께 출력
1. **문제 이름:** `대용량 CSV 집계`
  - **관련 문서:** 파일처리 실전연습문제-1(→ 2)
  - **요구사항:** 파일 전체를 메모리에 올리지 않고 한 줄씩 읽으면서 평균, 최솟값, 최댓값, 특정 조건 카운트를 누적

---

#### 엑셀 파일 관련 연습문제

일부 문제 이름 옆의 (완료)·(숙제) 표시는 원 수업 진행 당시의 상태 메모입니다. 구분 없이 모든 문제의 풀이가 3-1에 있습니다.

1. **문제 이름:** `엑셀 데이터 합산`
  - **파일 이름:** `sales_data.xlsx`
sales_data.xlsx

  - **데이터:** 각 열에 월별 매출 데이터가 포함된 테이블
  - **요구사항:** 월별 매출의 합계 계산
1. **문제 이름:** `특정 열의 데이터 필터링`
  - **파일 이름:** `employee_data.xlsx`
employee_data.xlsx

  - **데이터:** 직원 이름, 부서, 연봉 데이터 포함
  - **요구사항:** 연봉 5천만 원 이상인 직원 리스트 출력
1. **문제 이름:** `엑셀 데이터 정렬`
  - **파일 이름:** `students_scores.xlsx`
students_scores.xlsx

  - **데이터:** 학생 이름, 과목, 점수
  - **요구사항:** 점수를 기준으로 내림차순 정렬 후 상위 10명 출력
1. **문제 이름:** `특정 셀 값 변경` (완료)
  - **파일 이름:** `inventory.xlsx`
inventory.xlsx

  - **데이터:** 제품 이름, 수량, 가격
  - **요구사항:** 특정 제품의 수량을 100으로 수정 후 저장
1. **문제 이름:** `엑셀 데이터 통합`
  - **파일 이름:** `data1.xlsx`, `data2.xlsx`
data1.xlsx
data2.xlsx

  - **데이터:** 동일한 형식의 데이터가 포함된 두 파일
  - **요구사항:** 두 파일의 데이터를 통합해 새로운 엑셀 파일 생성
1. **문제 이름:** `조건에 맞는 셀 색상 변경`
  - **파일 이름:** `grades.xlsx`
grades.xlsx

  - **데이터:** 학생 이름, 과목, 점수
  - **요구사항:** 점수가 50점 미만인 셀의 배경색을 빨간색으로 변경
1. **문제 이름:** `엑셀 데이터 시각화` 
  - **파일 이름:** `monthly_sales.xlsx`
monthly_sales.xlsx

  - **데이터:** 월별 매출 데이터
  - **요구사항:** 매출 데이터를 바 차트로 시각화
1. **문제 이름: `빈 셀 채우기` (숙제)**
  - **파일 이름:** `survey_data.xlsx`
survey_data.xlsx

  - **데이터:** 설문 데이터, 일부 셀이 비어 있음
  - **요구사항:** 없음으로 표시된 셀을 "N/A"로 채운 후 저장
1. **문제 이름:** `다중 시트 데이터 처리` (숙제?)
  - **파일 이름:** `multi_sheet.xlsx`
multi_sheet.xlsx

  - **데이터:** 여러 시트에 부서별 데이터 포함
  - **요구사항:** 모든 시트 데이터를 하나로 병합해 새로운 시트 생성
1. **문제 이름: `엑셀 데이터 통계 분석` (숙제)**
  - **파일 이름:** `test_scores.xlsx`
test_scores.xlsx

  - **데이터:** 과목별 학생 점수
  - **요구사항:** 평균, 중간값, 최대값, 최소값 계산

---

#### JSON 파일 관련 연습문제
1. **문제 이름:** `JSON 데이터 키 검색`
  - **파일 이름:** `products.json`
products.json

  - **데이터:** 제품 ID, 이름, 가격 포함
  - **요구사항:** 특정 키(예: `price`)의 값을 출력
1. **문제 이름:** `특정 값 추출`
  - **파일 이름:** `users.json`
users.json

  - **데이터:** 사용자 이름, 나이, 이메일
  - **요구사항:** 나이가 30 이상인 사용자의 이메일 출력
1. **문제 이름:** `JSON 데이터 합산`
  - **파일 이름:** `sales.json`
sales.json

  - **데이터:** 월별 매출 데이터
  - **요구사항:** 매출 총합 계산
1. **문제 이름:** `중첩 JSON 데이터 탐색`
  - **파일 이름:** `organization.json`
organization.json

  - **데이터:** 조직, 부서, 직원 데이터 포함
  - **요구사항:** 특정 부서에 속한 직원의 이름 출력
1. **문제 이름:** `JSON 데이터 수정`
  - **파일 이름:** `inventory.json`
  - **데이터:** 제품 이름, 수량, 가격
  - **요구사항:** 특정 제품의 가격을 수정 후 저장
1. **문제 이름:** `JSON 데이터 병합`
  - **파일 이름:** `data1.json`, `data2.json`
data1.json
data2.json

  - **데이터:** 서로 다른 JSON 구조
  - **요구사항:** 데이터를 병합해 새로운 JSON 파일 생성
1. **문제 이름:** `JSON 데이터 정렬`
  - **파일 이름:** `movies.json`
movies.json

  - **데이터:** 영화 제목, 평점
  - **요구사항:** 평점을 기준으로 영화 데이터를 정렬
1. **문제 이름:** `JSON 데이터 시각화`
  - **파일 이름:** `population.json`
population.json

  - **데이터:** 국가별 인구 데이터
  - **요구사항:** 데이터를 막대그래프로 시각화
1. **문제 이름:** `특정 조건의 데이터 삭제`
  - **파일 이름:** `customers.json`
customers.json

  - **데이터:** 고객 이름, 나이, 주소
  - **요구사항:** 나이가 18 미만인 고객 데이터를 삭제 후 저장
1. **문제 이름:** `JSON 데이터에서 중복 제거`
  - **파일 이름:** `orders.json`
orders.json

  - **데이터:** 주문 ID, 제품, 수량
  - **요구사항:** 중복된 주문 ID 제거 후 저장

JSON 문제도 엑셀과 마찬가지로 1번부터 10번까지 모든 풀이가 다음 절(→ 3-1)에 문제 순서대로 실려 있습니다.

## 3-1. 형식별 파일 처리 실전문제 풀이

**🎯 목표**: 형식별 파일 처리 풀이를 확인한다.

#### 개요

이 문서는 `형식별 파일 처리 실전문제`의 풀이입니다. CSV, Excel, JSON을 같은 방식으로 읽지 않고, 형식마다 다른 도구와 책임 분리가 필요하다는 점을 코드로 확인하는 데 목적이 있습니다.

아래 코드는 단일 책임 원칙을 기준으로 각 작업의 책임을 독립적인 클래스로 나눠 구조화한 예시입니다.

이 풀이도 1장 1.2에서 만든 Maven/Gradle 프로젝트(`hello-java`)를 그대로 사용하고, 형식별로 `dev.wonslab.ch05.csv` / `dev.wonslab.ch05.excel` / `dev.wonslab.ch05.json` 패키지에 나눠 담습니다. 라이브러리는 세 가지를 씁니다 — 엑셀은 [[java-study-ch05]] 5.4에서 소개한 Apache POI, JSON은 Jackson(자바 객체와 JSON을 서로 변환해 주는 라이브러리로, Spring이 기본으로 쓰는 그 라이브러리입니다), 차트 문제(엑셀 7번·JSON 8번)는 JFreeChart(차트를 그려 이미지 파일로 저장해 주는 자바 라이브러리)입니다. 의존성을 먼저 추가합니다.

```xml
<!-- pom.xml -->
<dependency>
  <groupId>org.apache.poi</groupId>
  <artifactId>poi-ooxml</artifactId>
  <version>6.0.0</version>
</dependency>
<dependency>
  <groupId>com.fasterxml.jackson.core</groupId>
  <artifactId>jackson-databind</artifactId>
  <version>2.17.1</version>
</dependency>
<dependency>
  <groupId>org.jfree</groupId>
  <artifactId>jfreechart</artifactId>
  <version>1.5.4</version>
</dependency>
```

```groovy
// build.gradle
implementation 'org.apache.poi:poi-ooxml:6.0.0'
implementation 'com.fasterxml.jackson.core:jackson-databind:2.17.1'
implementation 'org.jfree:jfreechart:1.5.4'
```

> **버전 단서** — Apache POI 6.0.0은 Java 17 이상이 필요합니다(이 교재 기준 Java 21이면 문제없음, Java 8 환경이면 5.x에 머뭅니다). 이 풀이는 Spring 없는 순수 Java 프로젝트라 Jackson 2(`com.fasterxml.jackson.*`)를 직접 추가해 씁니다. Spring Boot 4 프로젝트는 Jackson 3이 기본이며 그룹·패키지가 `tools.jackson.*`으로 바뀌므로(애너테이션 패키지는 그대로), 이 코드를 Boot 4 프로젝트로 옮길 때는 import를 바꿔야 합니다. 라이브러리별 선택 기준과 Jackson 3 전환표는 [[java-appendix-libraries]]에 정리돼 있습니다.

데이터 파일(`data.csv`, `sales_data.xlsx`, `products.json` 등)은 프로젝트 루트(명령을 실행하는 디렉터리)에 둡니다. 실행 명령은 아래 한 가지 꼴이고, `-Dexec.mainClass` 값만 각 풀이의 public 클래스로 바꾸면 됩니다.

```bash
mvn compile exec:java -Dexec.mainClass="dev.wonslab.ch05.csv.CsvProcessor"
# Gradle 프로젝트: app/build.gradle의 application { mainClass = '...' } 지정 후 ./gradlew run
```

---

##### 실습 데이터 준비 (공용 샘플)

문제 절에는 데이터 파일 이름만 있고 내용이 없으므로, 아래 샘플을 기준으로 실습합니다. 이 절의 모든 `예상 결과`는 이 샘플로 실측한 출력입니다.

**CSV** — 아래 내용을 프로젝트 루트에 저장합니다.

**파일**: data.csv

```text
id,name,age,department
1,Kim,35,Engineering
2,Lee,28,Marketing
3,Park,41,Engineering
4,Choi,24,Sales
5,Jung,31,Engineering
6,Han,29,HR
```

**Excel** — xlsx는 손으로 쓸 수 없으므로, 엑셀(또는 구글 시트에서 xlsx로 내려받기)로 아래 표대로 만들어 프로젝트 루트에 저장합니다. 1행은 헤더, 숫자 칸은 숫자 셀로 입력합니다. 같은 표를 여러 파일이 공유합니다.

`sales_data.xlsx` · `monthly_sales.xlsx` (월별 매출):

| 월 | 매출 |
|----|------|
| 1월 | 1200000 |
| 2월 | 1350000 |
| 3월 | 980000 |
| 4월 | 1500000 |
| 5월 | 1100000 |
| 6월 | 1750000 |

`students_scores.xlsx` · `grades.xlsx` · `test_scores.xlsx` (학생 점수):

| 이름 | 과목 | 점수 |
|------|------|------|
| 김하늘 | 수학 | 88 |
| 이준 | 영어 | 92 |
| 박서준 | 수학 | 45 |
| 최유나 | 과학 | 77 |
| 정민재 | 영어 | 61 |
| 한지민 | 과학 | 95 |

`employee_data.xlsx` (직원):

| 이름 | 부서 | 연봉 |
|------|------|------|
| 김민수 | 개발 | 62000000 |
| 이서연 | 마케팅 | 48000000 |
| 박준호 | 개발 | 55000000 |
| 최지우 | 영업 | 43000000 |
| 정다은 | 인사 | 50000000 |

`inventory.xlsx` (재고):

| 제품 | 수량 | 가격 |
|------|------|------|
| 키보드 | 45 | 32000 |
| 모니터 | 12 | 210000 |
| 마우스 | 80 | 15000 |
| 노트북 | 7 | 1450000 |

`data1.xlsx` / `data2.xlsx` (통합용) — `data.csv`와 같은 형식으로, data1에는 1~3행(Kim·Lee·Park), data2에는 4~6행(Choi·Jung·Han)을 나눠 담습니다.

`survey_data.xlsx` (설문 — 빈 셀과 "없음" 문자열 포함):

| 응답자 | Q1 | Q2 |
|--------|----|----|
| A | 만족 | 없음 |
| B | (빈 셀) | 보통 |
| C | 불만 | 없음 |
| D | 만족 | (빈 셀) |

`multi_sheet.xlsx` (다중 시트) — 시트 "개발"에 김민수·박준호, 시트 "마케팅"에 이서연·최지우를 `이름 | 부서` 두 컬럼으로 담습니다.

**JSON** — 아래 내용을 각 파일명으로 프로젝트 루트에 저장합니다.

**파일**: products.json

```json
[
  { "id": 1, "name": "키보드", "price": 32000 },
  { "id": 2, "name": "모니터", "price": 210000 },
  { "id": 3, "name": "마우스", "price": 15000 }
]
```

**파일**: users.json

```json
[
  { "name": "김민수", "age": 34, "email": "minsu@example.com" },
  { "name": "이서연", "age": 27, "email": "seoyeon@example.com" },
  { "name": "박준호", "age": 41, "email": "junho@example.com" }
]
```

**파일**: sales.json

```json
{
  "monthlySales": [
    { "month": "1월", "sales": 1200000 },
    { "month": "2월", "sales": 1350000 },
    { "month": "3월", "sales": 980000 }
  ]
}
```

**파일**: organization.json

```json
{
  "departments": [
    { "name": "개발팀", "employees": [ { "name": "김민수" }, { "name": "박준호" } ] },
    { "name": "마케팅팀", "employees": [ { "name": "이서연" } ] }
  ]
}
```

**파일**: inventory.json

```json
[
  { "product": "키보드", "quantity": 45, "price": 32000 },
  { "product": "모니터", "quantity": 12, "price": 210000 },
  { "product": "마우스", "quantity": 80, "price": 15000 }
]
```

**파일**: data1.json

```json
[
  { "id": 1, "name": "Kim" },
  { "id": 2, "name": "Lee" }
]
```

**파일**: data2.json

```json
[
  { "id": 3, "name": "Park" },
  { "id": 4, "name": "Choi" }
]
```

**파일**: movies.json

```json
[
  { "title": "인셉션", "rating": 8.8 },
  { "title": "어바웃 타임", "rating": 7.8 },
  { "title": "기생충", "rating": 8.6 }
]
```

**파일**: population.json

```json
[
  { "country": "Korea", "population": 51740000 },
  { "country": "Japan", "population": 123290000 },
  { "country": "Vietnam", "population": 100350000 }
]
```

**파일**: customers.json

```json
[
  { "name": "김민수", "age": 34, "address": "서울" },
  { "name": "이서연", "age": 16, "address": "부산" },
  { "name": "박준호", "age": 22, "address": "대전" }
]
```

**파일**: orders.json

```json
[
  { "orderId": "A-001", "product": "키보드", "quantity": 2 },
  { "orderId": "A-002", "product": "마우스", "quantity": 1 },
  { "orderId": "A-001", "product": "키보드", "quantity": 2 }
]
```

---

##### CSV 파일 문제 풀이

1. 부서별 CSV 필터링과 정렬

**파일**: src/main/java/dev/wonslab/ch05/csv/CsvProcessor.java

```java
package dev.wonslab.ch05.csv;

import java.io.*;
import java.util.*;

public class CsvProcessor {
    record Employee(int id, String name, int age, String department) {}

    public static void main(String[] args) throws IOException {
        List<Employee> employees = readCsv("data.csv");
        List<Employee> filtered = employees.stream()
                .filter(employee -> employee.department().equalsIgnoreCase("Engineering"))
                .sorted(Comparator.comparingInt(Employee::age))
                .toList();
        writeCsv("filtered_data.csv", filtered);
        System.out.println("Engineering 부서 " + filtered.size() + "명을 filtered_data.csv에 저장했습니다.");
    }

    static List<Employee> readCsv(String filePath) throws IOException {
        List<Employee> result = new ArrayList<>();
        try (BufferedReader br = new BufferedReader(new FileReader(filePath))) {
            String line;
            boolean first = true;
            while ((line = br.readLine()) != null) {
                if (first) {
                    first = false;
                    continue;
                }
                String[] parts = line.split(",");
                if (parts.length == 4) {
                    result.add(new Employee(Integer.parseInt(parts[0]), parts[1], Integer.parseInt(parts[2]), parts[3]));
                }
            }
        }
        return result;
    }

    static void writeCsv(String filePath, List<Employee> employees) throws IOException {
        try (BufferedWriter bw = new BufferedWriter(new FileWriter(filePath))) {
            bw.write("id,name,age,department");
            bw.newLine();
            for (Employee employee : employees) {
                bw.write(employee.id() + "," + employee.name() + "," + employee.age() + "," + employee.department());
                bw.newLine();
            }
        }
    }
}
```

```text
예상 결과
Engineering 부서 3명을 filtered_data.csv에 저장했습니다.
```

생성된 `filtered_data.csv`는 나이 오름차순으로 정렬됩니다.

```text
id,name,age,department
5,Jung,31,Engineering
1,Kim,35,Engineering
3,Park,41,Engineering
```

해설

CSV 문제의 핵심은 포맷이 단순하다는 이유로 검증을 빼먹지 않는 것입니다. 헤더 처리, 컬럼 수 검증, 숫자 파싱 실패 대응까지 같이 봐야 실무 코드에 가까워집니다.

2. 대용량 CSV 집계

- 상세 풀이는 파일처리 실전연습문제-1 풀이 1(→ 2-1), 파일처리 실전연습문제-1 풀이 2(→ 2-2)를 함께 보면 됩니다.
---

##### 엑셀 파일 문제 (1 ~ 10)

엑셀 풀이는 모두 같은 꼴로 실행합니다. `-Dexec.mainClass`의 클래스명만 각 풀이의 public 클래스로 바꿉니다.

```bash
mvn compile exec:java -Dexec.mainClass="dev.wonslab.ch05.excel.ExcelSumProcessor"
# 2번 이후: EmployeeFilterProcessor, StudentScoreProcessor, InventoryUpdater, ExcelDataMerger,
#           GradeHighlighter, SalesVisualizer, SurveyDataCleaner, SurveyDataReplacer,
#           MultiSheetMerger, TestScoresAnalyzer
```

실행 시 `ERROR StatusLogger Log4j2 could not find a logging implementation` 경고가 먼저 찍힐 수 있는데, POI가 내는 무해한 경고이므로 무시해도 됩니다.

> **행 반복 기준 주의** — 아래 풀이 대부분은 `sheet.getPhysicalNumberOfRows()`를 반복 상한으로 씁니다. 이 값은 **비어 있지 않은 행의 개수**라서, 중간에 빈 행이 있으면 마지막 행 번호보다 작아져 뒤쪽 행을 놓치고 `getRow(i)`가 `null`을 돌려줍니다. 공용 샘플처럼 빈 행이 없는 파일에서는 결과가 같지만, 실제 파일을 다룰 때는 `for (int i = 1; i <= sheet.getLastRowNum(); i++)`로 돌고 `row == null`·`cell == null`을 먼저 확인합니다(5번·9번 풀이의 `copySheet`가 이 방식입니다).

---

##### 1. 엑셀 데이터 합산

**파일**: src/main/java/dev/wonslab/ch05/excel/ExcelSumProcessor.java

```java
package dev.wonslab.ch05.excel;

import org.apache.poi.ss.usermodel.*;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;

import java.io.FileInputStream;
import java.io.IOException;

public class ExcelSumProcessor {
    public static void main(String[] args) {
        ExcelSalesDataReader reader = new ExcelSalesDataReader();
        double totalSales = reader.calculateTotal("sales_data.xlsx");
        System.out.println("월별 매출 합계: " + totalSales);
    }
}

class ExcelSalesDataReader {
    public double calculateTotal(String filePath) {
        try (FileInputStream fis = new FileInputStream(filePath);
             Workbook workbook = new XSSFWorkbook(fis)) {
            Sheet sheet = workbook.getSheetAt(0);
            double total = 0;

            for (int i = 1; i < sheet.getPhysicalNumberOfRows(); i++) {
                Row row = sheet.getRow(i);
                total += row.getCell(1).getNumericCellValue();
            }
            return total;
        } catch (IOException e) {
            throw new RuntimeException("엑셀 파일 읽기 오류: " + e.getMessage());
        }
    }
}

```

```text
예상 결과
월별 매출 합계: 7880000.0
```

---

##### 2. 특정 열의 데이터 필터링

**파일**: src/main/java/dev/wonslab/ch05/excel/EmployeeFilterProcessor.java

```java
package dev.wonslab.ch05.excel;

import org.apache.poi.ss.usermodel.*;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;

import java.io.FileInputStream;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

public class EmployeeFilterProcessor {
    public static void main(String[] args) {
        EmployeeDataReader reader = new EmployeeDataReader();
        List<String> highSalaryEmployees = reader.filterBySalary("employee_data.xlsx", 50000000);
        System.out.println("연봉 5천만 원 이상 직원:");
        highSalaryEmployees.forEach(System.out::println);
    }
}

class EmployeeDataReader {
    public List<String> filterBySalary(String filePath, double minSalary) {
        try (FileInputStream fis = new FileInputStream(filePath);
             Workbook workbook = new XSSFWorkbook(fis)) {
            Sheet sheet = workbook.getSheetAt(0);
            List<String> result = new ArrayList<>();

            for (int i = 1; i < sheet.getPhysicalNumberOfRows(); i++) {
                Row row = sheet.getRow(i);
                double salary = row.getCell(2).getNumericCellValue();
                if (salary >= minSalary) {
                    result.add(row.getCell(0).getStringCellValue());
                }
            }
            return result;
        } catch (IOException e) {
            throw new RuntimeException("엑셀 파일 읽기 오류: " + e.getMessage());
        }
    }
}

```

```text
예상 결과
연봉 5천만 원 이상 직원:
김민수
박준호
정다은
```

---

##### 3. 엑셀 데이터 정렬

**파일**: src/main/java/dev/wonslab/ch05/excel/StudentScoreProcessor.java

```java
package dev.wonslab.ch05.excel;

import org.apache.poi.ss.usermodel.*;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;

import java.io.FileInputStream;
import java.io.IOException;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class StudentScoreProcessor {
    public static void main(String[] args) {
        StudentScoreReader reader = new StudentScoreReader();
        List<Student> topStudents = reader.getTopStudents("students_scores.xlsx", 10);
        System.out.println("상위 10명 학생 점수:");
        topStudents.forEach(System.out::println);
    }
}

class Student {
    private final String name;
    private final String subject;
    private final int score;

    public Student(String name, String subject, int score) {
        this.name = name;
        this.subject = subject;
        this.score = score;
    }

    public int getScore() {
        return score;
    }

    @Override
    public String toString() {
        return "이름: " + name + ", 과목: " + subject + ", 점수: " + score;
    }
}

class StudentScoreReader {
    public List<Student> getTopStudents(String filePath, int topCount) {
        try (FileInputStream fis = new FileInputStream(filePath);
             Workbook workbook = new XSSFWorkbook(fis)) {
            Sheet sheet = workbook.getSheetAt(0);
            List<Student> students = new ArrayList<>();

            for (int i = 1; i < sheet.getPhysicalNumberOfRows(); i++) {
                Row row = sheet.getRow(i);
                String name = row.getCell(0).getStringCellValue();
                String subject = row.getCell(1).getStringCellValue();
                int score = (int) row.getCell(2).getNumericCellValue();
                students.add(new Student(name, subject, score));
            }

            students.sort(Comparator.comparingInt(Student::getScore).reversed());
            return students.subList(0, Math.min(topCount, students.size()));
        } catch (IOException e) {
            throw new RuntimeException("엑셀 파일 읽기 오류: " + e.getMessage());
        }
    }
}

```

샘플 표는 6행뿐이므로 6명 전원이 내림차순으로 출력됩니다.

```text
예상 결과
상위 10명 학생 점수:
이름: 한지민, 과목: 과학, 점수: 95
이름: 이준, 과목: 영어, 점수: 92
이름: 김하늘, 과목: 수학, 점수: 88
이름: 최유나, 과목: 과학, 점수: 77
이름: 정민재, 과목: 영어, 점수: 61
이름: 박서준, 과목: 수학, 점수: 45
```

---

##### 4. 특정 셀 값 변경

**파일**: src/main/java/dev/wonslab/ch05/excel/InventoryUpdater.java

```java
package dev.wonslab.ch05.excel;

import org.apache.poi.ss.usermodel.*;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;

import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class InventoryUpdater {
    public static void main(String[] args) {
        String filePath = "inventory.xlsx";
        String productName = "모니터";
        int newQuantity = 100;

        InventoryDataModifier modifier = new InventoryDataModifier();
        modifier.updateQuantity(filePath, productName, newQuantity);

        System.out.println(productName + " 수량이 " + newQuantity + "으로 변경됨.");
    }
}

class InventoryDataModifier {
    public void updateQuantity(String filePath, String productName, int newQuantity) {
        try (FileInputStream fis = new FileInputStream(filePath);
             Workbook workbook = new XSSFWorkbook(fis)) {
            Sheet sheet = workbook.getSheetAt(0);

            for (int i = 1; i < sheet.getPhysicalNumberOfRows(); i++) {
                Row row = sheet.getRow(i);
                if (row.getCell(0).getStringCellValue().equals(productName)) {
                    row.getCell(1).setCellValue(newQuantity);
                    break;
                }
            }

            try (FileOutputStream fos = new FileOutputStream(filePath)) {
                workbook.write(fos);
            }
        } catch (IOException e) {
            throw new RuntimeException("엑셀 파일 수정 오류: " + e.getMessage());
        }
    }
}

```

```text
예상 결과
모니터 수량이 100으로 변경됨.
```

`inventory.xlsx`를 열어 모니터 행의 수량이 100으로 바뀌었으면 정상입니다.

---

##### 5. 엑셀 데이터 통합

**파일**: src/main/java/dev/wonslab/ch05/excel/ExcelDataMerger.java

```java
package dev.wonslab.ch05.excel;

import org.apache.poi.ss.usermodel.*;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;

import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class ExcelDataMerger {
    public static void main(String[] args) {
        String file1 = "data1.xlsx";
        String file2 = "data2.xlsx";
        String outputFile = "merged_data.xlsx";

        ExcelMerger merger = new ExcelMerger();
        merger.mergeExcelFiles(file1, file2, outputFile);

        System.out.println("엑셀 데이터가 병합되어 " + outputFile + "에 저장됨.");
    }
}

class ExcelMerger {
    public void mergeExcelFiles(String file1, String file2, String outputFile) {
        try (FileInputStream fis1 = new FileInputStream(file1);
             FileInputStream fis2 = new FileInputStream(file2);
             Workbook workbook1 = new XSSFWorkbook(fis1);
             Workbook workbook2 = new XSSFWorkbook(fis2);
             Workbook outputWorkbook = new XSSFWorkbook()) {

            Sheet sheet1 = workbook1.getSheetAt(0);
            Sheet sheet2 = workbook2.getSheetAt(0);
            Sheet outputSheet = outputWorkbook.createSheet("Merged Data");

            int rowCount = 0;
            rowCount = copySheet(sheet1, outputSheet, rowCount);
            copySheet(sheet2, outputSheet, rowCount);

            try (FileOutputStream fos = new FileOutputStream(outputFile)) {
                outputWorkbook.write(fos);
            }
        } catch (IOException e) {
            throw new RuntimeException("엑셀 파일 병합 오류: " + e.getMessage());
        }
    }

    private int copySheet(Sheet sourceSheet, Sheet targetSheet, int startRow) {
        for (int i = 0; i <= sourceSheet.getLastRowNum(); i++) {
            Row sourceRow = sourceSheet.getRow(i);
            if (sourceRow == null) continue;              // 빈 행은 null — 건너뜀
            Row targetRow = targetSheet.createRow(startRow++);

            for (int j = 0; j < sourceRow.getLastCellNum(); j++) {
                Cell sourceCell = sourceRow.getCell(j);
                if (sourceCell == null) continue;         // 빈 셀도 null — 건너뜀
                Cell targetCell = targetRow.createCell(j);

                switch (sourceCell.getCellType()) {
                    case STRING -> targetCell.setCellValue(sourceCell.getStringCellValue());
                    case NUMERIC -> targetCell.setCellValue(sourceCell.getNumericCellValue());
                    default -> targetCell.setCellValue(sourceCell.toString());
                }
            }
        }
        return startRow;
    }
}

```

```text
예상 결과
엑셀 데이터가 병합되어 merged_data.xlsx에 저장됨.
```

`merged_data.xlsx`가 생성되면 정상입니다. 두 파일의 헤더 행까지 그대로 복사되므로, 중간에 헤더가 한 번 더 나타납니다 — 헤더를 건너뛰는 처리는 직접 개선해 보세요.

---

##### 6. 조건에 맞는 셀 색상 변경

**파일**: src/main/java/dev/wonslab/ch05/excel/GradeHighlighter.java

```java
package dev.wonslab.ch05.excel;

import org.apache.poi.ss.usermodel.*;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;

import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class GradeHighlighter {
    public static void main(String[] args) {
        String filePath = "grades.xlsx";
        GradeCellModifier modifier = new GradeCellModifier();
        modifier.highlightLowScores(filePath, 50);
        System.out.println("점수 50점 미만 셀이 강조되었음.");
    }
}

class GradeCellModifier {
    public void highlightLowScores(String filePath, int threshold) {
        try (FileInputStream fis = new FileInputStream(filePath);
             Workbook workbook = new XSSFWorkbook(fis)) {
            Sheet sheet = workbook.getSheetAt(0);
            CellStyle style = workbook.createCellStyle();
            style.setFillForegroundColor(IndexedColors.RED.getIndex());
            style.setFillPattern(FillPatternType.SOLID_FOREGROUND);

            for (int i = 1; i < sheet.getPhysicalNumberOfRows(); i++) {
                Row row = sheet.getRow(i);
                Cell cell = row.getCell(2);
                if (cell.getCellType() == CellType.NUMERIC && cell.getNumericCellValue() < threshold) {
                    cell.setCellStyle(style);
                }
            }

            try (FileOutputStream fos = new FileOutputStream(filePath)) {
                workbook.write(fos);
            }
        } catch (IOException e) {
            throw new RuntimeException("엑셀 파일 수정 오류: " + e.getMessage());
        }
    }
}

```

```text
예상 결과
점수 50점 미만 셀이 강조되었음.
```

`grades.xlsx`를 열어 박서준(45점)의 점수 셀 배경이 빨간색이면 정상입니다.

---

##### 7. 엑셀 데이터 시각화

**파일**: src/main/java/dev/wonslab/ch05/excel/SalesVisualizer.java

```java
package dev.wonslab.ch05.excel;

import org.apache.poi.ss.usermodel.*;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;

import org.jfree.chart.ChartFactory;
import org.jfree.chart.ChartUtils;
import org.jfree.chart.JFreeChart;
import org.jfree.data.category.DefaultCategoryDataset;

import java.io.File;
import java.io.FileInputStream;
import java.io.IOException;

public class SalesVisualizer {
    public static void main(String[] args) {
        String filePath = "monthly_sales.xlsx";
        String chartPath = "sales_chart.png";

        SalesChartGenerator generator = new SalesChartGenerator();
        generator.generateBarChart(filePath, chartPath);

        System.out.println("차트가 " + chartPath + "에 저장되었음.");
    }
}

class SalesChartGenerator {
    public void generateBarChart(String filePath, String outputPath) {
        DefaultCategoryDataset dataset = new DefaultCategoryDataset();
        try (FileInputStream fis = new FileInputStream(filePath);
             Workbook workbook = new XSSFWorkbook(fis)) {
            Sheet sheet = workbook.getSheetAt(0);

            for (int i = 1; i < sheet.getPhysicalNumberOfRows(); i++) {
                Row row = sheet.getRow(i);
                String month = row.getCell(0).getStringCellValue();
                double sales = row.getCell(1).getNumericCellValue();
                dataset.addValue(sales, "Sales", month);
            }

            JFreeChart barChart = ChartFactory.createBarChart(
                    "Monthly Sales",
                    "Month",
                    "Sales",
                    dataset
            );

            ChartUtils.saveChartAsPNG(new File(outputPath), barChart, 800, 600);
        } catch (IOException e) {
            throw new RuntimeException("엑셀 읽기 또는 차트 생성 오류: " + e.getMessage());
        }
    }
}

```

```text
예상 결과
차트가 sales_chart.png에 저장되었음.
```

프로젝트 루트에 `sales_chart.png`(800x600 바 차트)가 생성되면 정상입니다.

---

##### 8. 빈 셀 채우기

**파일**: src/main/java/dev/wonslab/ch05/excel/SurveyDataCleaner.java

```java
package dev.wonslab.ch05.excel;

import org.apache.poi.ss.usermodel.*;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;

import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class SurveyDataCleaner {
    public static void main(String[] args) {
        String filePath = "survey_data.xlsx";

        SurveyCleaner cleaner = new SurveyCleaner();
        cleaner.fillEmptyCells(filePath, "N/A");

        System.out.println("빈 셀이 'N/A'로 채워졌음.");
    }
}

class SurveyCleaner {
    public void fillEmptyCells(String filePath, String filler) {
        try (FileInputStream fis = new FileInputStream(filePath);
             Workbook workbook = new XSSFWorkbook(fis)) {
            Sheet sheet = workbook.getSheetAt(0);

            for (int i = 1; i < sheet.getPhysicalNumberOfRows(); i++) {
                Row row = sheet.getRow(i);
                for (int j = 0; j < row.getPhysicalNumberOfCells(); j++) {
                    Cell cell = row.getCell(j);
                    if (cell == null || cell.getCellType() == CellType.BLANK) {
                        row.createCell(j).setCellValue(filler);
                    }
                }
            }

            try (FileOutputStream fos = new FileOutputStream(filePath)) {
                workbook.write(fos);
            }
        } catch (IOException e) {
            throw new RuntimeException("엑셀 파일 수정 오류: " + e.getMessage());
        }
    }
}
```

```text
예상 결과
빈 셀이 'N/A'로 채워졌음.
```

같은 문제의 변형으로, "없음"으로 적힌 셀을 "n/a"로 대체하는 풀이는 별도 파일로 둡니다.

**파일**: src/main/java/dev/wonslab/ch05/excel/SurveyDataReplacer.java

```java
package dev.wonslab.ch05.excel;

import org.apache.poi.ss.usermodel.*;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;

import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class SurveyDataReplacer {
    public static void main(String[] args) {
        String filePath = "survey_data.xlsx";

        SurveyReplacer replacer = new SurveyReplacer();
        replacer.replaceText(filePath, "없음", "n/a");

        System.out.println("'없음'이 'n/a'로 대체됨.");
    }
}

class SurveyReplacer {
    public void replaceText(String filePath, String target, String replacement) {
        try (FileInputStream fis = new FileInputStream(filePath);
             Workbook workbook = new XSSFWorkbook(fis)) {
            Sheet sheet = workbook.getSheetAt(0);

            for (int i = 1; i < sheet.getPhysicalNumberOfRows(); i++) {
                Row row = sheet.getRow(i);
                for (int j = 0; j < row.getPhysicalNumberOfCells(); j++) {
                    Cell cell = row.getCell(j);
                    if (cell != null && cell.getCellType() == CellType.STRING) {
                        if (cell.getStringCellValue().equals(target)) {
                            cell.setCellValue(replacement);
                        }
                    }
                }
            }

            try (FileOutputStream fos = new FileOutputStream(filePath)) {
                workbook.write(fos);
            }
        } catch (IOException e) {
            throw new RuntimeException("엑셀 파일 처리 오류: " + e.getMessage());
        }
    }
}

```

```text
예상 결과
'없음'이 'n/a'로 대체됨.
```

---

##### 9. 다중 시트 데이터 처리

**파일**: src/main/java/dev/wonslab/ch05/excel/MultiSheetMerger.java

```java
package dev.wonslab.ch05.excel;

import org.apache.poi.ss.usermodel.*;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;

import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class MultiSheetMerger {
    public static void main(String[] args) {
        String filePath = "multi_sheet.xlsx";
        String outputPath = "merged_sheets.xlsx";

        MultiSheetProcessor processor = new MultiSheetProcessor();
        processor.mergeSheets(filePath, outputPath);

        System.out.println("다중 시트 데이터가 병합되어 " + outputPath + "에 저장됨.");
    }
}

class MultiSheetProcessor {
    public void mergeSheets(String inputFilePath, String outputFilePath) {
        try (FileInputStream fis = new FileInputStream(inputFilePath);
             Workbook inputWorkbook = new XSSFWorkbook(fis);
             Workbook outputWorkbook = new XSSFWorkbook()) {

            Sheet outputSheet = outputWorkbook.createSheet("Merged Data");
            int rowCount = 0;

            for (int i = 0; i < inputWorkbook.getNumberOfSheets(); i++) {
                Sheet inputSheet = inputWorkbook.getSheetAt(i);
                rowCount = copySheet(inputSheet, outputSheet, rowCount);
            }

            try (FileOutputStream fos = new FileOutputStream(outputFilePath)) {
                outputWorkbook.write(fos);
            }
        } catch (IOException e) {
            throw new RuntimeException("엑셀 병합 오류: " + e.getMessage());
        }
    }

    private int copySheet(Sheet sourceSheet, Sheet targetSheet, int startRow) {
        for (int i = 0; i <= sourceSheet.getLastRowNum(); i++) {
            Row sourceRow = sourceSheet.getRow(i);
            if (sourceRow == null) continue;              // 빈 행은 null — 건너뜀
            Row targetRow = targetSheet.createRow(startRow++);

            for (int j = 0; j < sourceRow.getLastCellNum(); j++) {
                Cell sourceCell = sourceRow.getCell(j);
                if (sourceCell == null) continue;         // 빈 셀도 null — 건너뜀
                Cell targetCell = targetRow.createCell(j);

                switch (sourceCell.getCellType()) {
                    case STRING -> targetCell.setCellValue(sourceCell.getStringCellValue());
                    case NUMERIC -> targetCell.setCellValue(sourceCell.getNumericCellValue());
                    default -> targetCell.setCellValue(sourceCell.toString());
                }
            }
        }
        return startRow;
    }
}

```

```text
예상 결과
다중 시트 데이터가 병합되어 merged_sheets.xlsx에 저장됨.
```

`merged_sheets.xlsx`의 "Merged Data" 시트에 두 시트 내용이 이어 붙어 있으면 정상입니다.

---

##### 10. 엑셀 데이터 통계 분석

**파일**: src/main/java/dev/wonslab/ch05/excel/TestScoresAnalyzer.java

```java
package dev.wonslab.ch05.excel;

import org.apache.poi.ss.usermodel.*;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;

import java.io.FileInputStream;
import java.io.IOException;

public class TestScoresAnalyzer {
    public static void main(String[] args) {
        String filePath = "test_scores.xlsx";

        TestScoreProcessor processor = new TestScoreProcessor();
        processor.analyzeScores(filePath);
    }
}

class TestScoreProcessor {
    public void analyzeScores(String filePath) {
        try (FileInputStream fis = new FileInputStream(filePath);
             Workbook workbook = new XSSFWorkbook(fis)) {

            Sheet sheet = workbook.getSheetAt(0);
            double total = 0;
            double max = Double.MIN_VALUE;
            double min = Double.MAX_VALUE;
            int count = 0;

            for (int i = 1; i < sheet.getPhysicalNumberOfRows(); i++) {
                Row row = sheet.getRow(i);
                double score = row.getCell(2).getNumericCellValue();
                total += score;
                max = Math.max(max, score);
                min = Math.min(min, score);
                count++;
            }

            double average = total / count;
            System.out.println("평균 점수: " + average);
            System.out.println("최대 점수: " + max);
            System.out.println("최소 점수: " + min);
        } catch (IOException e) {
            throw new RuntimeException("엑셀 파일 읽기 오류: " + e.getMessage());
        }
    }
}

```

```text
예상 결과
평균 점수: 76.33333333333333
최대 점수: 95.0
최소 점수: 45.0
```

---

##### JSON 파일 문제 (1 ~ 10)

JSON 풀이도 실행 꼴은 같고, 클래스명만 바꿉니다. 각 데이터 클래스는 모든 필드에 getter를 두는데, Jackson이 private 필드를 직접 읽지 못해 getter가 없는 필드를 만나면 `Unrecognized field` 예외를 던지기 때문입니다.

```bash
mvn compile exec:java -Dexec.mainClass="dev.wonslab.ch05.json.ProductKeySearcher"
# 2번 이후: UserFilter, SalesSumCalculator, DepartmentEmployeeFinder, InventoryPriceUpdater,
#           JsonMerger, MovieSorter, PopulationVisualizer, CustomerDataCleaner, OrderDeduplicator
```

---

##### 1. JSON 데이터 키 검색

**파일**: src/main/java/dev/wonslab/ch05/json/ProductKeySearcher.java

```java
package dev.wonslab.ch05.json;

import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;

import java.io.File;
import java.io.IOException;
import java.util.List;

public class ProductKeySearcher {
    public static void main(String[] args) {
        String filePath = "products.json";

        ProductReader reader = new ProductReader();
        reader.printKeyValues(filePath, "price");
    }
}

class ProductReader {
    public void printKeyValues(String filePath, String key) {
        try {
            ObjectMapper mapper = new ObjectMapper();
            List<Product> products = mapper.readValue(new File(filePath), new TypeReference<>() {});

            System.out.println(key + " 값 목록:");
            products.forEach(product -> {
                if (key.equals("price")) {
                    System.out.println(product.getPrice());
                } else {
                    System.out.println("키가 유효하지 않음.");
                }
            });
        } catch (IOException e) {
            throw new RuntimeException("JSON 읽기 오류: " + e.getMessage());
        }
    }
}

class Product {
    private int id;
    private String name;
    private double price;

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public double getPrice() {
        return price;
    }
}

```

```text
예상 결과
price 값 목록:
32000.0
210000.0
15000.0
```

---

##### 2. 특정 값 추출

**파일**: src/main/java/dev/wonslab/ch05/json/UserFilter.java

```java
package dev.wonslab.ch05.json;

import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;

import java.io.File;
import java.io.IOException;
import java.util.List;

public class UserFilter {
    public static void main(String[] args) {
        String filePath = "users.json";

        UserReader reader = new UserReader();
        reader.filterByAge(filePath, 30);
    }
}

class UserReader {
    public void filterByAge(String filePath, int minAge) {
        try {
            ObjectMapper mapper = new ObjectMapper();
            List<JsonUser> users = mapper.readValue(new File(filePath), new TypeReference<>() {});

            System.out.println("나이 " + minAge + " 이상 사용자의 이메일:");
            users.stream()
                    .filter(user -> user.getAge() >= minAge)
                    .map(JsonUser::getEmail)
                    .forEach(System.out::println);
        } catch (IOException e) {
            throw new RuntimeException("JSON 읽기 오류: " + e.getMessage());
        }
    }
}

class JsonUser {
    private String name;
    private int age;
    private String email;

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }

    public String getEmail() {
        return email;
    }
}

```

```text
예상 결과
나이 30 이상 사용자의 이메일:
minsu@example.com
junho@example.com
```

---

##### 3. JSON 데이터 합산

**파일**: src/main/java/dev/wonslab/ch05/json/SalesSumCalculator.java

```java
package dev.wonslab.ch05.json;

import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;

import java.io.File;
import java.io.IOException;
import java.util.List;

public class SalesSumCalculator {
    public static void main(String[] args) {
        String filePath = "sales.json";

        JsonSalesDataReader reader = new JsonSalesDataReader();
        double totalSales = reader.calculateTotalSales(filePath);

        System.out.println("총 매출액: " + totalSales);
    }
}

class JsonSalesDataReader {
    public double calculateTotalSales(String filePath) {
        try {
            ObjectMapper mapper = new ObjectMapper();
            SalesData salesData = mapper.readValue(new File(filePath), SalesData.class);

            return salesData.getMonthlySales().stream()
                    .mapToDouble(MonthlySale::getSales)
                    .sum();
        } catch (IOException e) {
            throw new RuntimeException("JSON 읽기 오류: " + e.getMessage());
        }
    }
}

class SalesData {
    private List<MonthlySale> monthlySales;

    public List<MonthlySale> getMonthlySales() {
        return monthlySales;
    }
}

class MonthlySale {
    private String month;
    private double sales;

    public String getMonth() {
        return month;
    }

    public double getSales() {
        return sales;
    }
}

```

```text
예상 결과
총 매출액: 3530000.0
```

---

##### 4. 중첩 JSON 데이터 탐색

**파일**: src/main/java/dev/wonslab/ch05/json/DepartmentEmployeeFinder.java

```java
package dev.wonslab.ch05.json;

import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;

import java.io.File;
import java.io.IOException;
import java.util.List;

public class DepartmentEmployeeFinder {
    public static void main(String[] args) {
        String filePath = "organization.json";

        OrganizationReader reader = new OrganizationReader();
        reader.findEmployeesByDepartment(filePath, "개발팀");
    }
}

class OrganizationReader {
    public void findEmployeesByDepartment(String filePath, String departmentName) {
        try {
            ObjectMapper mapper = new ObjectMapper();
            Organization organization = mapper.readValue(new File(filePath), Organization.class);

            organization.getDepartments().stream()
                    .filter(department -> department.getName().equals(departmentName))
                    .flatMap(department -> department.getEmployees().stream())
                    .map(OrgEmployee::getName)
                    .forEach(System.out::println);
        } catch (IOException e) {
            throw new RuntimeException("JSON 읽기 오류: " + e.getMessage());
        }
    }
}

class Organization {
    private List<Department> departments;

    public List<Department> getDepartments() {
        return departments;
    }
}

class Department {
    private String name;
    private List<OrgEmployee> employees;

    public String getName() {
        return name;
    }

    public List<OrgEmployee> getEmployees() {
        return employees;
    }
}

class OrgEmployee {
    private String name;

    public String getName() {
        return name;
    }
}

```

```text
예상 결과
김민수
박준호
```

---

##### 5. JSON 데이터 수정

**파일**: src/main/java/dev/wonslab/ch05/json/InventoryPriceUpdater.java

```java
package dev.wonslab.ch05.json;

import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;

import java.io.File;
import java.io.IOException;
import java.util.List;

public class InventoryPriceUpdater {
    public static void main(String[] args) {
        String filePath = "inventory.json";

        InventoryModifier modifier = new InventoryModifier();
        modifier.updatePrice(filePath, "모니터", 150000);

        System.out.println("가격 수정 완료.");
    }
}

class InventoryModifier {
    public void updatePrice(String filePath, String productName, double newPrice) {
        try {
            ObjectMapper mapper = new ObjectMapper();
            List<InventoryProduct> inventory = mapper.readValue(new File(filePath), new TypeReference<>() {});

            inventory.stream()
                    .filter(product -> product.getProduct().equals(productName))
                    .forEach(product -> product.setPrice(newPrice));

            mapper.writeValue(new File(filePath), inventory);
        } catch (IOException e) {
            throw new RuntimeException("JSON 수정 오류: " + e.getMessage());
        }
    }
}

class InventoryProduct {
    private String product;
    private int quantity;
    private double price;

    public String getProduct() {
        return product;
    }

    public int getQuantity() {
        return quantity;
    }

    public double getPrice() {
        return price;
    }

    public void setPrice(double price) {
        this.price = price;
    }
}

```

```text
예상 결과
가격 수정 완료.
```

`inventory.json`을 다시 열어 모니터의 price가 150000.0으로 바뀌었으면 정상입니다.

---

##### 6. JSON 데이터 병합

**파일**: src/main/java/dev/wonslab/ch05/json/JsonMerger.java

```java
package dev.wonslab.ch05.json;

import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;

import java.io.File;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

public class JsonMerger {
    public static void main(String[] args) {
        String file1 = "data1.json";
        String file2 = "data2.json";
        String outputFile = "merged_data.json";

        JsonDataMerger merger = new JsonDataMerger();
        merger.mergeJsonFiles(file1, file2, outputFile);

        System.out.println("JSON 파일 병합 완료: " + outputFile);
    }
}

class JsonDataMerger {
    public void mergeJsonFiles(String file1, String file2, String outputFile) {
        try {
            ObjectMapper mapper = new ObjectMapper();
            List<Object> data1 = mapper.readValue(new File(file1), new TypeReference<>() {});
            List<Object> data2 = mapper.readValue(new File(file2), new TypeReference<>() {});

            List<Object> mergedData = new ArrayList<>(data1);
            mergedData.addAll(data2);

            mapper.writeValue(new File(outputFile), mergedData);
        } catch (IOException e) {
            throw new RuntimeException("JSON 병합 오류: " + e.getMessage());
        }
    }
}

```

```text
예상 결과
JSON 파일 병합 완료: merged_data.json
```

`merged_data.json`에 두 파일의 항목 4개가 모두 들어 있으면 정상입니다.

---

##### 7. JSON 데이터 정렬

**파일**: src/main/java/dev/wonslab/ch05/json/MovieSorter.java

```java
package dev.wonslab.ch05.json;

import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;

import java.io.File;
import java.io.IOException;
import java.util.List;
import java.util.stream.Collectors;

public class MovieSorter {
    public static void main(String[] args) {
        String filePath = "movies.json";

        MovieSorterProcessor processor = new MovieSorterProcessor();
        List<Movie> sortedMovies = processor.sortMoviesByRating(filePath);

        System.out.println("평점 정렬된 영화:");
        sortedMovies.forEach(System.out::println);
    }
}

class MovieSorterProcessor {
    public List<Movie> sortMoviesByRating(String filePath) {
        try {
            ObjectMapper mapper = new ObjectMapper();
            List<Movie> movies = mapper.readValue(new File(filePath), new TypeReference<>() {});

            return movies.stream()
                    .sorted((m1, m2) -> Double.compare(m2.getRating(), m1.getRating()))
                    .collect(Collectors.toList());
        } catch (IOException e) {
            throw new RuntimeException("JSON 읽기 오류: " + e.getMessage());
        }
    }
}

class Movie {
    private String title;
    private double rating;

    public String getTitle() {
        return title;
    }

    public double getRating() {
        return rating;
    }

    @Override
    public String toString() {
        return "영화 제목: " + title + ", 평점: " + rating;
    }
}

```

```text
예상 결과
평점 정렬된 영화:
영화 제목: 인셉션, 평점: 8.8
영화 제목: 기생충, 평점: 8.6
영화 제목: 어바웃 타임, 평점: 7.8
```

---

##### 8. JSON 데이터 시각화

**파일**: src/main/java/dev/wonslab/ch05/json/PopulationVisualizer.java

```java
package dev.wonslab.ch05.json;

import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.jfree.chart.ChartFactory;
import org.jfree.chart.ChartUtils;
import org.jfree.chart.JFreeChart;
import org.jfree.data.category.DefaultCategoryDataset;

import java.io.File;
import java.io.IOException;
import java.util.List;

public class PopulationVisualizer {
    public static void main(String[] args) {
        String filePath = "population.json";
        String chartPath = "population_chart.png";

        PopulationChartGenerator generator = new PopulationChartGenerator();
        generator.generateBarChart(filePath, chartPath);

        System.out.println("인구 차트가 " + chartPath + "에 저장됨.");
    }
}

class PopulationChartGenerator {
    public void generateBarChart(String filePath, String chartPath) {
        DefaultCategoryDataset dataset = new DefaultCategoryDataset();

        try {
            ObjectMapper mapper = new ObjectMapper();
            List<Country> countries = mapper.readValue(new File(filePath), new TypeReference<>() {});

            for (Country country : countries) {
                dataset.addValue(country.getPopulation(), "Population", country.getCountry());
            }

            JFreeChart barChart = ChartFactory.createBarChart(
                    "Country Population",
                    "Country",
                    "Population",
                    dataset
            );

            ChartUtils.saveChartAsPNG(new File(chartPath), barChart, 800, 600);
        } catch (IOException e) {
            throw new RuntimeException("JSON 읽기 또는 차트 생성 오류: " + e.getMessage());
        }
    }
}

class Country {
    private String country;
    private int population;

    public String getCountry() {
        return country;
    }

    public int getPopulation() {
        return population;
    }
}

```

```text
예상 결과
인구 차트가 population_chart.png에 저장됨.
```

프로젝트 루트에 `population_chart.png`가 생성되면 정상입니다.

---

##### 9. 특정 조건의 데이터 삭제

**파일**: src/main/java/dev/wonslab/ch05/json/CustomerDataCleaner.java

```java
package dev.wonslab.ch05.json;

import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;

import java.io.File;
import java.io.IOException;
import java.util.List;
import java.util.stream.Collectors;

public class CustomerDataCleaner {
    public static void main(String[] args) {
        String filePath = "customers.json";
        String outputFilePath = "filtered_customers.json";

        CustomerFilter filter = new CustomerFilter();
        filter.removeUnderageCustomers(filePath, outputFilePath, 18);

        System.out.println("18세 미만 고객 제거 완료. 결과는 " + outputFilePath + "에 저장됨.");
    }
}

class CustomerFilter {
    public void removeUnderageCustomers(String filePath, String outputFilePath, int minAge) {
        try {
            ObjectMapper mapper = new ObjectMapper();
            List<Customer> customers = mapper.readValue(new File(filePath), new TypeReference<>() {});

            List<Customer> filteredCustomers = customers.stream()
                    .filter(customer -> customer.getAge() >= minAge)
                    .collect(Collectors.toList());

            mapper.writeValue(new File(outputFilePath), filteredCustomers);
        } catch (IOException e) {
            throw new RuntimeException("JSON 처리 오류: " + e.getMessage());
        }
    }
}

class Customer {
    private String name;
    private int age;
    private String address;

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }

    public String getAddress() {
        return address;
    }

    @Override
    public String toString() {
        return "이름: " + name + ", 나이: " + age + ", 주소: " + address;
    }
}

```

```text
예상 결과
18세 미만 고객 제거 완료. 결과는 filtered_customers.json에 저장됨.
```

`filtered_customers.json`에 김민수·박준호만 남아 있으면 정상입니다.

---

##### 10. JSON 데이터에서 중복 제거

**파일**: src/main/java/dev/wonslab/ch05/json/OrderDeduplicator.java

```java
package dev.wonslab.ch05.json;

import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;

import java.io.File;
import java.io.IOException;
import java.util.HashSet;
import java.util.List;
import java.util.Set;
import java.util.stream.Collectors;

public class OrderDeduplicator {
    public static void main(String[] args) {
        String filePath = "orders.json";
        String outputFilePath = "deduplicated_orders.json";

        OrderFilter filter = new OrderFilter();
        filter.removeDuplicateOrders(filePath, outputFilePath);

        System.out.println("중복된 주문 제거 완료. 결과는 " + outputFilePath + "에 저장됨.");
    }
}

class OrderFilter {
    public void removeDuplicateOrders(String filePath, String outputFilePath) {
        try {
            ObjectMapper mapper = new ObjectMapper();
            List<Order> orders = mapper.readValue(new File(filePath), new TypeReference<>() {});

            Set<String> uniqueOrderIds = new HashSet<>();
            List<Order> deduplicatedOrders = orders.stream()
                    .filter(order -> uniqueOrderIds.add(order.getOrderId()))
                    .collect(Collectors.toList());

            mapper.writeValue(new File(outputFilePath), deduplicatedOrders);
        } catch (IOException e) {
            throw new RuntimeException("JSON 처리 오류: " + e.getMessage());
        }
    }
}

class Order {
    private String orderId;
    private String product;
    private int quantity;

    public String getOrderId() {
        return orderId;
    }

    public String getProduct() {
        return product;
    }

    public int getQuantity() {
        return quantity;
    }

    @Override
    public String toString() {
        return "주문 ID: " + orderId + ", 제품: " + product + ", 수량: " + quantity;
    }
}

```

```text
예상 결과
중복된 주문 제거 완료. 결과는 deduplicated_orders.json에 저장됨.
```

`deduplicated_orders.json`에 A-001이 한 번만 남아 주문 2건이 있으면 정상입니다.

---

##### 주요 원칙 적용 설명

위 풀이들이 공통으로 지킨 설계 기준을 정리합니다.

1. **단일 책임 원칙 (SRP)**: 각 풀이에서 실행 진입점(main)과 실제 처리 로직을 별도 클래스(`ProductReader`, `SurveyCleaner` 등)로 나눠, 한 클래스가 한 가지 이유로만 바뀌게 했습니다.
1. **확장성**: 검색 키, 필터 기준값, 채움 문자열 같은 조건을 메서드 파라미터로 받아, 요구사항이 바뀌어도 호출부만 고치면 되게 했습니다. 새 형식의 문제가 늘어나면 기존 클래스를 수정하지 않고 새 처리 클래스를 추가하는 방식으로 확장합니다.
1. **재사용성**: 데이터 클래스(`Product`, `User` 등)와 읽기·쓰기 로직을 분리해, 같은 데이터 구조를 여러 문제에서 반복해 쓸 수 있게 했습니다.

---

##### 자주 나는 에러 → 원인

실습 중 막히면 아래부터 확인합니다.

| 증상 | 원인 확인 |
|------|----------|
| `NoClassDefFoundError: org/apache/poi/...` · `com/fasterxml/jackson/...` · `org/jfree/...` | POI·Jackson·JFreeChart 의존성을 pom.xml/build.gradle에 추가했는지, 추가 후 다시 빌드(`mvn compile`)했는지 확인합니다. |
| `FileNotFoundException: data.csv` 등 데이터 파일을 못 찾음 | 명령을 실행하는 작업 디렉터리가 프로젝트 루트인지, 데이터 파일을 그 위치에 두었는지 확인합니다. 2번 문제 풀이의 `sample_data.csv`만 예외로 `src/main/resources/`에 둡니다. |
| 출력에서 한글이 깨짐 | 터미널·소스 파일 인코딩이 UTF-8인지 확인하고, 필요하면 `MAVEN_OPTS=-Dfile.encoding=UTF-8`을 지정해 실행합니다. |
| `mvn exec:java`에서 `ClassNotFoundException` | `compile` 없이 실행하지 않았는지(`mvn compile exec:java`), `-Dexec.mainClass`의 패키지 경로(`dev.wonslab.ch05.csv/excel/json`)에 오타가 없는지 확인합니다. |
| `ERROR StatusLogger Log4j2 could not find a logging implementation` | POI가 내는 무해한 경고입니다. 없애려면 `log4j-core` 의존성을 추가하고, 실습에서는 무시해도 됩니다. |
| Jackson `Unrecognized field "..." not marked as ignorable` | 데이터 클래스에 그 필드의 getter가 없어서입니다. Jackson은 private 필드를 직접 읽지 못하므로 모든 필드에 getter를 두거나 클래스에 `@JsonIgnoreProperties(ignoreUnknown = true)`를 붙입니다. |

---

## 관련 페이지

- [[java-study-ch05]] — 입출력과 네트워크 (이 실습의 본문)
- [[guide-java-practice-core-drills]] — Java Core 연습문제 (2장·3장)
- [[guide-java-practice-core]] — 실습 과제 1 — 주문 처리 콘솔 앱
- [[java-appendix-libraries]] — 라이브러리 선택 기준과 Jackson 3 전환표
