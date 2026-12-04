---
title: "부록 G. Docker — 이미지 만들기·실행·배포 확인"
type: synthesis
tags: [java, spring-boot, docker, docker-compose, deployment, mysql, appendix]
sources:
  - wiki/guide-java-practice-spring-library.md
  - wiki/java-study-ch06.md
external:
  - https://docs.spring.io/spring-boot/reference/packaging/container-images/dockerfiles.html
  - https://docs.docker.com/engine/install/ubuntu/
  - https://docs.docker.com/compose/how-tos/startup-order/
  - https://hub.docker.com/_/mysql
created: 2026-12-04
updated: 2026-12-04
description: "과제 2 도서 대여 API를 멀티 스테이지 Dockerfile로 이미지화하고, compose.yaml(app + MySQL 8.4)로 띄우고, Ubuntu 서버에 배포·확인·롤백하는 방법과 운영 명령 치트시트를 모은 부록입니다."
---

# 부록 G. Docker — 이미지 만들기·실행·배포 확인

> 과제 2 "도서 대여 API"([[guide-java-practice-spring-library]])를 컨테이너 이미지로 만들어 Linux 서버에 올리고, 떠 있는 컨테이너를 확인하는 부록입니다. 이 부록의 `Dockerfile`·`compose.yaml`은 부록 H [[java-appendix-jenkins-cicd]]의 Jenkins 파이프라인이 그대로 가져다 씁니다.

## 이 부록을 쓰는 법

| 상황 | 볼 절 |
|---|---|
| Docker 용어부터 헷갈릴 때 | 1절 |
| 과제 2 프로젝트를 이미지로 만들 때 | 2절(Dockerfile) → 3절(compose.yaml)로 로컬에서 먼저 띄움 |
| 서버를 새로 준비할 때 | 4절 |
| 이미지를 서버에 올리고 되돌릴 때 | 5절 |
| 떠 있는 컨테이너를 확인·정리할 때 | 6절 치트시트 |
| 에러가 났을 때 | 7절 |

이 부록의 예제는 아래 버전에서 확인했습니다. 2절·3절의 파일은 2026-12-04에 로컬(Docker Desktop, Compose v2)에서 실제로 빌드하고 띄워, 헬스 체크·API 호출·태그 교체(롤백)까지 동작하는 것을 확인했습니다.

| 항목 | 기준 |
|---|---|
| 앱 | 과제 2 `library` — Spring Boot 4.1.1 · Java 21 · Maven(`./mvnw`) |
| 베이스 이미지 | `eclipse-temurin:21-jdk-noble`(빌드) · `eclipse-temurin:21-jre-noble`(실행) |
| DB | `mysql:8.4` |
| 서버 | Ubuntu 24.04 LTS + Docker Engine + Compose 플러그인(`docker compose`) |
| 이미지 이름 · 태그 | `ghcr.io/example-org/library-api:<커밋 SHA 12자리>` |
| 앱 포트 · 헬스 체크 | 8080 · `/actuator/health` |

예제의 `example-org`, `prod.example.com`, `deploy` 계정은 자리표시자입니다. 자기 GitHub 계정·서버 주소로 바꿔 씁니다.

## 1. 개념 최소한

Docker는 앱과 실행 환경(JRE, OS 라이브러리)을 **이미지** 한 덩어리로 묶어, 어느 서버에서든 같은 모습으로 실행하게 해 주는 도구입니다. VM은 OS 전체를 가상화하지만, 컨테이너는 호스트 커널을 함께 쓰고 프로세스만 격리하므로 가볍고 빨리 뜹니다.

| 용어 | 뜻 | 이 부록에서 |
|---|---|---|
| 이미지 | 실행에 필요한 파일·설정을 층(레이어)으로 쌓은 읽기 전용 묶음 | `library-api:<sha>` |
| 컨테이너 | 이미지를 실행한 프로세스. 지우면 안에서 바뀐 내용도 사라짐 | `app`, `db` 서비스 |
| 레지스트리 | 이미지를 올리고 받는 저장소 | GHCR(`ghcr.io`), GitLab Container Registry, Docker Hub |
| 볼륨 | 컨테이너를 지워도 남는 저장 공간 | MySQL 데이터 `db-data` |
| 네트워크 | 컨테이너끼리 서비스 이름으로 통신하는 가상 네트워크 | 앱이 `db:3306`으로 MySQL 접속 |
| Compose | 여러 컨테이너 구성을 YAML 한 파일로 선언하고 함께 실행하는 도구 | `compose.yaml` |

## 2. Spring Boot 앱 컨테이너화

### 2-1. 앱 쪽 준비 — Actuator·MySQL 드라이버·prod 프로파일

과제 2는 H2 인메모리 DB로 만들었으므로, 컨테이너로 운영하려면 세 가지를 더합니다. `/actuator/health`는 `spring-boot-starter-actuator`가 있어야 생깁니다. Actuator는 기본으로 `health`만 HTTP에 노출하므로 별도 노출 설정은 필요 없습니다.

**추가할 내용** (`pom.xml`의 `<dependencies>` 안):

```xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <scope>runtime</scope>
        </dependency>
```

