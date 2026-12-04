---
title: "부록 H. Jenkins CI/CD — GitHub·GitLab 연동부터 프로덕션 배포까지"
type: synthesis
tags: [java, spring-boot, jenkins, ci-cd, github, gitlab, docker, deployment, appendix]
sources:
  - wiki/guide-java-practice-spring-library.md
  - wiki/java-appendix-docker.md
  - wiki/java-appendix-dev-tools.md
created: 2026-12-04
updated: 2026-12-04
description: "Ubuntu 24.04에 Jenkins LTS를 설치하고 GitHub·GitLab webhook으로 연결해, 도서 대여 API를 테스트·이미지 빌드·승인·프로덕션 배포·헬스 체크·롤백까지 자동화하는 부록입니다."
---

# 부록 H. Jenkins CI/CD — GitHub·GitLab 연동부터 프로덕션 배포까지

> 과제 2 "도서 대여 API"([[guide-java-practice-spring-library]])를 GitHub 또는 GitLab에 push하면, Jenkins가 테스트하고 Docker 이미지를 만들어 사람의 승인 뒤 프로덕션 서버에 배포하도록 만드는 부록입니다. 이미지를 만드는 `Dockerfile`과 서버에서 앱을 띄우는 `compose.yaml`은 부록 G [[java-appendix-docker]]에서 만든 것을 그대로 씁니다.

## 이 부록을 쓰는 법

| 지금 하려는 일 | 볼 절 |
|---|---|
| 전체가 어떤 순서로 도는지 먼저 보고 싶을 때 | 1절 |
| Jenkins 서버를 처음 설치할 때 | 2절 → 3절 → 4절 |
| GitHub 저장소를 연결할 때 | 5절 |
| GitLab 저장소를 연결할 때 | 6절 |
| `Jenkinsfile`을 작성할 때 | 7절 |
| 배포 대상 서버를 준비할 때 | 8절 |
| Jenkins를 쓸지 GitHub Actions·GitLab CI를 쓸지 고민될 때 | 9절 |
| 파이프라인이 실패해 원인을 찾을 때 | 10절 |

부록 G를 먼저 끝내 두면 편합니다. 로컬에서 `docker build`와 `docker compose up`이 되는 상태여야, 이 부록에서 생기는 문제가 Docker 문제인지 Jenkins 문제인지 구분할 수 있습니다.

### 기준 버전

이 부록은 2026-12-04에 아래 버전과 공식 문서를 기준으로 확인했습니다. 버전이 바뀌면 원본 출처의 공식 문서를 먼저 다시 확인하세요.

| 항목 | 기준 | 비고 |
|---|---|---|
| Jenkins | LTS 라인 (공식 Docker 문서 예시 2.580.3) | Java 21 또는 25 필요 |
| Jenkins 실행 Java | OpenJDK 21 (`openjdk-21-jre`) | Java 17은 LTS 2.541.3이 마지막 |
| 서버 OS | Ubuntu 24.04 LTS | Jenkins 서버·프로덕션 서버 공통 |
| 예제 앱 | Spring Boot 4.1.1 · Java 21 · Maven(`./mvnw`) | 과제 2 도서 대여 API |
| 컨테이너 | Docker Engine + Compose 플러그인(`docker compose`) | 하이픈 있는 `docker-compose`(v1)는 쓰지 않음 |
| 레지스트리 | GitHub이면 GHCR(`ghcr.io`), GitLab이면 GitLab Container Registry | |

예제에 나오는 이름은 부록 G와 맞춥니다.

| 이름 | 값 |
|---|---|
| 이미지 이름 | `library-api` |
| 이미지 태그 | git 커밋 SHA 앞 12자리 (프로덕션은 같은 태그를 다시 쓰지 않음) |
| compose 서비스 | `app`(앱) · MySQL 8.4 |
| 앱 포트 · 헬스 체크 | 8080 · `/actuator/health` |
| 예제 도메인 · 계정 | `jenkins.example.com`, `prod.example.com`, `example-org` (모두 자리표시자) |

## 1. 전체 그림

아래 그림은 개발자가 push한 순간부터 프로덕션에 새 버전이 뜨기까지의 순서입니다. 점선 안이 7절의 `Jenkinsfile`이 실행하는 범위입니다.

![Jenkins CI/CD 파이프라인 흐름 — push, webhook, 빌드·테스트, 이미지 push, 승인, 배포, 헬스 체크, 롤백](assets/diagrams/java-appendix-jenkins-cicd-pipeline.svg){ loading=lazy }

### 단계별 자세히

**1단계 — 저장소가 Jenkins를 깨운다**

1. **git push** — 개발자가 GitHub 또는 GitLab 저장소에 커밋을 push합니다.
2. **webhook 호출** — 저장소가 Jenkins의 webhook 주소로 이벤트를 보냅니다. GitHub은 `/github-webhook/`, GitLab Branch Source는 `/gitlab-webhook/post`가 받는 주소입니다(5절·6절).

**2단계 — 모든 브랜치에서 검증한다**

3. **체크아웃 · 빌드 · 테스트** — Jenkins가 해당 브랜치를 받아 `./mvnw -B verify`로 빌드·테스트하고, 테스트 결과 XML을 `junit` 단계로 수집합니다. `main`이 아닌 브랜치(기능 브랜치·PR·MR)는 여기서 결과만 저장소에 보고하고 끝납니다.

**3단계 — main만 배포한다**

