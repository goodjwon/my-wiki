---
title: "부록 F. Git·GitHub·포트폴리오"
type: synthesis
tags: [java, git, github, portfolio, collaboration, appendix]
sources:
  - wiki/java-study-ch11.md
  - java-study/java-study-ch11-부록.md
created: 2026-12-04
updated: 2026-12-04
description: "Git 첫 커밋·푸시, GitHub 이슈·브랜치·커밋 작업 순서, 포트폴리오 정리 기준을 모은 도구 부록입니다."
---

# 부록 F. Git·GitHub·포트폴리오

> 실습 결과물을 버전 관리하고 GitHub에 올려 포트폴리오로 정리할 때 보는 부록입니다. 1절 Git 기초로 첫 커밋·푸시를 끝내고, 2절로 이슈·브랜치·커밋 흐름을 잡은 뒤, [[guide-java-mini-projects]]의 결과물을 3절 기준으로 정리합니다.

## 1. Git 기초

### 개요
이 문서는 Git을 처음 쓰는 학습자를 위한 기초 실습 가이드입니다. 책 본문이 아니라 부록 참고 자료이며, 로컬 저장소 생성, 첫 커밋, 원격 저장소 연결, SSH 설정까지 한 번에 따라 해보는 데 목적이 있습니다.

### 이 문서를 언제 보는가
- Java 문법보다 협업 도구가 먼저 막힐 때
- 토이프로젝트 결과물을 GitHub에 올리고 싶을 때
- 브랜치 전략보다 먼저 `init`, `add`, `commit`, `push` 흐름이 필요할 때

### 목표
- 로컬 저장소를 만들고 변경 사항을 커밋할 수 있습니다.
- GitHub 원격 저장소를 연결하고 `main` 브랜치로 푸시할 수 있습니다.
- 장기적으로는 비밀번호 대신 SSH 인증을 기본으로 사용합니다.

### 가장 짧은 실습 흐름

#### 1. 저장소 초기화
```bash
git init
```
```text
예상 결과
현재 디렉터리에 `.git` 디렉터리가 생성된다.
`Initialized empty Git repository ...` 형태의 안내 메시지가 출력된다.
```

#### 2. 파일 추가와 첫 커밋
```bash
echo "# My First Git Project" > README.md
git add README.md
git commit -m "feat: initial commit"
```
```text
예상 결과
`git add` 후 `git status`를 보면 `README.md`가 staged 상태로 보인다.
`git commit` 후에는 첫 커밋 해시와 커밋 메시지가 출력된다.
```

#### 3. 기본 브랜치 이름 정리
```bash
git branch -M main
```
```text
예상 결과
현재 브랜치 이름이 `main`으로 바뀐다.
이미 `main`이면 눈에 띄는 변화 없이 유지된다.
```

#### 4. 원격 저장소 연결
```bash
git remote add origin https://github.com/your_username/my-first-git-project.git
```
```text
예상 결과
`git remote -v`를 실행하면 `origin`이 등록된 것을 확인할 수 있다.
같은 이름의 원격이 이미 있으면 중복 등록 오류가 난다.
```

#### 5. 첫 푸시
```bash
git push -u origin main
```
```text
예상 결과
원격 저장소에 첫 커밋이 업로드된다.
이후에는 `git push`만으로 같은 브랜치에 푸시할 수 있다.
인증이 되지 않으면 HTTPS 토큰 또는 SSH 설정을 먼저 확인해야 한다.
```

### 인증 방식

#### HTTPS
- GitHub 계정 비밀번호로는 푸시할 수 없습니다.
- HTTPS를 쓸 경우 Personal Access Token을 사용합니다.