운영 프로파일은 [[java-study-ch06]] 6.3의 `application-prod.yml`과 같은 규칙(접속 정보는 환경변수, `ddl-auto: validate`)을 따릅니다. 과제 2의 공통 설정은 포트가 8090이므로, 컨테이너 기준 포트 8080을 이 파일에서 지정합니다.

**파일**: src/main/resources/application-prod.yml

```yaml
server:
  port: 8080

spring:
  datasource:
    url: ${PROD_DB_URL}
    username: ${PROD_DB_USERNAME}
    password: ${PROD_DB_PASSWORD}
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false
```

`validate`는 테이블을 만들지 않고 엔티티와 맞는지 검사만 합니다. 그래서 첫 기동 전에 MySQL에 테이블이 있어야 합니다. 아래 스키마는 3절의 compose가 MySQL 첫 기동 때 자동으로 실행합니다(과제 2의 `Book`·`Member`·`Loan` 엔티티 기준, 로컬에서 `validate` 통과 확인).

**파일**: db/init/01-schema.sql

```sql
CREATE TABLE book (
    id     BIGINT       NOT NULL AUTO_INCREMENT,
    isbn   VARCHAR(13)  NOT NULL,
    title  VARCHAR(100) NOT NULL,
    author VARCHAR(50)  NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uk_book_isbn (isbn)
);

CREATE TABLE member (
    id    BIGINT       NOT NULL AUTO_INCREMENT,
    name  VARCHAR(30)  NOT NULL,
    email VARCHAR(100) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uk_member_email (email)
);

CREATE TABLE loan (
    id          BIGINT      NOT NULL AUTO_INCREMENT,
    member_id   BIGINT      NOT NULL,
    book_id     BIGINT      NOT NULL,
    loan_date   DATE        NOT NULL,
    due_date    DATE        NOT NULL,
    return_date DATE,
    status      VARCHAR(20) NOT NULL,
    PRIMARY KEY (id),
    CONSTRAINT fk_loan_member FOREIGN KEY (member_id) REFERENCES member (id),
    CONSTRAINT fk_loan_book   FOREIGN KEY (book_id)   REFERENCES book (id)
);
```

> 스키마가 바뀔 때마다 SQL을 손으로 맞추는 방식은 금방 한계가 옵니다. 실무에서는 Flyway·Liquibase 같은 마이그레이션 도구로 버전 관리합니다(이 부록 범위 밖).

### 2-2. Dockerfile — 멀티 스테이지 + 계층 추출

이미지를 두 단계로 만듭니다. 1단계는 JDK가 든 이미지에서 jar를 빌드하고, 2단계는 JRE만 든 이미지에 결과물만 옮깁니다. 빌드 도구·소스가 최종 이미지에 남지 않아 작고 안전해집니다.

jar를 통째로 복사하지 않고 Spring Boot 공식 문서가 권장하는 **계층 추출**(`-Djarmode=tools ... extract --layers`)을 씁니다. jar가 `dependencies`·`spring-boot-loader`·`snapshot-dependencies`·`application` 네 디렉터리로 풀리고, 잘 안 바뀌는 라이브러리 층을 먼저 복사하므로 코드만 고쳤을 때 마지막 층(수십 KB)만 새로 만들고 받습니다. 로컬 실측에서 `dependencies` 층은 64MB, `application` 층은 33KB였습니다.

**파일**: Dockerfile

```dockerfile
# syntax=docker/dockerfile:1

# ---- 1단계: 빌드 (JDK) ----
FROM eclipse-temurin:21-jdk-noble AS build
WORKDIR /workspace

# 의존성 정의를 먼저 복사한다 — pom.xml이 그대로면 아래 다운로드 레이어를 캐시에서 재사용한다
COPY mvnw pom.xml ./
COPY .mvn/ .mvn/
RUN ./mvnw -B -q dependency:go-offline

# 소스를 복사해 jar를 만든다 (테스트는 CI 단계에서 따로 실행한다)
COPY src/ src/
RUN ./mvnw -B -q package -DskipTests \
 && cp target/*.jar application.jar \
 && java -Djarmode=tools -jar application.jar extract --layers --destination extracted

# ---- 2단계: 실행 (JRE) ----
FROM eclipse-temurin:21-jre-noble
WORKDIR /application

# GHCR에서 이미지를 저장소와 연결한다 (GitHub를 쓰지 않으면 지운다)
LABEL org.opencontainers.image.source=https://github.com/example-org/library-api

# root가 아닌 전용 사용자로 실행한다
RUN groupadd -r spring && useradd --no-log-init -r -g spring spring

# 잘 바뀌지 않는 레이어부터 복사한다 — 코드만 바뀌면 마지막 레이어만 새로 받는다
COPY --from=build /workspace/extracted/dependencies/ ./
COPY --from=build /workspace/extracted/spring-boot-loader/ ./
COPY --from=build /workspace/extracted/snapshot-dependencies/ ./
COPY --from=build /workspace/extracted/application/ ./

USER spring
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "application.jar"]
```