4. **이미지 빌드 · push** — `main`일 때만 부록 G의 `Dockerfile`로 이미지를 만들고, 커밋 SHA를 태그로 붙여 레지스트리에 올립니다.
5. **사람의 승인** — `input` 단계에서 멈추고, 지정한 사람이 승인 버튼을 눌러야 다음으로 갑니다. 거절하거나 제한 시간이 지나면 빌드는 중단되고 배포하지 않습니다.
6. **프로덕션 배포** — Jenkins가 SSH로 프로덕션 서버에 접속해 `docker compose pull`과 `docker compose up -d`를 실행합니다. 이때 `IMAGE_TAG` 환경변수로 새 태그를 넘깁니다.
7. **헬스 체크** — 서버에서 `/actuator/health`가 정상 응답할 때까지 여러 번 확인합니다. 정상이면 배포한 태그를 서버의 `deployed.tag` 파일에 기록하고, 끝내 실패하면 이 파일에 남아 있던 이전 태그로 되돌린 뒤 빌드를 실패로 표시합니다.
8. **post · 결과 알림** — 성공·실패와 관계없이 `post` 블록이 실행되어 알림이나 정리 작업을 합니다.

## 2. Jenkins 설치 (Ubuntu 24.04)

### 2-1. apt 저장소로 LTS 설치

Jenkins는 Java로 실행되므로 Java를 먼저 설치합니다. 현재 LTS는 Java 21 이상이 필요합니다. Java 없이 Jenkins부터 설치하면 서비스가 `failed to find a valid Java installation`으로 시작하지 못합니다.

```bash
sudo apt update
sudo apt install fontconfig openjdk-21-jre
java -version
```