#### SSH
- 학습과 실무 모두 SSH를 기본값으로 두는 편이 안정적입니다.
- 공개 키를 GitHub에 등록한 뒤 SSH 주소로 원격 저장소를 연결합니다.

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
ssh-add ~/.ssh/id_ed25519
```
```bash
git remote set-url origin git@github.com:your_username/my-first-git-project.git
```
```text
예상 결과
`ssh -T git@github.com`이 정상 동작하면 이후 푸시에서 브라우저 인증 없이 연결된다.
원격 주소를 다시 보면 `https://` 대신 `git@github.com:` 형태로 바뀐다.
```

### 꼭 알아둘 명령
- 상태 확인: `git status`
- 변경 이력 확인: `git log --oneline`
- 원격 저장소 확인: `git remote -v`
- 현재 브랜치 확인: `git branch`

### 이 문서를 본 뒤 바로 할 일
1. 토이프로젝트 디렉터리 하나를 정해 `git init`을 직접 해 봅니다.
1. `README.md`를 만들고 첫 커밋까지 완료합니다.
1. GitHub 원격 저장소를 연결하고 `push`까지 끝냅니다.

### 정리
이 문서는 Git 전체를 설명하는 문서가 아니라, 토이프로젝트 결과물을 안전하게 버전 관리하고 GitHub에 올리는 최소 흐름을 빠르게 익히기 위한 부록입니다.

### 한 줄 정리
이 문서는 로컬 작업을 GitHub 원격 저장소에 안전하게 올리는 최소 Git 실습 가이드입니다.

### ✏️ Git 기초 직접 해보기

새 저장소에서 브랜치를 파고 커밋한 뒤 main에 병합해 보라.

!!! example "실습 순서"

    1. **저장소 준비** — 아무 위치에 연습용 디렉터리 `git-practice`를 만들고 `git init`으로 시작합니다. `README.md`를 만들어 첫 커밋(`git add . && git commit -m "first commit"`)까지 남깁니다.
    2. **브랜치 생성** — `git switch -c feature/practice`로 새 브랜치로 이동합니다.
    3. **커밋** — `README.md`에 한 줄을 추가하고 `git add . && git commit -m "add line"`으로 커밋합니다.
    4. **병합** — `git switch main`(또는 `master`)으로 돌아와 `git merge feature/practice`를 실행합니다.
    5. **확인** — `git log --oneline --graph`로 브랜치 커밋이 main에 합쳐졌는지 확인합니다.

## 2. GitHub 작업 순서 가이드

### 개요

이 문서는 **초중급 Java 개발자**가 GitHub 기반으로 개인 프로젝트나 소규모 팀 프로젝트를 운영할 때 필요한 최소 작업 흐름을 정리한 가이드입니다. 목표는 도구를 많이 쓰는 것이 아니라, 작업 단위를 예측 가능하게 만드는 것입니다.

### 왜 중요한가

코드는 잘 작성해도 작업 기록이 남지 않으면 협업과 회고가 어려워집니다. 특히 Spring 프로젝트처럼 기능, 테스트, 리팩터링이 함께 움직이는 저장소에서는 이슈, 브랜치, 커밋 흐름이 일정해야 변경 이력을 읽기 쉬워집니다.

### 대상 독자

- 혼자 프로젝트를 진행하지만 기록을 남기고 싶은 개발자
- 이슈, 브랜치, 커밋 흐름을 한 번 정리하고 싶은 개발자
- GitHub Projects까지는 아니어도 기본 운영 체계를 잡고 싶은 개발자
### 전체 흐름

1. 라벨을 정리합니다.
1. 마일스톤을 생성합니다.
1. 이슈 템플릿을 준비합니다.
1. 작업 이슈를 등록합니다.
1. 브랜치를 분기하고 작업합니다.
1. 커밋과 푸시로 작업 단위를 남깁니다.
### 1. 라벨 정리

처음부터 라벨을 많이 만들 필요는 없습니다. 라벨은 작업을 보기 좋게 만드는 도구이지, 관리 부담을 늘리는 도구가 아니어야 합니다.

#### 추천 라벨

- `feature`
- `bug`
- `docs`
- `refactor`
- `priority-high`
- `priority-medium`
- `priority-low`
- `status-todo`
- `status-in-progress`
- `status-done`
### 2. 마일스톤 생성

마일스톤은 큰 묶음의 목표를 표현하는 용도로만 씁니다. 스프린트, 버전, 기능 묶음을 식별하는 데 충분하면 됩니다.

```text
제목: 회원 관리 시스템 v1.0
설명: 회원 CRUD 기능 완성
마감일: 2주 후
```

### 3. 이슈 템플릿 준비

기능 개발용 템플릿 하나만 잘 만들어도 반복 작업이 훨씬 쉬워집니다.

```markdown
## 기능 개요
- 기능명:
- 우선순위:
- 예상 작업 시간:

## 요구사항
- [ ]

## 구현 내용
- 엔드포인트:
- 요청/응답:
- 수정 대상 파일:

## 완료 조건
- [ ] 기능 구현 완료
- [ ] 테스트 코드 작성
- [ ] API 동작 확인
```

### 4. 작업 이슈 등록

준비한 템플릿으로 이슈를 만들 때, 제목·라벨·마일스톤은 아래처럼 함께 지정합니다.

```text
제목: [FEATURE] 회원 단건 조회 API 구현
라벨: feature, priority-high, status-todo
마일스톤: 회원 관리 시스템 v1.0
```

이슈에는 구현 목적, 요구사항, 테스트 포인트가 드러나면 충분합니다. 너무 긴 설계 문서를 붙이기보다, 작업 단위를 명확히 보이게 하는 편이 낫습니다.

### 5. 브랜치 분기

```bash
git checkout -b feature/member-find-one
```

브랜치 이름은 작업 내용을 바로 알 수 있게 짓는 편이 좋습니다. 브랜치명만 보고도 어떤 변경인지 유추할 수 있어야 이후 관리가 쉬워집니다.

### 6. 커밋과 푸시

```bash
git add .
git commit -m "feat: 회원 단건 조회 API 구현"
git push origin feature/member-find-one
```

커밋 메시지는 작업 단위를 설명해야 하고, 푸시는 너무 큰 덩어리가 되지 않게 나누는 편이 좋습니다.

### 7. 라벨은 최소한으로 시작한다

라벨은 복잡한 분류 체계를 만드는 도구가 아니라, 작업 맥락을 빠르게 읽게 만드는 도구입니다. 처음에는 아래 정도면 충분합니다.

- `feature`
- `bug`
- `docs`
- `refactor`
- `priority-high`
- `priority-low`
- `in-progress`
핵심은 라벨 종류를 많이 만드는 것이 아니라, **팀이 실제로 계속 쓸 수 있는 개수로 제한하는 것**입니다.

### 8. GitHub Projects는 상태를 시각화하는 보조 도구다

이슈와 브랜치만으로도 작업은 진행할 수 있지만, 작업량이 많아지면 보드가 있으면 상태를 훨씬 빨리 읽을 수 있습니다.

- 개인 프로젝트: `Task list`나 `Feature planning`
- 소규모 팀 프로젝트: `Team planning`
필드도 과하게 늘리지 않는 편이 좋습니다.

- 상태
- 우선순위
- 담당자
- 마일스톤 또는 이터레이션
즉 GitHub Projects의 목표는 정교한 PM이 아니라, **작업 상태를 한눈에 보이게 하는 것**입니다.

### 자주 하는 실수

- 이슈 없이 바로 코딩부터 시작하는 것
- 브랜치 이름을 임의로 지어 작업 맥락이 사라지는 것
- 커밋 메시지를 너무 짧게 써서 변경 의도가 보이지 않는 것
- 라벨 체계를 과하게 크게 시작하는 것
### 정리

좋은 GitHub 작업 흐름은 도구가 많은 상태가 아니라, 작업 단위가 분명한 상태를 의미합니다. 라벨, 이슈, 브랜치, 커밋만 안정적으로 굴러가도 프로젝트 가독성은 크게 좋아집니다.

### 한 줄 정리

GitHub 작업 관리는 복잡한 보드보다 **이슈, 브랜치, 커밋 흐름을 일정하게 유지하는 것**이 먼저입니다.

## 3. 포트폴리오 예제

### 개요
이 문서는 학습 결과물을 어떤 구조로 정리하면 읽기 쉬운 포트폴리오가 되는지 감을 잡기 위한 참고 문서입니다.
책 본문이나 필수 워크북은 아니며, 결과물을 정리할 때 기준선을 맞추는 용도로만 사용합니다.

### 좋은 포트폴리오의 최소 구성

#### 1. 프로젝트 개요
- 무엇을 만들었는지
- 어떤 문제를 해결했는지
- 누구를 위한 결과물인지

#### 2. 기술 선택 이유
- 왜 Spring Boot를 썼는지
- 왜 JPA, Querydsl, JWT 같은 기술을 선택했는지
- 대안과 비교했을 때 어떤 장단점이 있었는지

#### 3. 핵심 구현 포인트
- 도메인 모델링
- 인증과 인가
- 쿼리 설계와 성능 개선
- 테스트 전략

#### 4. 문제 해결 기록
- 실제로 부딪힌 오류
- 원인 분석
- 어떤 기준으로 수정했는지

#### 5. 결과와 회고
- 무엇이 좋아졌는지
- 다음에 다시 하면 바꿀 점은 무엇인지

### 편집 원칙
- 화면 캡처만 모아 두지 않습니다.
- 코드 일부보다 설계 의도와 판단 기준을 더 분명히 씁니다.
- README, API 문서, 테스트 근거가 서로 연결되게 정리합니다.

### 연결 문서
- 미니프로젝트 정리: 미니프로젝트 진행 방법 ([[guide-java-mini-projects]] 1절)
- 실습 예시: 블로그 작성하기 미니프로젝트, 온라인 게임 토이 프로젝트 ([[guide-java-mini-projects]])

### 한 줄 정리
포트폴리오는 결과 화면 모음이 아니라, 문제 정의와 설계 판단을 설명하는 문서여야 합니다.

## 관련 페이지

- [[guide-java-mini-projects]] — 포트폴리오로 정리할 미니 프로젝트 모음
- [[java-study-ch01]] — 1.2 첫 프로젝트의 `.gitignore`와 첫 커밋
- [[java-study-ch11]] — 부록 안내