| 줄 | 이유 |
|---|---|
| `21-jdk-noble` / `21-jre-noble` | Java 21과 Ubuntu 24.04(noble) 기반을 태그로 고정. `21-jre`만 쓰면 기반 OS가 바뀔 수 있음(2026-12 기준 `21-jre`는 Ubuntu 26.04 기반) |
| `COPY mvnw pom.xml` → `dependency:go-offline` | `pom.xml`이 그대로면 의존성 다운로드 층을 캐시에서 재사용 |
| `-DskipTests` | 테스트는 CI(부록 H)의 테스트 단계에서 실행. 이미지 빌드는 패키징만 |
| `extract --layers` | Spring Boot 공식 권장 방식. 추출된 `application.jar`는 라이브러리를 `lib/`에서 참조하는 얇은 jar |
| `groupadd -r` · `USER spring` | Docker 공식 모범 사례의 비루트 사용자 생성 방식. 앱이 탈취돼도 컨테이너 root 권한이 없음 |
| `LABEL org.opencontainers.image.source` | GHCR이 이미지를 저장소와 연결하는 라벨. 명령줄 push만으로는 연결되지 않음 |

> Spring Boot 공식 예제는 `bellsoft/liberica-openjre-debian:25-cds`를 쓰고 Java 25의 AOT 캐시 옵션도 소개합니다. 이 교재는 Java 21 기준이라 Temurin 21을 쓰고 AOT 캐시는 생략했습니다.

### 2-3. .dockerignore

`docker build .`는 현재 디렉터리 전체를 빌드 컨텍스트로 Docker에 보냅니다. 빌드에 필요 없는 산출물과 비밀값 파일은 빼야 빌드가 빠르고 `.env`가 이미지에 들어가는 사고를 막습니다.

**파일**: .dockerignore

```text
# 빌드는 컨테이너 안에서 하므로 로컬 산출물은 보내지 않는다
target/
build/
.gradle/

# 비밀값·로컬 설정
.env
*.env

# 버전 관리·IDE
.git/
.idea/
.vscode/
*.iml

# 이미지에 필요 없는 실행 설정
Dockerfile
compose.yaml
db/
```

### 2-4. 대안 — Buildpacks(`spring-boot:build-image`)

Dockerfile 없이 Spring Boot Maven 플러그인이 Cloud Native Buildpacks로 이미지를 만들어 주는 방법도 있습니다. Docker 데몬만 있으면 됩니다.

```bash
./mvnw spring-boot:build-image -Dspring-boot.build-image.imageName=ghcr.io/example-org/library-api:dev
```

| 비교 | Dockerfile (이 부록) | `spring-boot:build-image` |
|---|---|---|
| 작성할 파일 | `Dockerfile`·`.dockerignore` | 없음 (`pom.xml` 설정만) |
| 베이스 이미지 선택 | 직접 지정 | 빌더가 결정 (Boot 4.1 기본 빌더 `paketobuildpacks/builder-noble-java-tiny`) |
| 계층 분리 | `extract --layers`로 직접 | 자동 |
| 학습 가치 | 이미지 구조가 다 보임 | 편하지만 내부가 감춰짐 |

Gradle 프로젝트라면 같은 기능이 `./gradlew bootBuildImage`입니다. 이 부록은 이미지 구조를 이해하는 것이 목적이라 Dockerfile 방식을 기본으로 씁니다.

## 3. compose.yaml — app + MySQL 8.4

앱과 DB를 함께 띄우는 선언 파일입니다. 파일 이름은 Docker 공식 기본값인 `compose.yaml`을 씁니다(`docker-compose.yml`도 하위 호환으로 읽지만 `compose.yaml`이 우선). 맨 위의 `version:` 키는 쓰지 않습니다. Compose 명세에서 obsolete로 정해져 있어, 넣으면 경고만 나옵니다.

**파일**: compose.yaml

```yaml
services:
  app:
    build: .
    image: ghcr.io/example-org/library-api:${IMAGE_TAG:?IMAGE_TAG is required}
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: prod
      PROD_DB_URL: jdbc:mysql://db:3306/library
      PROD_DB_USERNAME: library
      PROD_DB_PASSWORD: ${MYSQL_PASSWORD:?MYSQL_PASSWORD를 .env에 지정하세요}
      JDK_JAVA_OPTIONS: -XX:MaxRAMPercentage=75.0
      TZ: Asia/Seoul
    mem_limit: 768m
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-fsS", "http://localhost:8080/actuator/health"]
      interval: 10s
      timeout: 3s
      retries: 5
      start_period: 60s
    restart: unless-stopped

  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:?MYSQL_ROOT_PASSWORD를 .env에 지정하세요}
      MYSQL_DATABASE: library
      MYSQL_USER: library
      MYSQL_PASSWORD: ${MYSQL_PASSWORD:?MYSQL_PASSWORD를 .env에 지정하세요}
      TZ: Asia/Seoul
    volumes:
      - db-data:/var/lib/mysql
      - ./db/init:/docker-entrypoint-initdb.d:ro
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "--silent"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 30s
    restart: unless-stopped

volumes:
  db-data:
```