다음은 Jenkins 공식 LTS(debian-stable) 저장소를 등록하고 설치하는 명령입니다. 키 파일 이름(`jenkins.io-2026.key`)은 저장소 서명 키가 바뀔 때마다 달라지므로, 설치 직전에 [공식 설치 문서](https://www.jenkins.io/doc/book/installing/linux/)의 값과 한 번 더 대조하세요.

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install jenkins
```

설치가 끝나면 Jenkins가 8080 포트로 뜹니다. 브라우저에서 처음 열면 초기 관리자 비밀번호를 묻는데, 아래 파일에 들어 있습니다.

```bash
sudo systemctl status jenkins
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

```text
예상 결과
active (running) 상태가 보이고, 두 번째 명령은 32자리 16진수 문자열 한 줄을 출력합니다.
```

설치 마법사에서 "Install suggested plugins"를 고르면 Pipeline·Git 같은 기본 플러그인이 함께 설치됩니다. 3절 표에서 빠진 것만 추가로 설치합니다.

### 2-2. HTTPS 앞단과 방화벽

Jenkins 화면과 webhook에는 로그인 정보·토큰이 오가므로 HTTPS로 노출합니다. 흔한 구성은 Jenkins를 `127.0.0.1:8080`에만 열고, 앞단의 리버스 프록시(nginx·Caddy 등)가 443에서 HTTPS를 받아 넘기는 방식입니다. 설정 방법은 [Jenkins 리버스 프록시 문서](https://www.jenkins.io/doc/book/system-administration/reverse-proxy-configuration-with-jenkins/)를 따릅니다.

| 할 일 | 방법 |
|---|---|
| Jenkins를 로컬에만 열기 | `sudo systemctl edit jenkins` → `[Service]` 아래 `Environment="JENKINS_OPTS=--httpListenAddress=127.0.0.1"` → `sudo systemctl restart jenkins` |
| 바깥에는 SSH·HTTPS만 열기 | `sudo ufw allow OpenSSH` · `sudo ufw allow 443/tcp` · `sudo ufw enable` |
| Jenkins가 자기 주소를 알게 하기 | Manage Jenkins → System → Jenkins URL에 `https://jenkins.example.com/` 입력 |

Jenkins URL을 비워 두면 webhook 안내 주소나 알림 링크가 `http://localhost:8080`으로 만들어져, 외부 저장소가 호출할 수 없습니다.

### 2-3. 대안 — Jenkins를 Docker 컨테이너로 실행

공식 이미지 `jenkins/jenkins`로도 실행할 수 있습니다. LTS 태그는 `jenkins/jenkins:lts-jdk21`처럼 JDK 버전을 붙인 형태가 있습니다. 데이터는 `/var/jenkins_home`에 쌓이므로 반드시 볼륨으로 빼고, 초기 비밀번호는 `docker exec <컨테이너> cat /var/jenkins_home/secrets/initialAdminPassword`로 확인합니다.

| 항목 | apt 설치 (2-1) | Docker 컨테이너 (`jenkins/jenkins:lts-jdk21`) |
|---|---|---|
| 설치·업그레이드 | `apt upgrade`로 패키지 갱신 | 이미지 태그만 바꿔 다시 실행 |
| Java 관리 | 서버에 JDK 직접 설치 | 이미지에 포함 |
| 데이터 위치 | `/var/lib/jenkins` | 볼륨(`jenkins-data:/var/jenkins_home`) |
| 빌드에서 `docker` 사용 | 2-4의 방법 중 선택 | 이미지에 Docker CLI가 없음. 공식 문서는 별도 `docker:dind` 컨테이너를 붙이는 구성을 안내 |
| 맞는 경우 | 서버 한 대를 Jenkins 전용으로 쓸 때 | 이미 Docker로 서비스를 운영하고 있을 때 |

처음 배우는 단계라면 apt 설치가 단순합니다. 컨테이너 방식은 Docker CLI를 넣은 커스텀 이미지와 dind 구성을 이해해야 해서 움직이는 부품이 늘어납니다.

### 2-4. 빌드가 docker 명령을 쓰게 하는 방법

7절 파이프라인은 `docker build`·`docker push`를 실행하므로, 빌드가 도는 곳(에이전트)에서 Docker를 쓸 수 있어야 합니다. 여기서 반드시 알아야 할 사실이 하나 있습니다. Docker 공식 문서는 **`docker` 그룹이 root와 같은 수준의 권한을 준다**고 경고합니다. `docker` 그룹에 든 계정은 호스트의 아무 디렉터리나 컨테이너에 마운트해 읽고 쓸 수 있기 때문입니다.

| 방법 | 내용 | 판단 |
|---|---|---|
| Jenkins 서버(built-in node)의 `jenkins` 계정을 `docker` 그룹에 추가 | `sudo usermod -aG docker jenkins` 후 Jenkins 재시작 | 가장 간단하지만, 빌드 스크립트가 Jenkins 서버 전체를 root처럼 다룰 수 있음. Jenkins 보안 문서도 built-in node에서 빌드하지 말라고 권장 |
| **별도 에이전트 서버** + 그 서버의 에이전트 계정을 `docker` 그룹에 추가 | Jenkins 서버는 화면·설정만, 빌드는 에이전트(라벨 `docker`)가 실행 | **권장.** 빌드가 망가뜨릴 수 있는 범위가 에이전트 서버로 좁아짐 |
| `docker:dind` 컨테이너 | Jenkins가 별도 Docker 데몬에 TCP(TLS)로 접속 | Jenkins를 컨테이너로 돌릴 때 공식 문서가 안내하는 구성. 해당 컨테이너는 privileged로 실행됨 |

에이전트 서버를 따로 두면 Jenkins 서버에서는 Manage Jenkins → Nodes에서 built-in node의 executor 수를 0으로 바꿔, 빌드가 실수로 Jenkins 서버에서 돌지 않게 합니다. 에이전트 서버에는 다음이 필요합니다.

| 도구 | 쓰는 단계 | 확인 명령 |
|---|---|---|
| JDK 21 | `./mvnw` 빌드·테스트 | `java -version` |
| Git | 체크아웃 | `git --version` |
| Docker Engine · CLI | 이미지 빌드·push | `docker version` (에이전트 계정으로) |
| OpenSSH 클라이언트 | 프로덕션 배포 | `ssh -V` |

Docker Engine 설치는 부록 G [[java-appendix-docker]]와 Docker 공식 Ubuntu 설치 문서를 따릅니다.

## 3. 필수 플러그인

아래는 7절 파이프라인을 실행하는 데 필요한 플러그인입니다. Manage Jenkins → Plugins → Available plugins에서 이름으로 찾습니다. GitHub과 GitLab 중 쓰는 쪽 줄만 설치하면 됩니다.

| 플러그인 (ID) | 하는 일 | 필요 여부 |
|---|---|---|
| Pipeline (`workflow-aggregator`) | `Jenkinsfile` 실행, Multibranch Pipeline, `input` 단계 등 묶음 | 필수 |
| Git (`git`) | 저장소 체크아웃 | 필수 |
| JUnit (`junit`) | 테스트 결과 XML 수집·화면 표시 | 필수 |
| Credentials Binding (`credentials-binding`) | `withCredentials`로 비밀을 단계 안에서만 환경변수로 노출 | 필수 |
| SSH Agent (`ssh-agent`) | `sshagent`로 프로덕션 SSH 키를 단계 안에서만 사용 | 필수 |
| GitHub (`github`) | `/github-webhook/` 수신 | GitHub |
| GitHub Branch Source (`github-branch-source`) | GitHub 저장소·조직을 Multibranch로 스캔, GitHub App 인증, 커밋 상태 보고 | GitHub |
| GitLab Branch Source (`gitlab-branch-source`) | GitLab 프로젝트를 Multibranch로 스캔, webhook 자동 생성, 파이프라인 상태 보고 | GitLab |
| GitLab (`gitlab-plugin`) | `/project/<잡>` 트리거와 `updateGitlabCommitStatus` 단계 | GitLab에서 단일 Pipeline 잡을 쓸 때만 |
| Docker Pipeline (`docker-workflow`) | `docker.build()` 같은 Groovy 문법 | 선택 (7절은 `sh 'docker ...'`만 써서 필요 없음) |

"Install suggested plugins"로 설치했다면 Pipeline·Git·Credentials Binding 등은 이미 들어 있습니다. GitHub Branch Source는 GitHub 플러그인에 의존하므로 함께 설치됩니다. 플러그인마다 요구하는 최소 Jenkins 버전이 있어서, Jenkins가 오래되면 최신 플러그인이 설치되지 않습니다. 이때는 플러그인 버전을 낮추지 말고 Jenkins LTS를 먼저 올리세요.

## 4. Credentials 설계

`Jenkinsfile`·이미지·저장소에는 토큰과 비밀번호를 한 글자도 넣지 않습니다. 모든 비밀은 Manage Jenkins → Credentials에 등록하고, `Jenkinsfile`에서는 **ID로만** 부릅니다. ID는 `<용도>-<대상>` 규칙으로 지어 두면 오타와 혼동이 줄어듭니다.

| ID 예 | 종류(Kind) | 내용 | 최소 권한 |
|---|---|---|---|
| `github-app-library` | GitHub App | GitHub App ID + 개인 키 | 저장소 권한 Contents 읽기, Metadata 읽기, Pull requests 읽기, Commit statuses 읽기·쓰기. 이 저장소에만 설치 |
| `gitlab-pat-library` | GitLab Personal Access Token | GitLab 토큰 | `api` 범위 (GitLab Branch Source 요구). 가능하면 개인 계정 대신 봇 계정·프로젝트 토큰 |
| `ghcr-push` | Username with password | GitHub 사용자명 + PAT (classic) | `write:packages` (GHCR은 classic PAT만 지원) |
| `gitlab-registry-push` | Username with password | 배포 토큰 사용자명 + 토큰 | `read_registry`, `write_registry` |
| `prod-deploy-ssh` | SSH Username with private key | `deploy` 계정 + 배포 전용 키 | 프로덕션 서버의 `deploy` 계정 하나에만 등록 |

범위를 좁히는 방법은 세 가지입니다.

| 원칙 | 방법 |
|---|---|
| 쓰는 잡에만 보이게 | 전역(System/Global) 대신 잡을 묶은 Jenkins Folder 항목의 Credentials에 등록 |
| 토큰 권한은 필요한 것만 | 위 표의 최소 권한 열만 체크. GitHub은 PAT보다 GitHub App이 권한 범위를 좁게 잡을 수 있음 |
| 쓰는 단계에서만 꺼내기 | 파이프라인 전체 `environment`가 아니라 `withCredentials`·`sshagent` 블록 안에서만 사용 |

GitHub Branch Source 문서는 GitHub App 인증의 장점으로, 사용자 토큰은 저장소 수와 관계없이 시간당 5000회 API 한도를 공유하지만 GitHub App은 조직 규모에 따라 한도가 늘어난다는 점과, 봇 사용자 계정의 2단계 인증을 관리할 필요가 없다는 점을 듭니다. 개인 연습이라면 PAT로 시작해도 되지만, 팀 저장소라면 GitHub App을 권장합니다.

## 5. GitHub 연동

### 5-1. Multibranch Pipeline 잡 만들기

Multibranch Pipeline은 저장소의 브랜치·PR마다 잡을 자동으로 만들고, 각 브랜치의 `Jenkinsfile`을 실행합니다. 7절의 `when { branch 'main' }`은 **Multibranch Pipeline에서만 동작**하므로, 이 부록은 Multibranch를 기준으로 합니다.

| 순서 | 화면 | 입력 값 |
|---|---|---|
| 1 | Dashboard → New Item | 이름 `library-api`, 유형 Multibranch Pipeline |
| 2 | Branch Sources → Add source → GitHub | Credentials `github-app-library`, Repository HTTPS URL `https://github.com/example-org/library-api` |
| 3 | Behaviours | 기본값(브랜치 발견, PR 발견) 유지 |
| 4 | Build Configuration | Mode `by Jenkinsfile`, Script Path `Jenkinsfile` |
| 5 | Save | 저장하면 저장소를 스캔해 `main` 등 브랜치 잡이 생김 |

### 5-2. webhook 설정

GitHub 저장소 → Settings → Webhooks → Add webhook에서 아래처럼 입력합니다. GitHub App을 쓴다면 App 설정의 Webhook URL에 같은 주소를 넣고, App 이벤트 구독을 켭니다.

| 항목 | 값 |
|---|---|
| Payload URL | `https://jenkins.example.com/github-webhook/` (끝의 `/`까지) |
| Content type | `application/json` |
| 이벤트 | Just the push event로 시작, PR 빌드가 필요하면 Pull requests 추가 |

저장 후 Recent Deliveries에 응답 코드 200이 보이면 연결된 것입니다. 정확한 주소는 Jenkins의 Manage Jenkins → System → GitHub 항목에서도 확인할 수 있습니다.

### 5-3. 상태 체크 표시

GitHub Branch Source는 빌드 결과를 커밋 상태(commit status)로 GitHub에 보고합니다. PR 화면 아래 체크 목록에 `continuous-integration/jenkins/...` 항목이 나타나고, 저장소 Settings → Branches의 보호 규칙에서 이 체크를 필수로 지정하면 테스트가 실패한 PR은 병합할 수 없게 됩니다. GitHub App 권한에 Commit statuses 쓰기가 없으면 빌드는 되는데 체크만 표시되지 않습니다.

## 6. GitLab 연동

### 6-1. 어떤 플러그인을 쓰나

GitLab용 플러그인은 두 가지입니다. 두 플러그인 모두 현재 갱신되고 있으며, 이 부록은 GitHub 쪽과 같은 Multibranch 구조를 쓸 수 있는 **GitLab Branch Source**를 기준으로 합니다.

| 항목 | GitLab Branch Source (`gitlab-branch-source`) | GitLab (`gitlab-plugin`) |
|---|---|---|
| 잡 형태 | Multibranch Pipeline · GitLab Group | 단일 Pipeline · Freestyle (Multibranch도 일부 지원) |
| webhook 주소 | `https://jenkins.example.com/gitlab-webhook/post` | `https://jenkins.example.com/project/<잡 이름>` |
| webhook 생성 | "Manage Web Hook"을 켜면 잡 저장 시 자동 생성 | GitLab에서 직접 등록 |
| webhook 보호 | 토큰 기반 자동 관리 | 잡 설정 Advanced에서 Secret Token 생성 → GitLab webhook에 입력 |
| 상태 보고 | 빌드한 브랜치 HEAD 커밋에 파이프라인 상태 자동 보고 | `Jenkinsfile`에서 `updateGitlabCommitStatus` 호출 |
| 토큰 | GitLab Personal Access Token (`api` 범위) | `api` 범위, Developer 이상 역할 |

GitLab 플러그인 문서는 이 플러그인이 사용자들의 자원봉사로 개발되며 GitLab Inc.·CloudBees가 공식 지원하지 않는다고 밝힙니다. 어느 쪽이든 GitLab 공식 제품이 아니라는 점은 같습니다.

### 6-2. Multibranch 잡과 webhook

| 순서 | 화면 | 입력 값 |
|---|---|---|
| 1 | Manage Jenkins → System → GitLab | Server URL `https://gitlab.com`(자체 설치면 그 주소), Credentials `gitlab-pat-library`, Manage Web Hook 체크 |
| 2 | New Item → Multibranch Pipeline | 이름 `library-api` |
| 3 | Branch Sources → GitLab Project | Owner `example-group`, Project `library-api` |
| 4 | Build Configuration | `by Jenkinsfile`, Script Path `Jenkinsfile` |
| 5 | Save | 저장 시 GitLab 프로젝트 Settings → Webhooks에 `/gitlab-webhook/post` 주소가 생김 |

Jenkins URL(2-2)이 `localhost`이면 GitLab Branch Source는 webhook을 만들지 못합니다. 문서가 Jenkins URL을 정규화된 도메인 이름으로 요구하기 때문입니다.

### 6-3. MR 상태 표시

GitLab Branch Source는 빌드 결과를 커밋의 파이프라인 상태로 보고하므로, MR 화면에 Jenkins 결과가 표시됩니다. 단 fork에서 온 MR은 GitLab이 파이프라인 상태를 받지 않아 보고되지 않습니다. 프로젝트 Settings → Merge requests에서 "Pipelines must succeed"를 켜면 실패한 MR의 병합을 막을 수 있습니다.

### 6-4. GitHub과 다른 점 정리

| 항목 | GitHub | GitLab |
|---|---|---|
| Multibranch 플러그인 | GitHub Branch Source | GitLab Branch Source |
| webhook 주소 | `/github-webhook/` | `/gitlab-webhook/post` |
| webhook 생성 | 저장소·App 설정에서 직접 | 플러그인이 자동 생성 가능 |
| 권장 인증 | GitHub App | Personal/Project Access Token (`api`) |
| 결과 표시 | PR의 커밋 상태 체크 | MR의 파이프라인 상태 |
| 이미지 레지스트리 | `ghcr.io/<계정>/library-api` | `registry.gitlab.com/<그룹>/library-api` (프로젝트의 Container registry 화면에 표시되는 주소) |
| 레지스트리 토큰 | PAT (classic) `write:packages` | 배포 토큰 `read_registry` + `write_registry` |

## 7. Jenkinsfile 전문

### 7-1. 미리 정해 둔 것

`Jenkinsfile`은 저장소 루트에 둡니다. 아래 파일은 GitHub + GHCR 기준이며, GitLab이면 7-3의 세 줄만 바꿉니다. 파일이 기대하는 전제는 다음과 같습니다.

| 전제 | 내용 |
|---|---|
| 잡 형태 | Multibranch Pipeline (5절·6절) |
| 에이전트 | 라벨 `docker`가 붙은 에이전트에 2-4 표의 도구가 설치됨 |
| 앱 의존성 | `pom.xml`에 `spring-boot-starter-actuator`가 있어야 `/actuator/health`가 생김. Actuator는 기본으로 `health`만 HTTP에 노출하고, 상태가 `UP`이면 200, `DOWN`이면 503을 돌려줌 |
| `Dockerfile` | 부록 G의 멀티 스테이지 `Dockerfile`이 저장소 루트에 있음 |
| 서버의 `compose.yaml` | `app` 서비스의 `image:`가 태그 자리에 `${IMAGE_TAG}`를 씀 (8절) |
| Credentials | `ghcr-push`, `prod-deploy-ssh` (4절) |

### 7-2. 파일

**파일**: Jenkinsfile (저장소 루트)

```groovy
pipeline {
    agent { label 'docker' }

    options {
        skipDefaultCheckout(true)
        buildDiscarder(logRotator(numToKeepStr: '20'))
        disableConcurrentBuilds()
    }

    environment {
        REGISTRY    = 'ghcr.io'
        IMAGE_REPO  = 'ghcr.io/example-org/library-api'
        DEPLOY_HOST = 'deploy@prod.example.com'
        APP_DIR     = '/opt/library-api'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.IMAGE_TAG = sh(script: 'git rev-parse --short=12 HEAD', returnStdout: true).trim()
                }
                echo "IMAGE_TAG=${env.IMAGE_TAG}"
            }
        }

        stage('Build & Test') {
            steps {
                sh './mvnw -B verify'
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Image') {
            when { branch 'main' }
            steps {
                sh 'docker build -t "$IMAGE_REPO:$IMAGE_TAG" .'
                withCredentials([usernamePassword(credentialsId: 'ghcr-push',
                                                  usernameVariable: 'REG_USER',
                                                  passwordVariable: 'REG_TOKEN')]) {
                    sh '''
                        echo "$REG_TOKEN" | docker login "$REGISTRY" -u "$REG_USER" --password-stdin
                        docker push "$IMAGE_REPO:$IMAGE_TAG"
                    '''
                }
            }
            post {
                always {
                    sh 'docker logout "$REGISTRY" || true'
                }
            }
        }

        stage('Approve') {
            when { branch 'main' }
            steps {
                timeout(time: 1, unit: 'HOURS') {
                    input message: "library-api:${env.IMAGE_TAG} 를 프로덕션에 배포할까요?",
                          ok: '배포',
                          submitter: 'release-managers'
                }
            }
        }

        stage('Deploy') {
            when { branch 'main' }
            steps {
                sshagent(credentials: ['prod-deploy-ssh']) {
                    sh '''
                        set -eu
                        PREV_TAG=$(ssh "$DEPLOY_HOST" "cat $APP_DIR/deployed.tag 2>/dev/null || true")
                        echo "이전 태그: ${PREV_TAG:-없음} / 새 태그: $IMAGE_TAG"

                        if ssh "$DEPLOY_HOST" "cd $APP_DIR && IMAGE_TAG=$IMAGE_TAG docker compose pull app && IMAGE_TAG=$IMAGE_TAG docker compose up -d app" \
                           && ssh "$DEPLOY_HOST" 'for i in $(seq 1 24); do curl -fsS -o /dev/null http://localhost:8080/actuator/health && exit 0; sleep 5; done; exit 1'
                        then
                            ssh "$DEPLOY_HOST" "echo $IMAGE_TAG > $APP_DIR/deployed.tag"
                            echo "배포 완료: $IMAGE_TAG"
                        else
                            echo "배포 또는 헬스 체크 실패"
                            if [ -n "$PREV_TAG" ]; then
                                echo "롤백: $PREV_TAG"
                                ssh "$DEPLOY_HOST" "cd $APP_DIR && IMAGE_TAG=$PREV_TAG docker compose up -d app"
                            fi
                            exit 1
                        fi
                    '''
                }
            }
        }
    }

    post {
        always {
            echo "결과: ${currentBuild.currentResult} (${env.BRANCH_NAME} @ ${env.IMAGE_TAG})"
        }
        failure {
            echo '여기에 실패 알림을 둡니다 (메일·Slack 등 알림 플러그인의 단계).'
        }
    }
}
```

### 7-3. 단계별로 읽기

| 단계 | 핵심 줄 | 설명 |
|---|---|---|
| `options` | `skipDefaultCheckout(true)` | Declarative는 기본으로 체크아웃을 먼저 하므로, `Checkout` 단계와 중복되지 않게 끔 |
| `options` | `disableConcurrentBuilds()` | 같은 브랜치 빌드가 겹치면 뒤 빌드를 대기열에 둠. 배포가 동시에 두 번 도는 것을 막음 |
| `Checkout` | `git rev-parse --short=12 HEAD` | 커밋 SHA 앞 12자리를 이미지 태그로 씀. 태그만 보고 어느 커밋인지 알 수 있고, 같은 태그를 덮어쓰지 않음 |
| `Build & Test` | `./mvnw -B verify` | `-B`는 대화형 출력을 끄는 배치 모드. `verify`는 컴파일·테스트·패키징을 포함 |
| `Build & Test` | `junit ... target/surefire-reports/*.xml` | Maven Surefire가 남기는 테스트 결과를 수집. 테스트가 실패해도 `post { always }`라 결과가 남음 |
| `Image` | `when { branch 'main' }` | `main`에서만 이미지를 만들고 올림. 기능 브랜치 이미지로 레지스트리가 차지 않게 함 |
| `Image` | `withCredentials` + `--password-stdin` | 토큰은 이 블록 안에서만 환경변수로 존재하고, 로그에는 `****`로 가려짐. 명령줄 인자로 넘기지 않아 프로세스 목록에도 남지 않음 |
| `Approve` | `timeout` + `input` | 1시간 안에 `release-managers`(Jenkins 사용자·그룹 이름)가 승인하지 않으면 빌드가 중단(ABORTED)되어 배포 단계로 가지 않음 |
| `Deploy` | `sshagent` | `prod-deploy-ssh` 키를 이 블록 안에서만 SSH 에이전트에 올림 |
| `Deploy` | `IMAGE_TAG=$IMAGE_TAG docker compose ...` | 셸 환경변수가 서버 `.env`의 값보다 우선하므로, 이번 배포 태그가 확실히 적용됨 |
| `Deploy` | `curl -fsS` 24회 × 5초 | 최대 약 2분간 확인. `-f`는 503 같은 실패 응답이면 0이 아닌 값으로 끝나게 함 |
| `Deploy` | `deployed.tag` | 헬스 체크까지 통과한 태그만 기록. 다음 배포가 실패하면 이 값으로 되돌림 |
| `post` | `always` · `failure` | 알림 자리. 실제 알림은 쓰는 도구의 플러그인 단계로 채움 |

단계 안의 `sh '''...'''`는 작은따옴표 세 개라 Groovy가 `$`를 해석하지 않고 셸에 그대로 넘깁니다. 그래서 `$IMAGE_TAG`·`$REG_TOKEN`은 셸 환경변수로 읽히고, 비밀이 Groovy 문자열 보간으로 로그에 새지 않습니다. 반대로 `echo "... ${env.IMAGE_TAG}"`처럼 큰따옴표 Groovy 문자열에는 비밀을 넣지 마세요.

`Approve` 단계는 승인을 기다리는 동안에도 에이전트 executor를 하나 차지합니다. 에이전트가 적다면 승인 대기 중 다른 빌드가 밀릴 수 있다는 점을 알아 두세요.

GitLab Container Registry를 쓴다면 아래 세 곳만 바꿉니다.

| 바꿀 곳 | GitHub (위 파일) | GitLab |
|---|---|---|
| `REGISTRY` | `ghcr.io` | `registry.gitlab.com` |
| `IMAGE_REPO` | `ghcr.io/example-org/library-api` | `registry.gitlab.com/example-group/library-api` |
| `credentialsId` | `ghcr-push` | `gitlab-registry-push` |

GitLab 레지스트리 경로는 소문자여야 합니다. 프로젝트 경로에 대문자가 있으면 소문자로 바꿔 씁니다.

## 8. 프로덕션 서버 준비 체크리스트

7절 `Deploy` 단계가 동작하려면 프로덕션 서버(Ubuntu 24.04)에 아래가 갖춰져 있어야 합니다. Docker Engine과 Compose 플러그인 설치, `compose.yaml` 내용은 부록 G [[java-appendix-docker]]를 따릅니다.

- [ ] **배포 전용 계정** — `sudo adduser --disabled-password deploy`로 만들고, `~deploy/.ssh/authorized_keys`에 `prod-deploy-ssh`의 공개 키만 넣습니다. 비밀번호 로그인은 쓰지 않습니다.
- [ ] **Docker 권한** — `sudo usermod -aG docker deploy`. 2-4절처럼 이 계정은 서버에서 root와 같은 힘을 가지므로, 키를 Jenkins Credentials 밖에 두지 않습니다.
- [ ] **앱 디렉터리** — `/opt/library-api`를 만들고 소유자를 `deploy`로 합니다. 여기에 부록 G의 `compose.yaml`을 둡니다.
- [ ] **DB 초기 스키마** — 같은 디렉터리에 부록 G 2-1의 `db/init/01-schema.sql`도 둡니다. 운영 프로파일이 `ddl-auto: validate`라서 테이블이 없으면 앱이 뜨지 않습니다.
- [ ] **포트 분리** — Jenkins와 앱은 둘 다 기본 8080입니다. 같은 서버에 두지 않는 것이 원칙이고, 부득이하면 Jenkins 포트를 바꿉니다(부록 G 7절 포트 충돌 행).
- [ ] **이미지 태그 변수** — `compose.yaml`의 `app` 서비스 이미지가 `ghcr.io/example-org/library-api:${IMAGE_TAG:?IMAGE_TAG is required}`처럼 태그 자리에 변수를 씁니다. `:?`를 붙이면 변수가 비었을 때 Compose가 오류로 멈춰, 엉뚱한 태그로 뜨는 일을 막습니다.
- [ ] **`.env` 권한** — DB 비밀번호 같은 값은 `/opt/library-api/.env`에 두고 `chmod 600 .env`로 `deploy`만 읽게 합니다. 이 파일은 git에 넣지 않습니다.
- [ ] **레지스트리 로그인** — 비공개 이미지를 받으려면 `deploy` 계정으로 한 번 `docker login ghcr.io`를 합니다. 이 서버에는 **읽기 권한(`read:packages` 또는 `read_registry`)만 있는 토큰**을 씁니다. GHCR에 처음 올린 패키지는 기본이 비공개입니다.
- [ ] **이전 태그 기록** — `deployed.tag` 파일에 마지막으로 정상 배포된 태그가 한 줄 들어갑니다. 첫 배포 전에는 파일이 없어도 되고, 이때는 롤백할 대상이 없어 실패만 표시됩니다.
- [ ] **헬스 체크 도구** — 서버에 `curl`이 있어야 합니다(`curl --version`).
- [ ] **SSH 호스트 키 등록** — 에이전트 서버의 에이전트 계정 `~/.ssh/known_hosts`에 프로덕션 서버 호스트 키를 미리 넣어 둡니다. `ssh-keyscan prod.example.com`으로 받은 지문을 서버에서 `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`로 본 값과 대조한 뒤 등록하세요. 파이프라인 안에서 매번 `ssh-keyscan`을 실행하면 중간자 서버의 키도 그대로 믿게 됩니다.

사람이 서버에서 직접 재시작할 때도 기록된 태그를 씁니다.

```bash
cd /opt/library-api
IMAGE_TAG=$(cat deployed.tag) docker compose up -d app
docker compose ps
```

```text
예상 결과
app 서비스가 running (healthy) 상태로 보이고, 이미지 태그가 deployed.tag의 값과 같습니다.
```

## 9. 대안 비교 — GitHub Actions·GitLab CI와 Jenkins

저장소 호스팅 서비스에 붙은 CI를 쓰면 Jenkins 서버를 따로 운영하지 않아도 됩니다. 아래 표는 기능 우열이 아니라 운영 방식의 차이입니다.

| 항목 | GitHub Actions | GitLab CI/CD | Jenkins |
|---|---|---|---|
| 정의 파일 | `.github/workflows/*.yml` | `.gitlab-ci.yml` | `Jenkinsfile` (Groovy) |
| 실행 서버 | GitHub 호스팅 러너 또는 self-hosted 러너 | GitLab 호스팅 러너 또는 직접 설치한 Runner | 직접 설치·운영하는 컨트롤러와 에이전트 |
| 저장소 연결 | GitHub에 내장 | GitLab에 내장 | 플러그인과 webhook으로 연결 (여러 호스팅 서비스를 한곳에서) |
| 레지스트리 인증 | 워크플로 토큰(`GITHUB_TOKEN`) 사용 가능 | 잡 토큰(`CI_JOB_TOKEN`) 사용 가능 | Credentials에 직접 등록 |
| 운영 부담 | 러너를 호스팅으로 쓰면 낮음 | 러너를 호스팅으로 쓰면 낮음 | 서버·플러그인·보안 업데이트를 직접 관리 |

Jenkins를 고르는 경우는 대체로 다음과 같습니다.

| 상황 | 이유 |
|---|---|
| 회사에 이미 Jenkins와 운영 인력이 있음 | 기존 잡·플러그인·권한 체계를 그대로 씀 |
| GitHub·GitLab·사내 Git이 섞여 있음 | 한 Jenkins에서 여러 저장소 서비스를 같은 방식으로 다룸 |
| 빌드·배포가 외부망에 나갈 수 없는 사내망에서만 돌아야 함 | 컨트롤러와 에이전트를 모두 내부에 둠 |
| 저장소가 GitHub 하나뿐이고 운영 인력이 없음 | 이 경우는 GitHub Actions가 더 단순함 |

이 부록의 흐름(테스트 → 이미지 → 승인 → SSH 배포 → 헬스 체크 → 롤백)은 도구가 달라도 같습니다. 도구를 바꾸면 정의 파일 문법과 비밀 저장 위치만 바뀝니다.

## 10. 자주 나는 문제

| 증상 | 원인 | 해결 |
|---|---|---|
| GitHub Recent Deliveries에 404 또는 302 | Payload URL 끝 `/` 누락, Jenkins URL 오타, 리버스 프록시가 경로를 넘기지 않음 | `https://<jenkins>/github-webhook/`를 그대로 입력하고 Redeliver |
| webhook이 403 (`No valid crumb was included`) | `/job/<잡>/build` 같은 일반 URL로 호출해 CSRF crumb 검사에 걸림 | GitHub은 `/github-webhook/`, GitLab은 `/gitlab-webhook/post`(Branch Source)나 `/project/<잡>`(GitLab 플러그인) 전용 주소를 씀 |
| GitLab webhook이 자동으로 안 생김 | Jenkins URL이 `localhost`, 토큰에 `api` 범위 없음, Manage Web Hook 꺼짐 | 2-2의 Jenkins URL 설정, 토큰 범위 확인 후 잡을 다시 저장 |
| `permission denied while trying to connect to the Docker daemon socket` | 에이전트 계정이 `docker` 그룹에 없음, 또는 추가 뒤 재접속·재시작을 안 함 | `sudo usermod -aG docker <에이전트 계정>` 후 에이전트 프로세스를 재시작. 그룹 변경은 새 로그인 세션부터 적용됨 |
| `Host key verification failed` | 에이전트 계정의 `known_hosts`에 프로덕션 서버 키가 없음 | 8절 마지막 항목처럼 지문을 대조해 등록 |
| `Permission denied (publickey)` | `prod-deploy-ssh`의 공개 키가 서버 `authorized_keys`에 없음, 사용자명 불일치 | 서버의 `~deploy/.ssh/authorized_keys`와 Credentials의 Username 확인 |
| `Could not find credentials entry with ID 'ghcr-push'` | Credentials ID 오타, 또는 이 잡에서 보이지 않는 다른 Folder 항목에 등록 | Credentials 화면의 ID를 복사해 붙여넣고, 등록 위치(전역·Folder)를 확인 |
| `docker push`가 `denied` / `unauthorized` | 토큰 범위 부족(`write:packages`, `write_registry`), GitLab 경로 대문자 | 4절 표의 최소 권한으로 토큰 재발급 |
| 서버에서 `docker compose pull`이 `unauthorized` | 프로덕션 `deploy` 계정이 레지스트리에 로그인하지 않음 | 8절의 레지스트리 로그인 항목 수행 |
| `required variable IMAGE_TAG is missing a value` | `IMAGE_TAG` 없이 `docker compose`를 실행 | 8절처럼 `IMAGE_TAG=$(cat deployed.tag)`를 앞에 붙임 |
| `when { branch 'main' }` 단계가 항상 건너뛰어짐 | 단일 Pipeline 잡이라 브랜치 정보가 없음 | 5절·6절처럼 Multibranch Pipeline으로 만듦 |
| `No space left on device` | 에이전트에 이미지·빌드 캐시·워크스페이스가 쌓임 | `docker system df`로 확인 후 `docker image prune` 실행, `buildDiscarder`로 빌드 기록 수 제한, 필요하면 주기적인 정리 잡을 둠 |

## 원본 출처

- Jenkins 설치(Linux, Debian/Ubuntu 저장소·Java·초기 비밀번호): https://www.jenkins.io/doc/book/installing/linux/
- Jenkins Java 지원 정책: https://www.jenkins.io/doc/book/platform-information/support-policy-java/
- Jenkins Docker 설치(`jenkins/jenkins:lts-jdk21`, dind 구성): https://www.jenkins.io/doc/book/installing/docker/
- Jenkins systemd 서비스 설정(`systemctl edit jenkins`, `JENKINS_OPTS`): https://www.jenkins.io/doc/book/system-administration/systemd-services/
- Jenkins 리버스 프록시 설정: https://www.jenkins.io/doc/book/system-administration/reverse-proxy-configuration-with-jenkins/
- Jenkins built-in node에서 빌드하지 않기: https://www.jenkins.io/doc/book/security/controller-isolation/
- Jenkins Pipeline 문법(`when`·`branch`·`input`·`post`·`options`): https://www.jenkins.io/doc/book/pipeline/syntax/
- GitHub 플러그인(`/github-webhook/`): https://plugins.jenkins.io/github/
- GitHub Branch Source 플러그인: https://plugins.jenkins.io/github-branch-source/
- GitHub App 인증(권한·webhook·한도): https://github.com/jenkinsci/github-branch-source-plugin/blob/master/docs/github-app.adoc
- GitLab Branch Source 플러그인(`/gitlab-webhook/post`, `api` 범위): https://plugins.jenkins.io/gitlab-branch-source/
- GitLab 플러그인(`/project/<잡>`, `updateGitlabCommitStatus`): https://plugins.jenkins.io/gitlab-plugin/
- SSH Agent 플러그인: https://plugins.jenkins.io/ssh-agent/
- Pipeline·Git·JUnit·Credentials Binding·Docker Pipeline 플러그인: https://plugins.jenkins.io/workflow-aggregator/ · https://plugins.jenkins.io/git/ · https://plugins.jenkins.io/junit/ · https://plugins.jenkins.io/credentials-binding/ · https://plugins.jenkins.io/docker-workflow/
- Docker Linux 설치 후 설정(`docker` 그룹 = root 수준 권한): https://docs.docker.com/engine/install/linux-postinstall/
- Docker Compose 변수 보간(`${VAR:?err}`, 셸 변수 우선, `.env`): https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/
- GitHub Container registry(GHCR 로그인·PAT classic·기본 비공개): https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry
- GitLab Container registry 인증(토큰 종류·`read_registry`/`write_registry`): https://docs.gitlab.com/user/packages/container_registry/authenticate_with_container_registry/
- GitLab Container registry(이미지 이름 규칙): https://docs.gitlab.com/user/packages/container_registry/
- Spring Boot Actuator 엔드포인트(기본 노출 `health`, 상태 코드): https://docs.spring.io/spring-boot/reference/actuator/endpoints.html

## 관련 페이지

- [[java-appendix-docker]] — 부록 G. 이 부록이 쓰는 `Dockerfile`·`compose.yaml`과 배포 확인 명령
- [[java-appendix-dev-tools]] — 부록 F. Git·GitHub 기초, 브랜치·PR 흐름
- [[guide-java-practice-spring-library]] — 예제 앱인 과제 2 도서 대여 API
- [[java-study-ch09]] — 파이프라인의 `Build & Test` 단계가 실행하는 테스트
- [[java-study-ch11]] — 부록 목록
