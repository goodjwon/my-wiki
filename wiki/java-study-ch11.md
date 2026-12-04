---
title: "Java 스터디 — 부록 안내"
type: source
tags: [java, study, ch11]
sources: [java-study/java-study-ch11-부록.md]
created: 2026-04-18
updated: 2026-12-04
---

# 부록 안내

## 🎯 이 장에서 배우는 것

- 본문 밖에서 찾아보는 부록(애너테이션·JPA 문제·라이브러리·용어·면접·CS 기초·도구)의 위치 파악
- 장별 연습문제·미니 프로젝트를 모은 실습 페이지로 이동
- 레거시 자료(JSP·서블릿)와 현재 교재 기준을 구분

**단계**: 3단계 — 고급·품질 · **앞 장**: [[java-study-ch10]] · **학습 경로**: [[guide-java-learning-path]]

> **따라 하는 법**: 처음부터 정독하지 않는다. 막히는 주제가 생겼을 때 아래 표에서 필요한 페이지로만 이동하고, 마무리로 [[guide-java-mini-projects]]의 토이프로젝트 하나를 README까지 완성한다.

---

## 11.1 언제 무엇을 보면 되는가

이 페이지는 책 본문 밖에서 찾아보는 참고 자료와 실습 페이지를 한곳에 묶어 둔 안내 페이지입니다. 본문 흐름을 끊지 않기 위해 부록·실습·보관 페이지로 분리했고, 막히는 지점이 생길 때만 필요한 페이지를 골라 보는 방식으로 사용합니다.

### 부록 — 찾아보는 자료

| 이럴 때 | 볼 페이지 |
|---------|-----------|
| Spring·JPA·테스트·Lombok 애너테이션의 뜻과 자주 하는 실수를 확인할 때 | 부록 A. [[java-appendix-annotations]] |
| JPA·Hibernate·트랜잭션 오류를 증상(로그)에서 원인·해결로 찾아갈 때 | 부록 B. [[java-appendix-jpa-problems]] |
| 분야별로 어떤 라이브러리를 쓰고 Gradle 의존성을 어떻게 적는지 볼 때 | 부록 C. [[java-appendix-libraries]] |
| Spring Security 용어가 헷갈리거나, 면접형 질문으로 빠르게 점검할 때 | 부록 D. [[java-appendix-terms-interview]] |
| JVM·메모리·CPU, 소켓·HTTP·DNS·TLS 같은 CS 기초가 막힐 때 | 부록 E. [[java-appendix-cs-basics]] |
| Git 사용, 이슈·브랜치·커밋·라벨·Projects 흐름이 헷갈리거나 결과물을 포트폴리오로 정리할 때 | 부록 F. [[java-appendix-dev-tools]] |
| 과제 2를 Docker 이미지로 만들어 서버에 배포하고, 컨테이너 상태·로그·헬스를 확인할 때 | 부록 G. [[java-appendix-docker]] |
| 테스트·이미지 빌드·승인·프로덕션 배포를 Jenkins와 GitHub·GitLab webhook으로 자동화할 때 | 부록 H. [[java-appendix-jenkins-cicd]] |

### 실습 — 직접 해 보는 자료

| 이럴 때 | 볼 페이지 |
|---------|-----------|
| 요구사항·DB·객체 모델링을 묶어 토이프로젝트를 끝까지 만들어 볼 때 | [[guide-java-mini-projects]] |
| 2·3장 객체지향·제어문·알고리즘·함수형 연습문제를 풀 때 | [[guide-java-practice-core-drills]] |
| 파일·입출력(CSV·엑셀·JSON) 설계 문제를 풀 때 | [[guide-java-practice-io-files]] |
| 7장을 읽은 뒤 DB 설계 시나리오와 SQL 연습문제를 풀 때 | [[guide-java-practice-sql]] |
| 10장 JVM·메모리·GC 내용을 문제와 프로젝트로 굳힐 때 | [[guide-java-practice-jvm-workbook]] |

### 심화·참고

| 이럴 때 | 볼 페이지 |
|---------|-----------|
| 7장 Querydsl 요약을 넘어 실전 구성 전체를 볼 때 | [[guide-java-querydsl-deep-dive]] |
| 외장 Tomcat 설치·설정과 Spring Boot WAR 배포 절차가 필요할 때 | [[guide-java-tomcat-war-deploy]] |

### 보관 — 레거시 자료

| 이럴 때 | 볼 페이지 |
|---------|-----------|
| JSP와 서버 렌더링의 옛 구조(Model 1·서블릿)를 비교하고 싶을 때 | [[java-legacy-jsp-servlet]] |

스레드·`synchronized`·`interrupt`·`BlockingQueue` 흐름은 [[java-study-ch10]]의 10.3 동시성 기초로, DBMS·RDBMS·트랜잭션·시스템 카탈로그 개요는 [[java-study-ch07]]로 옮겼습니다.

### 한 줄 정리

이 페이지는 책 전체를 받쳐 주는 부록·실습·보관 자료로 가는 안내판입니다.

## 관련 페이지

- [[guide-java-learning-path]] — Java 스터디 전체 학습 경로
- [[java-study-ch10]] — 앞 장: JVM과 성능