| 설정 | 의미 |
|---|---|
| `build: .` + `image:` | 로컬에서는 `--build`로 이 이름의 이미지를 빌드하고, 서버에서는 같은 이름을 레지스트리에서 pull |
| `${IMAGE_TAG:?...}` | 태그가 비면 Compose가 오류로 멈춤. 엉뚱한 태그로 뜨는 일을 막음(부록 H도 이 변수로 태그를 넘김) |
| `${MYSQL_PASSWORD:?...}` | 비밀번호는 `compose.yaml`이 아니라 같은 디렉터리의 `.env`에서 읽음 |
| `PROD_DB_URL`의 `db` | 같은 Compose 네트워크 안에서는 서비스 이름이 호스트 이름 |
| `depends_on.condition: service_healthy` | DB 헬스 체크가 healthy가 된 뒤에 앱을 시작 |
| `mysqladmin ping -h 127.0.0.1` | 서버가 실행 중이면 0(접속 거부여도 0)을 돌려주므로 비밀번호 없이 검사 가능. 공식 이미지는 초기화 스크립트를 네트워크를 끈 임시 서버(`--skip-networking`)로 실행하므로, TCP(127.0.0.1)로 물어야 초기화 도중을 healthy로 오인하지 않음 |
| `curl -fsS .../actuator/health` | 앱 헬스 체크. `eclipse-temurin` noble 이미지에는 `curl`이 들어 있음(실측). Alpine 계열 이미지라면 없을 수 있음 |
| `mem_limit` + `MaxRAMPercentage=75.0` | 컨테이너 메모리 768MB, 힙 상한은 그 75%. 옵션 없이 두면 JVM 기본값 25%(192MB)만 씀 |
| `JDK_JAVA_OPTIONS` | `java` 런처가 읽어 명령줄 앞에 붙이는 환경변수(JDK 공식 문서). 기동 로그에 `Picked up JDK_JAVA_OPTIONS`가 찍힘 |
| `./db/init` → `/docker-entrypoint-initdb.d` | MySQL 이미지는 데이터 디렉터리가 비어 있는 첫 기동 때만 이 안의 `.sql`을 알파벳순으로 실행 |
| `restart: unless-stopped` | 비정상 종료·서버 재부팅 뒤 자동 재시작. 사람이 멈춘 컨테이너는 다시 띄우지 않음 |
| `db`에 `ports` 없음 | MySQL을 서버 밖에 열지 않음. 앱만 컨테이너 네트워크로 접속 |

JVM 메모리 동작([[java-study-ch10]])은 컨테이너에서 이렇게 연결됩니다. JDK 21에서는 `UseContainerSupport`가 기본으로 켜져 있어 JVM이 컨테이너 메모리 한도를 인식하므로, ch10의 예시처럼 `-XX:+UseContainerSupport`를 따로 적지 않아도 됩니다. 다만 힙 비율 기본값이 25%라서 비율은 직접 정합니다. 힙 외에도 메타스페이스·스레드 스택·버퍼가 메모리를 쓰므로 100%로 잡으면 7절의 OOMKilled가 납니다.

`.env`는 `compose.yaml` 옆에 두는 비밀값 파일입니다. git에 넣지 않습니다(`.gitignore`에 `.env` 추가).

**파일**: .env

```bash
MYSQL_ROOT_PASSWORD=change-me-root
MYSQL_PASSWORD=change-me-app
```

로컬에서 빌드하고 띄워 봅니다. `--build`는 이미지를 새로 빌드하고, `--wait`는 모든 서비스가 healthy가 될 때까지 기다립니다.

```bash
export IMAGE_TAG=dev
docker compose config --quiet && echo "compose 설정 정상"
docker compose up -d --build --wait
docker compose ps
curl -s http://localhost:8080/actuator/health
```

```text
예상 결과
compose 설정 정상
Container library-db-1  Healthy
Container library-app-1  Healthy
NAME            ...   STATUS                PORTS
library-app-1   ...   running (healthy)     0.0.0.0:8080->8080/tcp
library-db-1    ...   running (healthy)     3306/tcp, 33060/tcp
{"groups":["liveness","readiness"],"status":"UP"}
```

컨테이너 이름의 `library`는 프로젝트 이름이며, Compose가 `compose.yaml`이 있는 디렉터리 이름에서 가져옵니다. 다 보고 나면 `docker compose down`으로 내립니다. `down -v`는 DB 볼륨까지 지우므로 데이터가 사라집니다.

## 4. Ubuntu 24.04 서버에 Docker Engine 설치

Docker 공식 문서의 apt 저장소 방식입니다. Ubuntu 배포판의 `docker.io` 패키지가 아니라 Docker가 직접 배포하는 `docker-ce`와 Compose 플러그인을 설치합니다.

**1) 충돌 패키지 제거** — 배포판 패키지가 깔려 있으면 먼저 지웁니다.

```bash
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc | cut -f1)
```

**2) Docker apt 저장소 등록** — 서명 키를 `/etc/apt/keyrings`에 받고, deb822 형식의 `docker.sources` 파일을 만듭니다.

```bash
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```

**3) 패키지 설치와 확인**

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo docker run hello-world
docker compose version
```

```text
예상 결과
Hello from Docker! 로 시작하는 안내문이 출력된다.
Docker Compose version v2.x.x 형태로 버전이 출력된다.
```

Compose는 `docker compose`(공백, 플러그인)로 실행합니다. 하이픈이 붙은 `docker-compose`는 Python으로 만든 Compose v1의 명령이며, 현재 지원되는 CLI가 아닙니다.

**4) 부팅 시 자동 시작** — 서버 재부팅 뒤 `restart: unless-stopped` 컨테이너가 다시 뜨려면 Docker 서비스가 자동 시작돼야 합니다.

```bash
sudo systemctl enable docker.service
sudo systemctl enable containerd.service
```

**5) sudo 없이 docker 쓰기 (선택)**

```bash
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker
docker run hello-world
```

> **보안 주의**: Docker 공식 문서는 `docker` 그룹이 **root와 같은 권한**을 준다고 경고합니다. 이 그룹의 사용자는 호스트 파일 시스템을 컨테이너에 마운트해 무엇이든 바꿀 수 있습니다. 배포 전용 계정(`deploy`)에만 주고, 여러 사람이 쓰는 계정에는 주지 않습니다.

> **방화벽 주의**: `ports:`로 공개한 컨테이너 포트는 ufw·firewalld 규칙을 거치지 않습니다(Docker 공식 문서 경고). 그래서 3절의 `db`는 포트를 공개하지 않습니다. 앱 앞에 nginx 같은 리버스 프록시를 두는 구성이라면 앱 포트를 `"127.0.0.1:8080:8080"`처럼 루프백에만 엽니다.

## 5. 배포 절차 — push → pull → up → 확인 → 롤백

배포의 단위는 **커밋 SHA를 태그로 붙인 이미지**입니다. `latest`처럼 내용이 바뀌는 태그를 쓰면 서버에 어떤 코드가 떠 있는지, 어디로 되돌려야 하는지 알 수 없습니다. 태그를 커밋과 1:1로 묶어 두면 롤백은 "이전 태그로 다시 띄우기"가 됩니다. 서버에는 지금 떠 있는 태그를 `deployed.tag` 파일에 적어 두며, 부록 H의 Jenkins 파이프라인도 같은 파일을 읽고 씁니다.

![Docker 이미지 배포·확인·롤백 흐름](assets/diagrams/java-appendix-docker-deploy-flow.svg){ loading=lazy }

### 단계별 자세히

**1) 이미지 빌드** — 저장소 루트에서 커밋 SHA 12자리를 태그로 빌드합니다. Apple Silicon(arm64) Mac에서 빌드해 amd64 서버에 올릴 때는 `--platform linux/amd64`가 필요합니다(7절 아키텍처 불일치). CI 서버가 amd64라면 일반 `docker build`로 충분합니다.

```bash
export IMAGE_TAG=$(git rev-parse --short=12 HEAD)
docker build --platform linux/amd64 -t ghcr.io/example-org/library-api:$IMAGE_TAG .
```

**2) 레지스트리 로그인** — 토큰은 명령줄 인자 대신 표준 입력으로 넘겨 셸 기록에 남지 않게 합니다. GHCR은 `write:packages` 권한(받기만 하면 `read:packages`)의 personal access token (classic)을 씁니다.

```bash
echo "$CR_PAT" | docker login ghcr.io -u <GitHub 사용자명> --password-stdin
```

| 레지스트리 | 로그인 주소 | 이미지 이름 | 토큰 권한 |
|---|---|---|---|
| GHCR | `ghcr.io` | `ghcr.io/<계정>/library-api` | push `write:packages`, pull `read:packages` |
| GitLab | `registry.gitlab.com` | `registry.gitlab.com/<그룹>/<프로젝트>` | push `read_registry`+`write_registry`, pull `read_registry` |
| Docker Hub | (생략) | `<사용자명>/library-api` | Docker Hub access token |

로그인 정보는 credential store가 없으면 `~/.docker/config.json`에 base64(암호화 아님)로 저장됩니다. 서버에는 pull 전용(`read:packages`) 토큰만 두는 것이 안전합니다. GHCR에 처음 올린 패키지는 기본이 비공개입니다.

**3) push**

```bash
docker push ghcr.io/example-org/library-api:$IMAGE_TAG
```

**4) 서버 준비와 pull** — 서버의 `/opt/library-api`에 `compose.yaml`, `.env`(권한 600), `db/init/01-schema.sql`을 둡니다. 소스 코드는 서버에 필요 없습니다.

```bash
# 개발 PC에서 한 번 복사
ssh deploy@prod.example.com 'sudo mkdir -p /opt/library-api && sudo chown deploy: /opt/library-api'
scp -r compose.yaml db deploy@prod.example.com:/opt/library-api/

# 서버에서
cd /opt/library-api
vi .env && chmod 600 .env                     # 3절의 .env 내용을 운영 비밀번호로
export IMAGE_TAG=<1단계의 SHA>
docker compose pull app
```

**5) 컨테이너 교체** — 이미지가 바뀐 서비스만 멈추고 새로 만듭니다. DB 볼륨은 그대로 유지됩니다.

```bash
docker compose up -d --wait
```

**6) 확인과 태그 기록** — 셋 다 정상이면 지금 태그를 기록합니다.

```bash
docker compose ps
docker compose logs app --tail 50
curl -fsS http://localhost:8080/actuator/health && echo "$IMAGE_TAG" > deployed.tag
```

```text
예상 결과
library-api-app-1   ...   running (healthy)   0.0.0.0:8080->8080/tcp
{"groups":["liveness","readiness"],"status":"UP"}
```

**7) 롤백** — 새 버전이 이상하면 `deployed.tag`에 남은 이전 태그로 다시 띄웁니다. 이미지는 서버에 남아 있으므로 보통 pull 없이 바로 됩니다(이미지를 지웠다면 `pull`부터).

```bash
export IMAGE_TAG=$(cat deployed.tag)
docker compose up -d --wait
docker inspect --format '{{.Config.Image}}' library-api-app-1
```

```text
예상 결과
ghcr.io/example-org/library-api:<이전 SHA>
```

> 롤백은 이미지만 되돌립니다. 새 버전이 DB 스키마를 바꿨다면 이전 앱이 새 스키마와 맞지 않을 수 있으므로, 스키마 변경은 이전 버전과도 호환되게(컬럼 추가 먼저, 삭제는 나중) 나눠서 배포합니다.

서버에서 `docker compose` 명령은 매번 `compose.yaml`을 해석하므로 `IMAGE_TAG`가 비면 `ps`·`logs`까지 `required variable IMAGE_TAG is missing a value`로 멈춥니다. 접속하면 먼저 `export IMAGE_TAG=$(cat deployed.tag)`를 실행하거나, 변수가 필요 없는 `docker ps`·`docker logs library-api-app-1`을 씁니다.

## 6. 확인·운영 명령 치트시트

`docker compose ...`는 `compose.yaml`이 있는 디렉터리에서 실행하고 서비스 이름(`app`, `db`)을 씁니다. `docker ...`는 컨테이너 이름(`library-api-app-1`)이나 ID를 씁니다. 아래 명령은 로컬에서 실제로 실행해 확인했습니다.

### 상태

| 명령 | 보는 것 |
|---|---|
| `docker compose ps` | 서비스별 상태·헬스(`running (healthy)`)·포트 |
| `docker ps -a` | 서버의 모든 컨테이너(멈춘 것 포함)와 종료 코드 |
| `docker stats --no-stream` | 컨테이너별 CPU·메모리 사용량 / 한도 (`279MiB / 768MiB`) |
| `docker compose top app` | 컨테이너 안 프로세스(실행 UID 확인 가능) |

### 로그

| 명령 | 보는 것 |
|---|---|
| `docker compose logs -f --tail 100 app` | 최근 100줄부터 실시간 추적 (`Ctrl+C`로 종료, 컨테이너는 계속 실행) |
| `docker compose logs --since 10m app` | 최근 10분 로그 |
| `docker logs -t library-api-app-1` | 줄마다 타임스탬프 표시 |
| `docker compose logs db` | MySQL 초기화·접속 오류 |

### 내부 확인

| 명령 | 보는 것 |
|---|---|
| `docker compose exec app sh` | 실행 중인 앱 컨테이너 셸 (`exit`로 나옴) |
| `docker compose exec app id` | 실행 사용자 (`uid=999(spring)`이면 비루트) |
| `docker compose exec app date` | 컨테이너 시간대 (`KST`) |
| `docker compose exec db mysql -ulibrary -p --default-character-set=utf8mb4 library` | DB 직접 조회 (비밀번호는 프롬프트에 입력) |
| `docker inspect --format '{{.State.Health.Status}}' library-api-app-1` | 헬스 상태 `starting`·`healthy`·`unhealthy` |
| `docker inspect --format '{{json .State.Health}}' library-api-app-1` | 최근 헬스 체크 출력·실패 횟수 |
| `docker inspect --format '{{.State.OOMKilled}} {{.State.ExitCode}} {{.RestartCount}}' library-api-app-1` | 메모리 초과 강제 종료 여부·종료 코드·재시작 횟수 |
| `docker inspect --format '{{.Config.Image}}' library-api-app-1` | 지금 떠 있는 이미지 태그 |

### 헬스 체크

| 명령 | 보는 것 |
|---|---|
| `curl -fsS http://localhost:8080/actuator/health` | 전체 상태. `UP`이면 200, `DOWN`·`OUT_OF_SERVICE`면 503. DataSource가 있으면 DB 연결도 함께 검사 |
| `curl -fsS http://localhost:8080/actuator/health/liveness` | 프로세스가 살아 있는지 (Boot 4.1.1에서 기본 활성, 실측) |
| `curl -fsS http://localhost:8080/actuator/health/readiness` | 요청을 받을 준비가 됐는지 |

### 네트워크·포트

| 명령 | 보는 것 |
|---|---|
| `docker port library-api-app-1` | 공개된 포트 매핑 (`8080/tcp -> 0.0.0.0:8080`) |
| `docker network ls` | 네트워크 목록 (Compose가 만든 `library-api_default`) |
| `docker network inspect library-api_default` | 네트워크에 붙은 컨테이너와 IP |
| `sudo ss -ltnp \| grep 8080` | 호스트에서 8080을 잡고 있는 프로세스 |

### 이미지

| 명령 | 보는 것 |
|---|---|
| `docker images ghcr.io/example-org/library-api` | 서버에 남은 태그 목록(롤백 후보) |
| `docker history ghcr.io/example-org/library-api:<sha>` | 층별 크기·명령 (계층 추출이 됐는지 확인) |
| `docker image inspect --format '{{.Os}}/{{.Architecture}}' <이미지>` | 이미지 아키텍처 (`linux/amd64`) |
| `docker rmi <이미지:태그>` | 특정 태그 삭제 |
| `docker image prune` | 태그 없는(dangling) 이미지만 삭제 |

### 정리

| 명령 | 지우는 것 | 주의 |
|---|---|---|
| `docker system df` | (보기만) 이미지·컨테이너·볼륨·빌드 캐시 용량 | — |
| `docker system prune` | 멈춘 컨테이너, 안 쓰는 네트워크, dangling 이미지, 빌드 캐시 | 볼륨은 기본으로 지우지 않음 |
| `docker system prune -a` | 위 + 컨테이너가 안 쓰는 **모든** 이미지 | 롤백용 이전 태그도 지워짐 → 롤백 때 다시 pull |
| `docker system prune --volumes` | 위 + 안 쓰는 익명 볼륨 | 이름 있는 볼륨(`db-data`)은 해당 없음 |
| `docker compose down -v` | 이 프로젝트의 컨테이너·네트워크·**볼륨** | DB 데이터 삭제. 운영 서버에서 쓰지 않음 |

### 재시작·업데이트·롤백

| 명령 | 하는 일 |
|---|---|
| `docker compose pull app` | `IMAGE_TAG`의 이미지를 받음 |
| `docker compose up -d --wait` | 설정·이미지가 바뀐 서비스만 다시 만들고 healthy까지 대기 |
| `docker compose up -d --force-recreate app` | 바뀐 것이 없어도 다시 만듦 |
| `docker compose restart app` | 같은 컨테이너를 재시작 (`.env`·이미지 변경은 반영 안 됨) |
| `docker compose stop` / `start` | 컨테이너를 지우지 않고 멈춤·시작 |
| `docker compose down` | 컨테이너·네트워크 삭제 (볼륨 유지) |
| `export IMAGE_TAG=$(cat deployed.tag) && docker compose up -d --wait` | 기록된 태그로 롤백 |

## 7. 자주 나는 문제

| 증상 | 원인 | 확인 명령 | 해결 |
|---|---|---|---|
| `Bind for 0.0.0.0:8080 failed: port is already allocated` | 같은 호스트 포트를 다른 컨테이너·프로세스가 사용 (예: 같은 서버의 Jenkins가 8080) | `docker ps --filter publish=8080` · `sudo ss -ltnp \| grep 8080` | 기존 것을 멈추거나 `ports`를 `"8081:8080"`처럼 호스트 쪽만 바꿈 |
| 앱 로그에 `Communications link failure` 후 재시작 반복 | MySQL이 준비되기 전에 앱이 접속 | `docker compose ps`(db가 healthy인지) · `docker compose logs db` | `depends_on`에 `condition: service_healthy`, db 헬스 체크의 `start_period`·`retries`를 늘림 |
| `Schema-validation: missing table [book]` | 볼륨이 이미 있어 `/docker-entrypoint-initdb.d` 스크립트가 실행되지 않음(첫 기동 때만 실행) | `docker compose exec db mysql -ulibrary -p library -e 'SHOW TABLES'` | 스키마를 수동 실행. 로컬이라면 `down -v` 뒤 재기동(데이터 삭제) |
| 컨테이너가 `Exited (137)`, 재시작 반복 | 메모리 한도 초과로 커널이 강제 종료(OOM kill) | `docker inspect --format '{{.State.OOMKilled}}' library-api-app-1`이 `true` | `mem_limit`을 올리거나 `MaxRAMPercentage`를 낮춤. 힙 밖 메모리 몫을 남김([[java-study-ch10]]) |
| `permission denied while trying to connect to the Docker daemon socket` | 현재 사용자가 `docker` 그룹이 아님 | `groups` | 4절 5)로 그룹 추가 후 재로그인. 또는 `sudo` 사용 |
| 빌드 중 `./mvnw: Permission denied` | Windows에서 커밋해 `mvnw` 실행 권한이 빠짐 | `git ls-files -s mvnw` (`100644`이면 권한 없음) | `git update-index --chmod=+x mvnw` 후 커밋 |
| 마운트한 파일을 앱이 못 읽음 | 컨테이너가 비루트(`spring`, UID 999)라 호스트 파일 권한이 맞지 않음 | `ls -ln <호스트 경로>` · `docker compose exec app id` | 파일을 읽기 가능 권한으로 두거나 소유 UID를 맞춤 |
| 로그·`LocalDate.now()`가 9시간 어긋남 | 컨테이너 기본 시간대가 UTC | `docker compose exec app date` | `TZ: Asia/Seoul` 환경변수(Temurin noble 이미지에 tzdata 있음, 실측). 서버·DB·앱 시간대를 하나로 맞춤 |
| 서버에서 `exec format error` 또는 `no matching manifest for linux/amd64` | arm64 Mac에서 빌드한 arm64 이미지를 amd64 서버에서 실행 | `docker image inspect --format '{{.Os}}/{{.Architecture}}' <이미지>` | `docker build --platform linux/amd64 ...`로 다시 빌드. 두 아키텍처 모두 필요하면 `docker buildx build --platform linux/amd64,linux/arm64 -t <이미지> --push .` |
| 앱은 뜨는데 `unhealthy` | 헬스 체크 명령 자체가 실패 (이미지에 `curl` 없음, 포트 불일치) | `docker inspect --format '{{json .State.Health}}' library-api-app-1` | 헬스 체크 출력의 오류를 보고 명령·포트를 고침 |
| `the attribute version is obsolete` 경고 | `compose.yaml` 맨 위에 `version:` 키 | — | `version:` 줄 삭제 |
| `required variable IMAGE_TAG is missing a value` | `IMAGE_TAG` 없이 `docker compose` 실행 | `echo $IMAGE_TAG` | `export IMAGE_TAG=$(cat deployed.tag)` |

## 원본 출처

- 과제 2 프로젝트 구성: [[guide-java-practice-spring-library]] · 프로파일 규칙: [[java-study-ch06]] 6.3
- Spring Boot — Dockerfiles(계층 추출, `-Djarmode=tools extract --layers`): https://docs.spring.io/spring-boot/reference/packaging/container-images/dockerfiles.html
- Spring Boot — Efficient container images(기본 4계층): https://docs.spring.io/spring-boot/reference/packaging/container-images/efficient-images.html
- Spring Boot Maven 플러그인 build-image (4.1 기본 빌더): https://docs.spring.io/spring-boot/4.1/maven-plugin/build-image.html
- Spring Boot Actuator 엔드포인트(기본 노출 `health`, liveness/readiness 그룹, `db` 헬스 지표): https://docs.spring.io/spring-boot/reference/actuator/endpoints.html
- Docker — Dockerfile 모범 사례(멀티 스테이지, `.dockerignore`, 비루트 사용자): https://docs.docker.com/build/building/best-practices/
- Docker — Ubuntu 설치(apt 저장소, deb822, 방화벽 경고): https://docs.docker.com/engine/install/ubuntu/
- Docker — Linux 설치 후 작업(`docker` 그룹 = root 권한 경고, systemd 자동 시작): https://docs.docker.com/engine/install/linux-postinstall/
- Docker Compose — 애플리케이션 모델(`compose.yaml` 기본 파일명): https://docs.docker.com/compose/intro/compose-application-model/
- Docker Compose — `version` 키 obsolete: https://docs.docker.com/reference/compose-file/version-and-name/
- Docker Compose — 기동 순서(`depends_on` `service_healthy`): https://docs.docker.com/compose/how-tos/startup-order/
- Docker Compose — 워크로드 명세(`depends_on`·`healthcheck`): https://docs.docker.com/reference/compose-file/workload-spec/
- Docker Compose — 컨테이너 명세(`mem_limit`): https://docs.docker.com/reference/compose-file/container-spec/
- Docker Compose — 빌드 명세(`build`+`image` 동작): https://docs.docker.com/reference/compose-file/build/
- Docker Compose — 변수 보간(`.env`, `${VAR:?err}`, `docker compose config`): https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/
- Docker Compose — 역사(v1 `docker-compose`, 현재 지원 CLI): https://docs.docker.com/compose/intro/history/
- Docker CLI — `docker compose up`: https://docs.docker.com/reference/cli/docker/compose/up/
- Docker CLI — `docker logs`: https://docs.docker.com/reference/cli/docker/container/logs/
- Docker CLI — `docker login`(`--password-stdin`, 자격 증명 저장): https://docs.docker.com/reference/cli/docker/login/
- Docker CLI — `docker system prune`: https://docs.docker.com/reference/cli/docker/system/prune/
- Docker — 리소스 제약(메모리 한도, OOM): https://docs.docker.com/engine/containers/resource_constraints/
- Docker — 멀티 플랫폼 빌드(`--platform`): https://docs.docker.com/build/building/multi-platform/
- GitHub — Container registry(로그인, 토큰 권한, 기본 비공개, `org.opencontainers.image.source`): https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry
- GitLab — Container registry 인증(토큰 종류·권한): https://docs.gitlab.com/user/packages/container_registry/authenticate_with_container_registry/
- Docker Hub — eclipse-temurin 공식 이미지: https://hub.docker.com/_/eclipse-temurin
- Docker Hub — mysql 공식 이미지(환경변수, `/docker-entrypoint-initdb.d`, `_FILE` 시크릿): https://hub.docker.com/_/mysql
- MySQL — mysqladmin(`ping` 반환값): https://dev.mysql.com/doc/refman/8.4/en/mysqladmin.html
- Git — `git update-index --chmod`: https://git-scm.com/docs/git-update-index
- JDK 21 `java` 명령(`UseContainerSupport` 기본 true, `JDK_JAVA_OPTIONS`): https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html

## 관련 페이지

- [[java-appendix-jenkins-cicd]] — 부록 H. 이 부록의 `Dockerfile`·`compose.yaml`로 Jenkins가 테스트→이미지 push→승인→배포·롤백을 자동화
- [[guide-java-practice-spring-library]] — 과제 2 도서 대여 API. 이 부록이 컨테이너로 만드는 앱
- [[java-study-ch06]] — 6.3 프로파일 분리. `application-prod.yml`과 환경변수 주입 규칙의 출처
- [[java-study-ch10]] — JVM 메모리·GC. 컨테이너 메모리 한도와 `MaxRAMPercentage`, OOMKilled 해석
- [[java-appendix-dev-tools]] — 부록 F. Git·GitHub. 커밋 SHA 태그와 GHCR이 기대는 저장소 흐름
