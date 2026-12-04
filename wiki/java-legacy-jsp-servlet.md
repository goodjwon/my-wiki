---
title: "보관 — JSP·서블릿 실습(레거시)"
type: synthesis
tags: [java, jsp, servlet, legacy, archive]
sources:
  - wiki/java-study-ch11.md
  - java-study/java-study-ch11-부록.md
created: 2026-12-04
updated: 2026-12-04
description: "JSP 기본 문법, JSP Model 1 블로그 실습, 블로그 미니프로젝트의 JDBC+JSP·서블릿 단계를 보관한 레거시 자료입니다."
robots: noindex
---

# 보관 — JSP·서블릿 실습(레거시)

!!! warning "레거시 자료"

    현재 교재 기준(Spring Boot 4)과 다른 레거시 자료이며 버전이 섞여 있습니다. Java 웹 개발이 서블릿·JSP에서 Spring MVC로 발전해 온 흐름을 비교해 볼 때만 참고하고, 실습은 [[java-study-ch06]] 이후의 Spring Boot 기준으로 진행합니다.

## 1. JSP 기본 개념

### 개요
이 문서는 JSP의 가장 기본적인 문법과 실행 흐름을 빠르게 훑어보기 위한 예제 모음입니다. 최신 Spring Boot 중심 개발 흐름에서는 JSP를 직접 사용할 일이 줄었지만, 서버 사이드 렌더링과 서블릿 기반 웹 구조를 이해하는 데에는 여전히 참고 가치가 있습니다.

### 어떻게 활용하면 좋은가
- JSP를 처음 볼 때 문법 요소를 한 번에 정리하는 용도로 읽습니다.
- 스크립틀릿, 내장 객체, 폼 처리 방식이 어떤 한계를 가지는지도 함께 봅니다.
- 현대적인 Spring MVC + 템플릿 엔진 구조와 비교하며 읽으면 더 도움이 됩니다.

### 예제 구성

#### 1. 기본 JSP 페이지
- 선언부, 스크립틀릿, 표현식을 함께 보여주는 예제

#### 2. 폼 처리 예제
- 입력 페이지와 처리 페이지를 나눠 요청 흐름을 확인하는 예제

#### 3. 내장 객체 예제
- `request`, `response`, `session`, `application`, `out` 사용 예제

#### 4. JavaBean 사용 예제
- `<jsp:useBean>`, `<jsp:setProperty>`, `<jsp:getProperty>` 흐름 확인

### 예제 1. 기본 JSP 페이지
```
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>JSP 기본 예제</title>
</head>
<body>
    <h1>Hello JSP World!</h1>

    <%! 
        private String getMessage() {
            return "JSP에서 메소드를 통해 생성된 메시지입니다.";
        }
    %>

    <%
        String greeting = "JSP의 세계에 오신 것을 환영합니다!";
    %>

    <p><%= greeting %></p>
    <p><%= getMessage() %></p>
</body>
</html>
```

#### 해설
이 예제는 JSP가 HTML 안에 Java 코드를 직접 끼워 넣는 방식으로 동작한다는 점을 보여줍니다. 선언부, 스크립틀릿, 표현식이 각각 어떤 역할을 하는지 구분하는 것이 핵심입니다.

### 예제 2. 폼 처리 예제
```
<form action="processForm.jsp" method="post">
    <input type="text" name="name" required>
    <input type="email" name="email" required>
    <input type="submit" value="제출">
</form>
```

#### 해설
입력 페이지와 결과 페이지를 분리해 요청이 서버로 전달되는 흐름을 이해하는 예제입니다. `request.getParameter()`가 어떻게 동작하는지 확인하기 좋습니다.

### 예제 3. JSP 내장 객체
```
<p>서버 이름: <%= request.getServerName() %></p>
<p>세션 ID: <%= session.getId() %></p>
<p>서버 정보: <%= application.getServerInfo() %></p>
```

#### 해설
JSP는 별도 선언 없이 여러 내장 객체를 제공합니다. 다만 이런 접근은 뷰와 로직이 강하게 결합되기 쉬워, 현재는 컨트롤러와 템플릿 역할을 분리하는 방식이 더 일반적입니다.

### 예제 4. JavaBean 사용
```
<jsp:useBean id="user" class="dev.wonslab.beans.User" scope="session" />
<jsp:setProperty name="user" property="name" param="name" />
<jsp:getProperty name="user" property="name" />
```

#### 해설
JSP는 JavaBean과 결합해 폼 데이터를 객체에 바인딩하는 기본 방식을 제공합니다. 현재 기준으로 보면 단순한 데이터 바인딩의 초기 형태를 이해하는 정도로 보는 것이 적절합니다.

### 실행 방법
- Tomcat을 실행합니다.
- 브라우저에서 예제 JSP 파일 경로로 직접 접속합니다.
- 폼 예제는 입력 페이지와 결과 페이지를 함께 확인합니다.

### 체크 포인트
- 선언부, 스크립틀릿, 표현식의 차이를 이해했는가
- 내장 객체가 무엇을 의미하는지 구분할 수 있는가
- JSP가 왜 로직과 화면을 쉽게 섞게 되는지 이해했는가
- 현재 기준에서 JSP보다 템플릿 엔진이나 API + 프론트엔드 분리가 왜 선호되는지 설명할 수 있는가

### 정리
JSP 예제는 지금 실무의 주류 기술을 배우는 문서라기보다, Java 웹 개발이 어떤 방식으로 발전해왔는지 이해하는 참고 자료에 가깝습니다. 서블릿, 요청-응답 흐름, 서버 렌더링의 기초를 이해하는 데는 여전히 의미가 있습니다.

### 한 줄 정리
JSP 예제의 핵심은 최신 기술을 익히는 것보다, Java 웹 개발의 기본 요청 처리 흐름을 이해하는 데 있습니다.

## 2. Java/JSP(Model 1) 기반 블로그 개발 실습 가이드

### 개요

이 문서는 JSP Model 1 방식으로 블로그를 만드는 과정을 정리한 레거시 실습 가이드입니다.

현재 책 본문에서는 직접 다루지 않지만, `JSP 기본 개념 예제`(1절)와 `블로그 작성하기 미니프로젝트`([[guide-java-mini-projects]] 6절)를 더 구체적인 코드 수준에서 연결해 보고 싶을 때 참고 자료로 사용할 수 있습니다.


### 1. 실습 프로세스 개요

1. **환경 설정**
    - IntelliJ IDEA, JDK 17, Apache Tomcat 10, MySQL Server 설치 및 연동
    - DB 관리 도구 설치 (선택 사항)
2. **프로젝트 생성**
    - IntelliJ에서 Dynamic Web Project 또는 Maven/Gradle 웹 프로젝트 생성
    - `pom.xml` 또는 `build.gradle`에 의존성 추가 (8번 절의 build.gradle 예시 참고)
3. **데이터베이스 설계 및 구축**
    - 테이블 스키마 설계 (4번 절의 데이터베이스 스키마 예시 참고)
    - SQL 스크립트 실행하여 테이블 생성
4. **모델(Model) 구현 (Java)**
    - DTO/VO: 데이터 전송 객체 (`User.java`, `Post.java`, `Session.java` 등), Java Bean 규약 준수
    - DAO: 데이터베이스 접근 로직 (JDBC 활용), 별도 Java 클래스로 분리 권장
    - Util: DB 연결, 비밀번호 해싱, 세션 관리 등 유틸리티 클래스, 별도 Java 클래스 권장
    - Service: 인증 로직, 세션 관리 로직 등 비즈니스 로직 (선택 사항)
5. **뷰(View) 및 로직 처리 구현 (JSP)**
    - JSP 페이지 작성: 기능별 JSP 파일 생성 (`login_form.jsp`, `login_action.jsp` 등)
    - 인증 필터: 로그인 필요 페이지 접근 제어
    - 세션 관리: 로그인 상태 유지 및 자동 로그아웃 처리
6. **테스트 및 디버깅**
    - Tomcat 서버 실행 및 IntelliJ 디버거 활용
7. **배포 (선택 사항)**
    - WAR 파일 생성 및 배포

### 2. 프로젝트 구조 예시 (Maven 기준)

이 가이드 전체에서 만들 파일의 배치입니다. 이후 5~9번 절의 코드 파일 경로는 모두 이 트리를 기준으로 합니다.

```text
my-blog/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/myblog/
│   │   │       ├── dao/
│   │   │       │   ├── UserDAO.java
│   │   │       │   ├── PostDAO.java
│   │   │       │   ├── CategoryDAO.java
│   │   │       │   └── SessionDAO.java (선택)
│   │   │       ├── dto/
│   │   │       │   ├── User.java
│   │   │       │   ├── Post.java
│   │   │       │   ├── Category.java
│   │   │       │   └── UserSession.java
│   │   │       ├── util/
│   │   │       │   ├── PasswordUtil.java
│   │   │       │   ├── DBConnection.java
│   │   │       │   └── SessionUtil.java
│   │   │       └── service/ (선택사항)
│   │   │           ├── AuthService.java
│   │   │           └── SessionService.java
│   │   ├── resources/
│   │   └── webapp/
│   │       ├── WEB-INF/
│   │       │   ├── lib/
│   │       │   └── web.xml
│   │       ├── css/
│   │       ├── js/
│   │       ├── images/
│   │       ├── user/
│   │       │   ├── login_form.jsp => 로그인 입력폼
│   │       │   ├── login_action.jsp => 로그인 처리
│   │       │   ├── logout_action.jsp => 로그아웃 처리
│   │       │   ├── signup_form.jsp => 회원가입 폼
│   │       │   ├── signup_action.jsp => 회원가입 처리
│   │       │   ├── profile.jsp => 프로필 조회 (로그인 필요)
│   │       │   └── profile_action.jsp => 프로필 수정
│   │       ├── post/
│   │       │   ├── list.jsp
│   │       │   ├── view.jsp
│   │       │   ├── form.jsp (로그인 필요)
│   │       │   ├── post_action.jsp
│   │       │   └── delete_action.jsp (로그인 + 권한 체크)
│   │       ├── comment/
│   │       │   └── comment_action.jsp (로그인 필요)
│   │       ├── admin/
│   │       │   ├── userList.jsp (관리자 전용)
│   │       │   ├── category.jsp
│   │       │   └── category_action.jsp
│   │       ├── common/
│   │       │   ├── header.jsp => 공통 헤더 (로그인 상태 표시)
│   │       │   ├── footer.jsp
│   │       │   └── auth_check.jsp => 인증 체크 공통 로직
│   │       └── index.jsp
│   └── test/
│       └── java/
└── build.gradle

```

### 3. 핵심 기술 및 개념

- **JSP:** HTML 내 Java 코드 삽입 (스크립틀릿, 표현식, 선언부)
- **JDBC:** Java DB 연결 API
- **DAO/DTO:** DB 로직 분리 및 데이터 전달 객체
- **HttpSession:** 사용자 로그인 상태 관리
- **쿠키:** 자동 로그인 기능 (Remember Me)
- **JSP 액션 태그:** `<jsp:useBean>`, `<jsp:setProperty>`, `<jsp:getProperty>`
- **JSTL & EL:** 코드 가독성 향상 (권장)
### 4. 데이터베이스 스키마 예시 (MySQL)

구현에 앞서 아래 스크립트로 `mini_blog` 데이터베이스와 테이블을 만듭니다. [[guide-java-mini-projects]] 1절에서 잡은 DB 모델링 초안(Users·Categories·Posts·Comments)에 세션 테이블(`user_sessions`)과 권한·신고 컬럼을 더한 형태입니다.

```sql
create database mini_blog;
use mini_blog;

-- 사용자 테이블
CREATE TABLE users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL, -- 해싱된 비밀번호 저장
    name VARCHAR(100) NOT NULL,
    nickname VARCHAR(100) NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    last_login_at TIMESTAMP NULL, -- 마지막 로그인 시간
    is_active BOOLEAN DEFAULT TRUE, -- 계정 정지 여부
    role ENUM('USER', 'ADMIN') DEFAULT 'USER' -- 사용자 권한
);

-- 로그인 세션 테이블 (자동 로그인용)
CREATE TABLE user_sessions (
    session_id VARCHAR(255) PRIMARY KEY,
    user_id INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    ip_address VARCHAR(45), -- IPv6 지원
    user_agent TEXT,
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    INDEX idx_user_sessions_user_id (user_id),
    INDEX idx_user_sessions_expires (expires_at)
);

-- 카테고리 테이블
CREATE TABLE categories (
    category_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE
);

-- 게시글 테이블
CREATE TABLE posts (
    post_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    category_id INT NOT NULL,
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    image_path VARCHAR(255), -- 이미지 파일 경로
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    view_count INT DEFAULT 0,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (category_id) REFERENCES categories(category_id)
);

-- 댓글 테이블
CREATE TABLE comments (
    comment_id INT AUTO_INCREMENT PRIMARY KEY,
    post_id INT NOT NULL,
    user_id INT NOT NULL,
    parent_comment_id INT, -- 대댓글 기능 (NULL이면 일반 댓글)
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    is_reported BOOLEAN DEFAULT FALSE, -- 신고 여부
    FOREIGN KEY (post_id) REFERENCES posts(post_id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (parent_comment_id) REFERENCES comments(comment_id) ON DELETE CASCADE
);

-- 기본 데이터 삽입
INSERT INTO categories (name) VALUES ('일반'), ('기술'), ('일상');
INSERT INTO users (email, password, name, nickname, role)
VALUES ('admin@blog.com', '$2a$10$...', '관리자', 'admin', 'ADMIN');

```

### 5. 핵심 Java 클래스 구현

실습 프로세스의 "모델(Model) 구현" 단계입니다. 아래 클래스들은 2번 트리의 `src/main/java/com/myblog/` 아래에 만들며, 각 소제목의 괄호 안이 파일 위치입니다.

#### User DTO (`dto/User.java`)

```java
package com.myblog.dto;

import java.time.LocalDateTime;

public class User {
    private int userId;
    private String email;
    private String password;
    private String name;
    private String nickname;
    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;
    private LocalDateTime lastLoginAt;
    private boolean isActive;
    private String role; // USER, ADMIN

    // 기본 생성자
    public User() {}

    // 로그인용 생성자
    public User(String email, String password) {
        this.email = email;
        this.password = password;
    }

    // Getter/Setter 메소드들...
    public int getUserId() { return userId; }
    public void setUserId(int userId) { this.userId = userId; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }

    public String getPassword() { return password; }
    public void setPassword(String password) { this.password = password; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getNickname() { return nickname; }
    public void setNickname(String nickname) { this.nickname = nickname; }

    public LocalDateTime getCreatedAt() { return createdAt; }
    public void setCreatedAt(LocalDateTime createdAt) { this.createdAt = createdAt; }

    public LocalDateTime getUpdatedAt() { return updatedAt; }
    public void setUpdatedAt(LocalDateTime updatedAt) { this.updatedAt = updatedAt; }

    public LocalDateTime getLastLoginAt() { return lastLoginAt; }
    public void setLastLoginAt(LocalDateTime lastLoginAt) { this.lastLoginAt = lastLoginAt; }

    public boolean isActive() { return isActive; }
    public void setActive(boolean active) { isActive = active; }

    public String getRole() { return role; }
    public void setRole(String role) { this.role = role; }

    // 편의 메소드
    public boolean isAdmin() {
        return "ADMIN".equals(role);
    }
}

```

#### UserSession DTO (`dto/UserSession.java`)

```java
package com.myblog.dto;

import java.time.LocalDateTime;

public class UserSession {
    private String sessionId;
    private int userId;
    private LocalDateTime createdAt;
    private LocalDateTime expiresAt;
    private boolean isActive;
    private String ipAddress;
    private String userAgent;

    // 생성자
    public UserSession() {}

    public UserSession(String sessionId, int userId, LocalDateTime expiresAt) {
        this.sessionId = sessionId;
        this.userId = userId;
        this.expiresAt = expiresAt;
        this.isActive = true;
        this.createdAt = LocalDateTime.now();
    }

    // Getter/Setter 메소드들...
    public String getSessionId() { return sessionId; }
    public void setSessionId(String sessionId) { this.sessionId = sessionId; }

    public int getUserId() { return userId; }
    public void setUserId(int userId) { this.userId = userId; }

    public LocalDateTime getCreatedAt() { return createdAt; }
    public void setCreatedAt(LocalDateTime createdAt) { this.createdAt = createdAt; }

    public LocalDateTime getExpiresAt() { return expiresAt; }
    public void setExpiresAt(LocalDateTime expiresAt) { this.expiresAt = expiresAt; }

    public boolean isActive() { return isActive; }
    public void setActive(boolean active) { isActive = active; }

    public String getIpAddress() { return ipAddress; }
    public void setIpAddress(String ipAddress) { this.ipAddress = ipAddress; }

    public String getUserAgent() { return userAgent; }
    public void setUserAgent(String userAgent) { this.userAgent = userAgent; }

    // 만료 체크
    public boolean isExpired() {
        return expiresAt.isBefore(LocalDateTime.now());
    }
}

```

#### PasswordUtil (`util/PasswordUtil.java`)

```java
package com.myblog.util;

import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.security.SecureRandom;
import java.util.Base64;

public class PasswordUtil {

    // 비밀번호 해싱 (SHA-256 + Salt)
    public static String hashPassword(String password) {
        try {
            // Salt 생성
            SecureRandom random = new SecureRandom();
            byte[] salt = new byte[16];
            random.nextBytes(salt);

            // 비밀번호 + Salt 해싱
            MessageDigest md = MessageDigest.getInstance("SHA-256");
            md.update(salt);
            byte[] hashedPassword = md.digest(password.getBytes("UTF-8"));

            // Salt + Hash를 Base64로 인코딩하여 저장
            byte[] saltAndHash = new byte[salt.length + hashedPassword.length];
            System.arraycopy(salt, 0, saltAndHash, 0, salt.length);
            System.arraycopy(hashedPassword, 0, saltAndHash, salt.length, hashedPassword.length);

            return Base64.getEncoder().encodeToString(saltAndHash);

        } catch (Exception e) {
            throw new RuntimeException("비밀번호 해싱 중 오류가 발생했습니다.", e);
        }
    }

    // 비밀번호 검증
    public static boolean verifyPassword(String password, String storedHash) {
        try {
            byte[] saltAndHash = Base64.getDecoder().decode(storedHash);

            // Salt 추출 (첫 16바이트)
            byte[] salt = new byte[16];
            System.arraycopy(saltAndHash, 0, salt, 0, 16);

            // 입력된 비밀번호를 같은 방식으로 해싱
            MessageDigest md = MessageDigest.getInstance("SHA-256");
            md.update(salt);
            byte[] hashedPassword = md.digest(password.getBytes("UTF-8"));

            // 저장된 해시와 비교
            for (int i = 0; i < hashedPassword.length; i++) {
                if (saltAndHash[16 + i] != hashedPassword[i]) {
                    return false;
                }
            }
            return true;

        } catch (Exception e) {
            return false;
        }
    }
}

```

#### SessionUtil (`util/SessionUtil.java`)

```java
package com.myblog.util;

import com.myblog.dto.User;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import jakarta.servlet.http.HttpSession;
import jakarta.servlet.http.Cookie;
import java.security.SecureRandom;
import java.util.Base64;

public class SessionUtil {

    public static final String LOGIN_USER_KEY = "loginUser";
    public static final String REMEMBER_ME_COOKIE = "rememberMe";
    public static final int REMEMBER_ME_DAYS = 30;

    // 로그인 처리
    public static void login(HttpServletRequest request, User user, boolean rememberMe) {
        HttpSession session = request.getSession();
        session.setAttribute(LOGIN_USER_KEY, user);
        session.setMaxInactiveInterval(30 * 60); // 30분

        if (rememberMe) {
            // Remember Me 쿠키 설정
            String rememberToken = generateRememberToken();
            Cookie cookie = new Cookie(REMEMBER_ME_COOKIE, rememberToken);
            cookie.setMaxAge(REMEMBER_ME_DAYS * 24 * 60 * 60); // 30일
            cookie.setPath("/");
            cookie.setHttpOnly(true);

            // TODO: DB에 remember token 저장 (UserSessionDAO 사용)
        }
    }

    // 로그아웃 처리
    public static void logout(HttpServletRequest request, HttpServletResponse response) {
        HttpSession session = request.getSession(false);
        if (session != null) {
            session.invalidate();
        }

        // Remember Me 쿠키 삭제
        Cookie cookie = new Cookie(REMEMBER_ME_COOKIE, "");
        cookie.setMaxAge(0);
        cookie.setPath("/");
        response.addCookie(cookie);
    }

    // 로그인 상태 확인
    public static boolean isLoggedIn(HttpServletRequest request) {
        HttpSession session = request.getSession(false);
        return session != null && session.getAttribute(LOGIN_USER_KEY) != null;
    }

    // 로그인 사용자 정보 조회
    public static User getLoginUser(HttpServletRequest request) {
        HttpSession session = request.getSession(false);
        if (session != null) {
            return (User) session.getAttribute(LOGIN_USER_KEY);
        }
        return null;
    }

    // 관리자 권한 확인
    public static boolean isAdmin(HttpServletRequest request) {
        User user = getLoginUser(request);
        return user != null && user.isAdmin();
    }

    // Remember Token 생성
    private static String generateRememberToken() {
        SecureRandom random = new SecureRandom();
        byte[] bytes = new byte[64];
        random.nextBytes(bytes);
        return Base64.getUrlEncoder().encodeToString(bytes);
    }

    // 클라이언트 IP 주소 추출
    public static String getClientIpAddress(HttpServletRequest request) {
        String xForwardedFor = request.getHeader("X-Forwarded-For");
        if (xForwardedFor != null && !xForwardedFor.isEmpty()) {
            return xForwardedFor.split(",")[0].trim();
        }

        String xRealIp = request.getHeader("X-Real-IP");
        if (xRealIp != null && !xRealIp.isEmpty()) {
            return xRealIp;
        }

        return request.getRemoteAddr();
    }
}

```

#### UserDAO 확장 (`dao/UserDAO.java`)

```java
package com.myblog.dao;

import com.myblog.dto.User;
import com.myblog.util.DBConnection;
import java.sql.*;
import java.time.LocalDateTime;

public class UserDAO {

    // 로그인 인증
    public User authenticate(String email, String password) {
        String sql = "SELECT * FROM users WHERE email = ? AND is_active = true";

        try (Connection conn = DBConnection.getConnection();
             PreparedStatement pstmt = conn.prepareStatement(sql)) {

            pstmt.setString(1, email);
            ResultSet rs = pstmt.executeQuery();

            if (rs.next()) {
                User user = mapResultSetToUser(rs);
                // 비밀번호 검증은 Service 레이어에서 수행
                return user;
            }

        } catch (SQLException e) {
            e.printStackTrace();
        }

        return null;
    }

    // 마지막 로그인 시간 업데이트
    public boolean updateLastLoginTime(int userId) {
        String sql = "UPDATE users SET last_login_at = CURRENT_TIMESTAMP WHERE user_id = ?";

        try (Connection conn = DBConnection.getConnection();
             PreparedStatement pstmt = conn.prepareStatement(sql)) {

            pstmt.setInt(1, userId);
            return pstmt.executeUpdate() > 0;

        } catch (SQLException e) {
            e.printStackTrace();
            return false;
        }
    }

    // 이메일로 사용자 조회
    public User getUserByEmail(String email) {
        String sql = "SELECT * FROM users WHERE email = ?";

        try (Connection conn = DBConnection.getConnection();
             PreparedStatement pstmt = conn.prepareStatement(sql)) {

            pstmt.setString(1, email);
            ResultSet rs = pstmt.executeQuery();

            if (rs.next()) {
                return mapResultSetToUser(rs);
            }

        } catch (SQLException e) {
            e.printStackTrace();
        }

        return null;
    }

    // 사용자 추가 (회원가입)
    public boolean addUser(User user) {
        String sql = "INSERT INTO users (email, password, name, nickname) VALUES (?, ?, ?, ?)";

        try (Connection conn = DBConnection.getConnection();
             PreparedStatement pstmt = conn.prepareStatement(sql)) {

            pstmt.setString(1, user.getEmail());
            pstmt.setString(2, user.getPassword());
            pstmt.setString(3, user.getName());
            pstmt.setString(4, user.getNickname());

            return pstmt.executeUpdate() > 0;

        } catch (SQLException e) {
            e.printStackTrace();
            return false;
        }
    }

    // ResultSet을 User 객체로 매핑
    private User mapResultSetToUser(ResultSet rs) throws SQLException {
        User user = new User();
        user.setUserId(rs.getInt("user_id"));
        user.setEmail(rs.getString("email"));
        user.setPassword(rs.getString("password"));
        user.setName(rs.getString("name"));
        user.setNickname(rs.getString("nickname"));
        user.setActive(rs.getBoolean("is_active"));
        user.setRole(rs.getString("role"));

        // Timestamp를 LocalDateTime으로 변환
        Timestamp lastLogin = rs.getTimestamp("last_login_at");
        if (lastLogin != null) {
            user.setLastLoginAt(lastLogin.toLocalDateTime());
        }

        return user;
    }
}

```

### 6. JSP 구현 예시

실습 프로세스의 "뷰(View) 및 로직 처리 구현" 단계입니다. 파일은 `src/main/webapp/` 아래 경로에 만들며, 로그인 폼 → 로그인 처리 → 로그아웃 순으로 인증 흐름부터 봅니다.

#### 로그인 폼 (`user/login_form.jsp`)

```java
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>

<!DOCTYPE html>
<html>
<head>
    <title>로그인 - 마이 블로그</title>
    <link rel="stylesheet" href="../css/style.css">
</head>
<body>
    <div class="container">
        <h2>로그인</h2>

        <%-- 에러 메시지 표시 --%>
        <c:if test="${param.error eq 'invalid'}">
            <div class="error">이메일 또는 비밀번호가 올바르지 않습니다.</div>
        </c:if>
        <c:if test="${param.error eq 'inactive'}">
            <div class="error">비활성화된 계정입니다. 관리자에게 문의하세요.</div>
        </c:if>
        <c:if test="${param.signup eq 'success'}">
            <div class="success">회원가입이 완료되었습니다. 로그인해주세요.</div>
        </c:if>
        <c:if test="${param.logout eq 'success'}">
            <div class="success">로그아웃되었습니다.</div>
        </c:if>

        <form action="login_action.jsp" method="post">
            <div class="form-group">
                <label for="email">이메일:</label>
                <input type="email" id="email" name="email" required
                       value="${param.email}" placeholder="example@email.com">
            </div>

            <div class="form-group">
                <label for="password">비밀번호:</label>
                <input type="password" id="password" name="password" required>
            </div>

            <div class="form-group">
                <label>
                    <input type="checkbox" name="rememberMe" value="true">
                    로그인 상태 유지 (30일)
                </label>
            </div>

            <button type="submit">로그인</button>
        </form>

        <p>
            <a href="signup_form.jsp">회원가입</a> |
            <a href="../post/list.jsp">게시글 목록으로</a>
        </p>
    </div>
</body>
</html>

```

#### 로그인 처리 (`user/login_action.jsp`)

```java
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ page import="com.myblog.dto.User" %>
<%@ page import="com.myblog.dao.UserDAO" %>
<%@ page import="com.myblog.util.PasswordUtil" %>
<%@ page import="com.myblog.util.SessionUtil" %>

<%-- --- 로그인 처리 로직 --- --%>
<%
    request.setCharacterEncoding("UTF-8");

    String email = request.getParameter("email");
    String password = request.getParameter("password");
    String rememberMeParam = request.getParameter("rememberMe");
    boolean rememberMe = "true".equals(rememberMeParam);

    // 입력값 검증
    if (email == null || password == null || email.trim().isEmpty() || password.trim().isEmpty()) {
        response.sendRedirect("login_form.jsp?error=missing_fields");
        return;
    }

    UserDAO userDAO = new UserDAO();
    String redirectUrl = "login_form.jsp";
    String errorParam = "";

    try {
        // 사용자 인증
        User user = userDAO.authenticate(email, password);

        if (user != null) {
            // 비밀번호 검증
            if (PasswordUtil.verifyPassword(password, user.getPassword())) {
                if (user.isActive()) {
                    // 로그인 성공
                    SessionUtil.login(request, user, rememberMe);
                    userDAO.updateLastLoginTime(user.getUserId());

                    // 원래 요청했던 페이지로 리다이렉트 (있다면)
                    String returnUrl = request.getParameter("returnUrl");
                    if (returnUrl != null && !returnUrl.isEmpty()) {
                        redirectUrl = returnUrl;
                    } else {
                        redirectUrl = "../post/list.jsp";
                    }
                } else {
                    // 비활성화된 계정
                    errorParam = "?error=inactive";
                }
            } else {
                // 비밀번호 불일치
                errorParam = "?error=invalid&email=" + java.net.URLEncoder.encode(email, "UTF-8");
            }
        } else {
            // 사용자 없음
            errorParam = "?error=invalid&email=" + java.net.URLEncoder.encode(email, "UTF-8");
        }

    } catch (Exception e) {
        e.printStackTrace();
        errorParam = "?error=system";
    }

    response.sendRedirect(redirectUrl + errorParam);
%>

```

#### 로그아웃 처리 (`user/logout_action.jsp`)

```java
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ page import="com.myblog.util.SessionUtil" %>

<%-- --- 로그아웃 처리 --- --%>
<%
    SessionUtil.logout(request, response);
    response.sendRedirect("login_form.jsp?logout=success");
%>
```

#### 공통 헤더 (로그인 상태 표시) (`common/header.jsp`)

모든 페이지 상단에 include되는 헤더입니다. 세션에서 로그인 사용자를 읽어 EL 변수로 노출하고, 로그인 여부·관리자 여부에 따라 메뉴를 분기합니다.

```java
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ page import="com.myblog.util.SessionUtil" %>
<%@ page import="com.myblog.dto.User" %>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
<%-- 로그인 상태 확인 --%>
<%
User loginUser = SessionUtil.getLoginUser(request);
boolean isLoggedIn = (loginUser != null);
boolean isAdmin = SessionUtil.isAdmin(request);
// JSP EL에서 사용할 수 있도록 request에 설정
request.setAttribute("loginUser", loginUser);
request.setAttribute("isLoggedIn", isLoggedIn);
request.setAttribute("isAdmin", isAdmin);
%>
<header class="site-header">
<div class="container">
<h1><a href="${pageContext.request.contextPath}/index.jsp">마이 블로그</a></h1>
<nav>
<ul class="nav-menu">
<li><a href="${pageContext.request.contextPath}/post/list.jsp">게시글</a></li>
<c:choose>
<c:when test="${isLoggedIn}">
<%-- 로그인된 상태 --%>
<li><a href="${pageContext.request.contextPath}/post/form.jsp">글 작성</a></li>
<li><a href="${pageContext.request.contextPath}/user/profile.jsp">프로필</a></li>
<c:if test="${isAdmin}">
<li><a href="${pageContext.request.contextPath}/admin/userList.jsp">관리자</a></li>
</c:if>
<li class="user-info">
안녕하세요, ${loginUser.nickname}님!
<a href="${pageContext.request.contextPath}/user/logout_action.jsp">로그아웃</a>
</li>
</c:when>
<c:otherwise>
<%-- 로그인되지 않은 상태 --%>
<li><a href="${pageContext.request.contextPath}/user/login_form.jsp">로그인</a></li>
<li><a href="${pageContext.request.contextPath}/user/signup_form.jsp">회원가입</a></li>
</c:otherwise>
</c:choose>
</ul>
</nav>
</div>
</header>
```

#### 인증 체크 공통 로직 (`common/auth_check.jsp`)

로그인이 필요한 페이지 머리에 include합니다. 비로그인이면 현재 URL을 returnUrl로 담아 로그인 폼으로 돌려보냅니다.

```java
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ page import="com.myblog.util.SessionUtil" %>
<%--
이 파일을 include하여 로그인 필요 페이지에서 인증 체크
사용법: <%@ include file="../common/auth_check.jsp" %>
--%>
<%
if (!SessionUtil.isLoggedIn(request)) {
// 현재 요청 URL을 returnUrl로 저장
String currentUrl = request.getRequestURL().toString();
String queryString = request.getQueryString();
if (queryString != null) {
currentUrl += "?" + queryString;
}
String encodedReturnUrl = java.net.URLEncoder.encode(currentUrl, "UTF-8");
response.sendRedirect(request.getContextPath() + "/user/login_form.jsp?returnUrl=" + encodedReturnUrl);
return;
}
%>
```

#### 관리자 권한 체크 (`common/admin_check.jsp`)

관리자 전용 페이지 머리에 include합니다. 권한이 없으면 목록으로 돌려보냅니다.

```java
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ page import="com.myblog.util.SessionUtil" %>
<%--
관리자 권한이 필요한 페이지에서 사용
사용법: <%@ include file="../common/admin_check.jsp" %>
--%>
<%
if (!SessionUtil.isAdmin(request)) {
response.sendRedirect(request.getContextPath() + "/post/list.jsp?error=access_denied");
return;
}
%>
```

#### 회원가입 처리 (`user/signup_action.jsp`)

```java
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ page import="com.myblog.dto.User" %>
<%@ page import="com.myblog.dao.UserDAO" %>
<%@ page import="com.myblog.util.PasswordUtil" %>

<%-- --- 회원가입 처리 로직 --- --%>
<%
    request.setCharacterEncoding("UTF-8");
    String email = request.getParameter("email");
    String password = request.getParameter("password");
    String confirmPassword = request.getParameter("confirmPassword");
    String name = request.getParameter("name");
    String nickname = request.getParameter("nickname");

    // 입력값 검증
    if (email == null || password == null || name == null || nickname == null ||
        email.isEmpty() || password.isEmpty() || name.isEmpty() || nickname.isEmpty()) {
        response.sendRedirect("signup_form.jsp?error=missing_fields");
        return;
    }

    // 비밀번호 확인 검증
    if (!password.equals(confirmPassword)) {
        response.sendRedirect("signup_form.jsp?error=password_mismatch&email=" +
                            java.net.URLEncoder.encode(email, "UTF-8") +
                            "&name=" + java.net.URLEncoder.encode(name, "UTF-8") +
                            "&nickname=" + java.net.URLEncoder.encode(nickname, "UTF-8"));
        return;
    }

    // 비밀번호 강도 검증 (최소 8자, 영문+숫자 조합)
    if (password.length() < 8 || !password.matches(".*[a-zA-Z].*") || !password.matches(".*[0-9].*")) {
        response.sendRedirect("signup_form.jsp?error=weak_password&email=" +
                            java.net.URLEncoder.encode(email, "UTF-8") +
                            "&name=" + java.net.URLEncoder.encode(name, "UTF-8") +
                            "&nickname=" + java.net.URLEncoder.encode(nickname, "UTF-8"));
        return;
    }

    User user = new User();
    user.setEmail(email.trim());
    user.setPassword(PasswordUtil.hashPassword(password));
    user.setName(name.trim());
    user.setNickname(nickname.trim());

    UserDAO userDAO = new UserDAO();
    boolean success = false;
    String redirectUrl = "signup_form.jsp";
    String messageParam = "";

    try {
        // 중복 이메일 체크
        User existingUser = userDAO.getUserByEmail(email);
        if (existingUser != null) {
            messageParam = "?error=duplicate_email&name=" +
                          java.net.URLEncoder.encode(name, "UTF-8") +
                          "&nickname=" + java.net.URLEncoder.encode(nickname, "UTF-8");
        } else {
            success = userDAO.addUser(user);
            if (success) {
                redirectUrl = "login_form.jsp";
                messageParam = "?signup=success";
            } else {
                messageParam = "?error=db_error";
            }
        }
    } catch (Exception e) {
         e.printStackTrace();
         messageParam = "?error=system";
    }

    response.sendRedirect(redirectUrl + messageParam);
%>

```

#### 프로필 페이지 (`user/profile.jsp`)

```java
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ include file="../common/auth_check.jsp" %>
<%@ page import="com.myblog.util.SessionUtil" %>
<%@ page import="com.myblog.dto.User" %>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
<%@ taglib uri="http://java.sun.com/jsp/jstl/fmt" prefix="fmt" %>

<%
    User loginUser = SessionUtil.getLoginUser(request);
    request.setAttribute("user", loginUser);
%>

<!DOCTYPE html>
<html>
<head>
    <title>프로필 - 마이 블로그</title>
    <link rel="stylesheet" href="../css/style.css">
</head>
<body>
    <%@ include file="../common/header.jsp" %>

    <div class="container">
        <h2>내 프로필</h2>

        <%-- 성공/에러 메시지 --%>
        <c:if test="${param.update eq 'success'}">
            <div class="success">프로필이 수정되었습니다.</div>
        </c:if>
        <c:if test="${param.error eq 'nickname_duplicate'}">
            <div class="error">이미 사용 중인 닉네임입니다.</div>
        </c:if>

        <form action="profile_action.jsp" method="post">
            <div class="form-group">
                <label>이메일 (변경불가):</label>
                <input type="text" value="${user.email}" readonly>
            </div>

            <div class="form-group">
                <label for="name">이름:</label>
                <input type="text" id="name" name="name" value="${user.name}" required>
            </div>

            <div class="form-group">
                <label for="nickname">닉네임:</label>
                <input type="text" id="nickname" name="nickname" value="${user.nickname}" required>
            </div>

            <div class="form-group">
                <label for="newPassword">새 비밀번호 (변경시에만 입력):</label>
                <input type="password" id="newPassword" name="newPassword"
                       placeholder="8자 이상, 영문+숫자 조합">
            </div>

            <div class="form-group">
                <label for="confirmPassword">비밀번호 확인:</label>
                <input type="password" id="confirmPassword" name="confirmPassword">
            </div>

            <div class="form-group">
                <label for="currentPassword">현재 비밀번호 (필수):</label>
                <input type="password" id="currentPassword" name="currentPassword" required>
            </div>

            <button type="submit">프로필 수정</button>
        </form>

        <div class="profile-info">
            <h3>계정 정보</h3>
            <p>가입일: <fmt:formatDate value="${user.createdAt}" pattern="yyyy-MM-dd HH:mm"/></p>
            <p>마지막 로그인:
                <c:choose>
                    <c:when test="${user.lastLoginAt != null}">
                        <fmt:formatDate value="${user.lastLoginAt}" pattern="yyyy-MM-dd HH:mm"/>
                    </c:when>
                    <c:otherwise>정보 없음</c:otherwise>
                </c:choose>
            </p>
            <p>권한: ${user.role}</p>
        </div>
    </div>
</body>
</html>

```

#### 게시글 작성 폼 (로그인 필요) (`post/form.jsp`)

```java
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ include file="../common/auth_check.jsp" %>
<%@ page import="com.myblog.dao.CategoryDAO" %>
<%@ page import="com.myblog.dto.Category" %>
<%@ page import="java.util.List" %>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>

<%-- 카테고리 목록 조회 --%>
<%
    CategoryDAO categoryDAO = new CategoryDAO();
    List<Category> categoryList = null;
    try {
        categoryList = categoryDAO.getAllCategories();
    } catch (Exception e) {
        e.printStackTrace();
    }
    request.setAttribute("categoryList", categoryList);
%>

<!DOCTYPE html>
<html>
<head>
    <title>게시글 작성 - 마이 블로그</title>
    <link rel="stylesheet" href="../css/style.css">
</head>
<body>
    <%@ include file="../common/header.jsp" %>

    <div class="container">
        <h2>새 게시글 작성</h2>

        <form action="post_action.jsp" method="post" enctype="multipart/form-data">
            <input type="hidden" name="action" value="create">

            <div class="form-group">
                <label for="categoryId">카테고리:</label>
                <select id="categoryId" name="categoryId" required>
                    <option value="">카테고리 선택</option>
                    <c:forEach var="category" items="${categoryList}">
                        <option value="${category.categoryId}">${category.name}</option>
                    </c:forEach>
                </select>
            </div>

            <div class="form-group">
                <label for="title">제목:</label>
                <input type="text" id="title" name="title" required maxlength="255">
            </div>

            <div class="form-group">
                <label for="content">내용:</label>
                <textarea id="content" name="content" rows="15" required></textarea>
            </div>

            <div class="form-group">
                <label for="imageFile">이미지 첨부 (선택사항):</label>
                <input type="file" id="imageFile" name="imageFile" accept="image/*">
            </div>

            <div class="form-actions">
                <button type="submit">게시글 작성</button>
                <a href="list.jsp" class="btn-cancel">취소</a>
            </div>
        </form>
    </div>
</body>
</html>

```

#### 게시글 상세보기 (수정/삭제 권한 체크) (`post/view.jsp`)

```java
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ page import="com.myblog.dao.PostDAO" %>
<%@ page import="com.myblog.dao.CommentDAO" %>
<%@ page import="com.myblog.dto.Post" %>
<%@ page import="com.myblog.dto.Comment" %>
<%@ page import="com.myblog.util.SessionUtil" %>
<%@ page import="com.myblog.dto.User" %>
<%@ page import="java.util.List" %>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
<%@ taglib uri="http://java.sun.com/jsp/jstl/fmt" prefix="fmt" %>

<%-- 게시글 조회 및 조회수 증가 --%>
<%
    String postIdStr = request.getParameter("postId");
    int postId = 0;
    try {
        postId = Integer.parseInt(postIdStr);
    } catch (NumberFormatException e) {
        response.sendRedirect("list.jsp?error=invalid_post");
        return;
    }

    PostDAO postDAO = new PostDAO();
    CommentDAO commentDAO = new CommentDAO();
    Post post = null;
    List<Comment> commentList = null;

    try {
        post = postDAO.getPostById(postId);
        if (post == null) {
            response.sendRedirect("list.jsp?error=post_not_found");
            return;
        }

        // 조회수 증가
        postDAO.increaseViewCount(postId);

        // 댓글 목록 조회
        commentList = commentDAO.getCommentsByPostId(postId);

    } catch (Exception e) {
        e.printStackTrace();
        response.sendRedirect("list.jsp?error=system");
        return;
    }

    // 현재 로그인 사용자 정보
    User loginUser = SessionUtil.getLoginUser(request);
    boolean canEdit = false;
    boolean canDelete = false;

    if (loginUser != null) {
        // 작성자이거나 관리자인 경우 수정/삭제 가능
        canEdit = (loginUser.getUserId() == post.getUserId()) || loginUser.isAdmin();
        canDelete = canEdit;
    }

    request.setAttribute("post", post);
    request.setAttribute("commentList", commentList);
    request.setAttribute("canEdit", canEdit);
    request.setAttribute("canDelete", canDelete);
    request.setAttribute("loginUser", loginUser);
%>

<!DOCTYPE html>
<html>
<head>
    <title>${post.title} - 마이 블로그</title>
    <link rel="stylesheet" href="../css/style.css">
</head>
<body>
    <%@ include file="../common/header.jsp" %>

    <div class="container">
        <article class="post-detail">
            <header class="post-header">
                <h1>${post.title}</h1>
                <div class="post-meta">
                    <span>작성자: ${post.nickname}</span>
                    <span>카테고리: ${post.categoryName}</span>
                    <span>작성일: <fmt:formatDate value="${post.createdAt}" pattern="yyyy-MM-dd HH:mm"/></span>
                    <span>조회수: ${post.viewCount}</span>
                </div>

                <%-- 수정/삭제 버튼 (권한 있는 경우만) --%>
                <c:if test="${canEdit || canDelete}">
                    <div class="post-actions">
                        <c:if test="${canEdit}">
                            <a href="form.jsp?action=edit&postId=${post.postId}" class="btn-edit">수정</a>
                        </c:if>
                        <c:if test="${canDelete}">
                            <a href="delete_action.jsp?postId=${post.postId}"
                               onclick="return confirm('정말 삭제하시겠습니까?')" class="btn-delete">삭제</a>
                        </c:if>
                    </div>
                </c:if>
            </header>

            <div class="post-content">
                <c:if test="${not empty post.imagePath}">
                    <img src="${pageContext.request.contextPath}/images/${post.imagePath}"
                         alt="게시글 이미지" class="post-image">
                </c:if>

                <div class="content-text">
                    ${post.content}
                </div>
            </div>
        </article>

        <%-- 댓글 섹션 --%>
        <section class="comments-section">
            <h3>댓글 (${commentList.size()}개)</h3>

            <%-- 댓글 작성 폼 (로그인된 경우만) --%>
            <c:if test="${isLoggedIn}">
                <form action="../comment/comment_action.jsp" method="post" class="comment-form">
                    <input type="hidden" name="action" value="create">
                    <input type="hidden" name="postId" value="${post.postId}">
                    <textarea name="content" placeholder="댓글을 입력하세요..." required></textarea>
                    <button type="submit">댓글 작성</button>
                </form>
            </c:if>

            <%-- 댓글 목록 --%>
            <div class="comments-list">
                <c:choose>
                    <c:when test="${not empty commentList}">
                        <c:forEach var="comment" items="${commentList}">
                            <div class="comment">
                                <div class="comment-header">
                                    <strong>${comment.nickname}</strong>
                                    <span class="comment-date">
                                        <fmt:formatDate value="${comment.createdAt}" pattern="yyyy-MM-dd HH:mm"/>
                                    </span>

                                    <%-- 댓글 삭제 버튼 (작성자나 관리자만) --%>
                                    <c:if test="${loginUser != null && (loginUser.userId == comment.userId || loginUser.admin)}">
                                        <a href="../comment/comment_action.jsp?action=delete&commentId=${comment.commentId}&postId=${post.postId}"
                                           onclick="return confirm('댓글을 삭제하시겠습니까?')" class="btn-delete-comment">삭제</a>
                                    </c:if>
                                </div>
                                <div class="comment-content">
                                    ${comment.content}
                                </div>
                            </div>
                        </c:forEach>
                    </c:when>
                    <c:otherwise>
                        <p class="no-comments">첫 번째 댓글을 작성해보세요!</p>
                    </c:otherwise>
                </c:choose>
            </div>
        </section>

        <div class="post-navigation">
            <a href="list.jsp">목록으로 돌아가기</a>
        </div>
    </div>
</body>
</html>

```

### 7. 세션 관리 고급 기능

앞의 `SessionUtil`에서 TODO로 남겨 둔 Remember Me 토큰의 DB 저장·조회를 맡는 DAO입니다.

#### SessionDAO (`dao/SessionDAO.java`)

```java
package com.myblog.dao;

import com.myblog.dto.UserSession;
import com.myblog.util.DBConnection;
import java.sql.*;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

public class SessionDAO {

    // Remember Me 세션 저장
    public boolean saveRememberMeSession(UserSession session) {
        String sql = "INSERT INTO user_sessions (session_id, user_id, expires_at, ip_address, user_agent) VALUES (?, ?, ?, ?, ?)";

        try (Connection conn = DBConnection.getConnection();
             PreparedStatement pstmt = conn.prepareStatement(sql)) {

            pstmt.setString(1, session.getSessionId());
            pstmt.setInt(2, session.getUserId());
            pstmt.setTimestamp(3, Timestamp.valueOf(session.getExpiresAt()));
            pstmt.setString(4, session.getIpAddress());
            pstmt.setString(5, session.getUserAgent());

            return pstmt.executeUpdate() > 0;

        } catch (SQLException e) {
            e.printStackTrace();
            return false;
        }
    }

    // Remember Me 세션 조회 및 검증
    public UserSession getValidRememberMeSession(String sessionId) {
        String sql = "SELECT * FROM user_sessions WHERE session_id = ? AND is_active = true AND expires_at > CURRENT_TIMESTAMP";

        try (Connection conn = DBConnection.getConnection();
             PreparedStatement pstmt = conn.prepareStatement(sql)) {

            pstmt.setString(1, sessionId);
            ResultSet rs = pstmt.executeQuery();

            if (rs.next()) {
                return mapResultSetToSession(rs);
            }

        } catch (SQLException e) {
            e.printStackTrace();
        }

        return null;
    }

    // 만료된 세션 정리
    public int cleanupExpiredSessions() {
        String sql = "DELETE FROM user_sessions WHERE expires_at < CURRENT_TIMESTAMP";

        try (Connection conn = DBConnection.getConnection();
             PreparedStatement pstmt = conn.prepareStatement(sql)) {

            return pstmt.executeUpdate();

        } catch (SQLException e) {
            e.printStackTrace();
            return 0;
        }
    }

    // 사용자의 모든 세션 무효화 (로그아웃)
    public boolean invalidateUserSessions(int userId) {
        String sql = "UPDATE user_sessions SET is_active = false WHERE user_id = ?";

        try (Connection conn = DBConnection.getConnection();
             PreparedStatement pstmt = conn.prepareStatement(sql)) {

            pstmt.setInt(1, userId);
            return pstmt.executeUpdate() > 0;

        } catch (SQLException e) {
            e.printStackTrace();
            return false;
        }
    }

    private UserSession mapResultSetToSession(ResultSet rs) throws SQLException {
        UserSession session = new UserSession();
        session.setSessionId(rs.getString("session_id"));
        session.setUserId(rs.getInt("user_id"));
        session.setCreatedAt(rs.getTimestamp("created_at").toLocalDateTime());
        session.setExpiresAt(rs.getTimestamp("expires_at").toLocalDateTime());
        session.setActive(rs.getBoolean("is_active"));
        session.setIpAddress(rs.getString("ip_address"));
        session.setUserAgent(rs.getString("user_agent"));
        return session;
    }
}

```

### 8. build.gradle (JSP Model 1 용)

war 배포용 Gradle 빌드 설정입니다. 프로젝트 루트(`my-blog/`)에 둡니다.

```text
plugins {
    id 'java'
    id 'war'
}

group 'kr.goo.mini.blog'
version '1.0-SNAPSHOT'

repositories {
    mavenCentral()
}

ext {
    junitVersion = '5.11.0'
    lombokVersion = '1.18.30'
    jstlVersion = '2.0.0'
    mysqlConnectorVersion = '8.4.0'
}

sourceCompatibility = '17'
targetCompatibility = '17'

tasks.withType(JavaCompile) {
    options.encoding = 'UTF-8'
}

dependencies {
    compileOnly('jakarta.servlet:jakarta.servlet-api:6.1.0')
    compileOnly "org.projectlombok:lombok:${lombokVersion}"
    implementation "com.mysql:mysql-connector-j:${mysqlConnectorVersion}"
    implementation("jakarta.servlet.jsp.jstl:jakarta.servlet.jsp.jstl-api:${jstlVersion}")
    implementation("org.glassfish.web:jakarta.servlet.jsp.jstl:${jstlVersion}")
    annotationProcessor "org.projectlombok:lombok:${lombokVersion}"

    testImplementation("org.junit.jupiter:junit-jupiter-api:${junitVersion}")
    testRuntimeOnly("org.junit.jupiter:junit-jupiter-engine:${junitVersion}")
}

test {
    useJUnitPlatform()
}

```

### 9. web.xml (JSP Model 1 용)

웹 애플리케이션 배포 서술자입니다. `src/main/webapp/WEB-INF/web.xml`에 두고, 문자 인코딩 필터·세션 쿠키·에러 페이지를 설정합니다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="https://jakarta.ee/xml/ns/jakartaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee https://jakarta.ee/xml/ns/jakartaee/web-app_5_0.xsd"
         version="5.0">

    <display-name>My Blog Application (JSP Model 1)</display-name>

    <welcome-file-list>
        <welcome-file>index.jsp</welcome-file>
        <welcome-file>post/list.jsp</welcome-file>
    </welcome-file-list>

    <!-- 문자 인코딩 필터 -->
    <filter>
        <filter-name>CharacterEncodingFilter</filter-name>
        <filter-class>org.apache.catalina.filters.SetCharacterEncodingFilter</filter-class>
        <init-param>
            <param-name>encoding</param-name>
            <param-value>UTF-8</param-value>
        </init-param>
        <init-param>
            <param-name>ignore</param-name>
            <param-value>false</param-value>
        </init-param>
    </filter>
    <filter-mapping>
        <filter-name>CharacterEncodingFilter</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>

    <!-- 세션 설정 -->
    <session-config>
        <session-timeout>30</session-timeout> <!-- 30분 -->
        <cookie-config>
            <http-only>true</http-only>
            <secure>false</secure> <!-- HTTPS 환경에서는 true로 설정 -->
        </cookie-config>
        <tracking-mode>COOKIE</tracking-mode>
    </session-config>

    <!-- 에러 페이지 설정 -->
    <error-page>
        <error-code>404</error-code>
        <location>/error/404.jsp</location>
    </error-page>

    <error-page>
        <error-code>500</error-code>
        <location>/error/500.jsp</location>
    </error-page>

</web-app>

```

### 10. 필요 산출물 정리 (JSP Model 1 + 인증)

#### Java 소스 코드:

- **DTO:** `User.java`, `Post.java`, `Category.java`, `Comment.java`, `UserSession.java`
- **DAO:** `UserDAO.java`, `PostDAO.java`, `CategoryDAO.java`, `CommentDAO.java`, `SessionDAO.java`
- **Util:** `PasswordUtil.java`, `SessionUtil.java`, `DBConnection.java`
#### JSP 파일:

- **공통:** `header.jsp`, `footer.jsp`, `auth_check.jsp`, `admin_check.jsp`
- **사용자:** `login_form.jsp`, `login_action.jsp`, `logout_action.jsp`, `signup_form.jsp`, `signup_action.jsp`, `profile.jsp`, `profile_action.jsp`
- **게시글:** `list.jsp`, `view.jsp`, `form.jsp`, `post_action.jsp`, `delete_action.jsp`
- **댓글:** `comment_action.jsp`
- **관리자:** `userList.jsp`, `category.jsp`, `category_action.jsp`
#### 정적 파일:

- **CSS:** `style.css`
- **JavaScript:** `main.js` (선택사항)
- **이미지:** 업로드된 이미지 파일들
#### 설정 파일:

- `build.gradle` 또는 `pom.xml`
- `web.xml`
#### DB 스크립트:

- 테이블 생성 SQL
- 초기 데이터 삽입 SQL

### 11. 빌드·실행

프로젝트는 8번의 `build.gradle`(war 플러그인) 기준입니다. 실행 전에 두 가지를 준비합니다: 4번의 SQL 스크립트를 MySQL에서 실행해 `mini_blog` 데이터베이스를 만들고, `DBConnection.java`의 접속 URL·계정을 자신의 MySQL에 맞춥니다. 서블릿 API가 `jakarta.*` 네임스페이스이므로 Tomcat은 10.1 이상을 사용합니다.

```bash
# 1) 프로젝트 루트(my-blog/)에서 war 빌드 → build/libs/my-blog-1.0-SNAPSHOT.war
gradle war        # 래퍼가 있으면 ./gradlew war (Windows PowerShell: .\gradlew war)

# 2) Tomcat webapps에 배포 — war 파일명이 곧 컨텍스트 경로가 되므로 my-blog.war로 복사
cp build/libs/my-blog-1.0-SNAPSHOT.war $CATALINA_HOME/webapps/my-blog.war

# 3) Tomcat 시작 (Windows: %CATALINA_HOME%\bin\startup.bat)
$CATALINA_HOME/bin/startup.sh
```

```text
예상 결과
브라우저에서 http://localhost:8080/my-blog/ 접속 → welcome-file로 지정한 index.jsp가 열린다.
http://localhost:8080/my-blog/user/login_form.jsp 접속 → 로그인 폼(이메일·비밀번호·로그인 상태 유지 체크박스)이 보인다.
```

자주 나는 에러 → 원인 확인:

| 증상 | 원인 확인 |
|------|----------|
| 404 Not Found | war 파일명(=컨텍스트 경로)과 접속 URL이 일치하는지, `webapps/my-blog/` 디렉터리로 압축이 풀렸는지 확인합니다. |
| JSTL 태그가 글자 그대로 출력되거나 taglib 오류 | JSTL 의존성 2개가 `implementation`(war에 포함)으로 선언됐는지, Tomcat 버전이 10.1 이상인지 확인합니다. |
| DB 연결 오류 (`Communications link failure` 등) | MySQL 기동 여부, `DBConnection.java`의 URL·계정, `mini_blog` 스키마 생성 여부를 확인합니다. |

### 12. 보안 고려사항 및 권장사항

배포 전에 점검할 보안 항목 4가지입니다. 5번 절의 구현을 학습용으로는 그대로 써도 되지만, 실제 서비스로 이어 갈 때는 아래 권장사항으로 교체·보강합니다.

#### 비밀번호 보안

5번 절의 `PasswordUtil`은 SHA-256 + Salt 방식입니다. SHA-256 같은 범용 해시는 계산이 빨라 무차별 대입 공격에 상대적으로 약하므로, 실제 서비스에서는 의도적으로 느리게 설계된 전용 알고리즘인 BCrypt 사용을 권장합니다. 아래는 jBCrypt 라이브러리로 교체한 참고 코드입니다.

```java
// 더 강력한 비밀번호 해싱을 위해 BCrypt 사용 권장
// build.gradle에 추가: implementation 'org.mindrot:jbcrypt:0.4'

public class PasswordUtil {
    public static String hashPassword(String password) {
        return BCrypt.hashpw(password, BCrypt.gensalt(12));
    }

    public static boolean verifyPassword(String password, String hashedPassword) {
        return BCrypt.checkpw(password, hashedPassword);
    }
}
```

#### XSS 방지

사용자가 입력한 값을 화면에 그대로 출력하면 입력에 섞인 스크립트가 다른 사용자의 브라우저에서 실행될 수 있습니다. JSTL의 `<c:out>`은 기본으로 HTML 특수문자를 이스케이핑하므로, 사용자 입력 출력에는 EL 직접 출력 대신 `<c:out>`을 사용합니다.

```java
<%-- JSTL을 사용하여 출력값 자동 이스케이핑 --%>
<c:out value="${user.name}" />

<%-- 또는 커스텀 유틸리티 함수 사용 --%>
<%=com.myblog.util.SecurityUtil.escapeHtml(user.getName())%>
```

#### CSRF 방지

로그인된 사용자의 브라우저를 속여 의도하지 않은 폼 전송을 일으키는 공격을 막으려면, 세션에 발급해 둔 토큰을 폼에 숨겨 보내고 처리 페이지에서 세션 값과 대조합니다.

```java
<%-- 폼에 CSRF 토큰 추가 --%>
<input type="hidden" name="csrfToken" value="${sessionScope.csrfToken}">
```

#### SQL 인젝션 방지

SQL 문자열에 사용자 입력을 직접 이어 붙이면 입력에 섞인 SQL 조각이 그대로 실행될 수 있습니다. 항상 `PreparedStatement`의 파라미터 바인딩(`?`)을 사용합니다.

```java
// 항상 PreparedStatement 사용
String sql = "SELECT * FROM users WHERE email = ? AND password = ?";
PreparedStatement pstmt = conn.prepareStatement(sql);
pstmt.setString(1, email);
pstmt.setString(2, password);
```

### 13. 실습 단계별 가이드

1~9번 절의 산출물을 어떤 순서로 만들어 가면 되는지 정리한 로드맵입니다.

#### 1단계: 기본 환경 설정

1. IntelliJ IDEA에서 새 프로젝트 생성 (Maven 또는 Gradle)
2. build.gradle 설정 및 의존성 추가
3. Tomcat 서버 설정
4. MySQL 데이터베이스 생성 및 연결

#### 2단계: 도메인 모델 구현

데이터 중심에서 시작하여 도메인 객체들을 설계합니다.

1. User 도메인: 사용자 계정, 인증, 권한 관리
2. Post 도메인: 게시글 작성, 수정, 삭제, 조회
3. Category 도메인: 게시글 분류 관리
4. Comment 도메인: 댓글 시스템
5. Session 도메인: 로그인 상태 관리

#### 3단계: 데이터 계층 구현

1. DBConnection 유틸리티 구현
2. 각 도메인별 DAO 클래스 구현
3. 기본 CRUD 메소드 구현
4. 도메인별 특화 메소드 구현 (검색, 통계 등)

#### 4단계: 인증 시스템 구현

1. 비밀번호 해싱 유틸리티 구현
2. 세션 관리 유틸리티 구현
3. 로그인/로그아웃 JSP 페이지 구현
4. 인증 체크 공통 로직 구현

#### 5단계: 게시판 기능 구현

1. 게시글 목록, 상세보기 구현
2. 게시글 작성, 수정, 삭제 구현
3. 댓글 시스템 구현
4. 파일 업로드 기능 구현

#### 6단계: 관리자 기능 구현

1. 사용자 관리 페이지
2. 카테고리 관리 페이지
3. 권한 체크 로직 구현

#### 7단계: UI/UX 개선

1. CSS 스타일링
2. JavaScript 인터랙션 추가
3. 반응형 디자인 적용 (선택사항)

### 14. 확장 기능 아이디어

기본 기능을 완성한 뒤 도전할 만한 확장 주제입니다.

#### 고급 인증 기능

- 이메일 인증
- 소셜 로그인 (OAuth)
- 2단계 인증 (2FA)
- 비밀번호 재설정

#### 게시판 고급 기능

- 게시글 좋아요/싫어요
- 태그 시스템
- 게시글 공유 기능
- 첨부파일 다중 업로드

#### 관리 기능

- 통계 대시보드
- 로그 관리
- 백업/복원 기능
- API 엔드포인트 제공

### 15. 성능 최적화 팁

#### 데이터베이스 최적화

조회 조건으로 자주 쓰는 컬럼에는 인덱스를 둡니다. 원문이 제시한 인덱스 추가 스크립트입니다.

```sql
-- 인덱스 추가
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_posts_category_id ON posts(category_id);
CREATE INDEX idx_comments_post_id ON comments(post_id);
CREATE INDEX idx_users_email ON users(email);
```

> **검증 노트**: 이 프로젝트의 4번 절 스키마에서는 위 4개가 사실상 중복입니다. `users.email`은 UNIQUE 제약이 유니크 인덱스를 이미 만들고, MySQL InnoDB는 FOREIGN KEY 컬럼(`posts.user_id`, `posts.category_id`, `comments.post_id`)에 인덱스가 없으면 자동으로 만들어 줍니다. "자주 조회하는 컬럼에 인덱스를 건다"는 패턴 자체는 유효하므로, 제약이 걸리지 않은 일반 컬럼(예: 최신순 정렬에 쓰는 `posts.created_at`)에 적용하는 예로 이해합니다.

#### 페이징 구현

게시글이 쌓이면 전체 조회 대신 `LIMIT`/`OFFSET`으로 페이지 단위로 잘라 읽습니다. 참고 코드:

```java
public class PostDAO {
    public List<Post> getPostsWithPaging(int page, int pageSize) {
        String sql = "SELECT * FROM posts ORDER BY created_at DESC LIMIT ? OFFSET ?";
        // 구현...
    }

    public int getTotalPostCount() {
        String sql = "SELECT COUNT(*) FROM posts";
        // 구현...
    }
}
```

#### 캐싱 전략

거의 바뀌지 않는 데이터는 매 요청마다 DB에서 읽지 않고 메모리에 올려 둡니다. 참고 코드:

```java
// 카테고리 목록은 자주 변경되지 않으므로 캐싱 적용
public class CategoryDAO {
    private static List<Category> cachedCategories = null;
    private static long lastCacheTime = 0;
    private static final long CACHE_DURATION = 30 * 60 * 1000; // 30분

    public List<Category> getAllCategories() {
        long currentTime = System.currentTimeMillis();
        if (cachedCategories == null || (currentTime - lastCacheTime) > CACHE_DURATION) {
            cachedCategories = loadCategoriesFromDB();
            lastCacheTime = currentTime;
        }
        return new ArrayList<>(cachedCategories);
    }
}
```

> **검증 노트**: 서블릿 컨테이너는 요청을 여러 스레드로 동시에 처리하므로 static 캐시 필드는 여러 스레드가 함께 접근합니다. 위 코드는 동기화가 없어 캐시를 중복 로드하거나 갱신이 다른 스레드에 늦게 보일 수 있습니다(학습용 단순화). 실무에서는 필드를 `volatile`로 선언하거나 `synchronized` 블록으로 감싸는 보완이 필요합니다.

### 16. 디버깅 및 트러블슈팅

#### 일반적인 문제들

**1. 한글 깨짐 문제** — 페이지 지시자와 요청·응답 인코딩을 모두 UTF-8로 통일합니다.

```java
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%
    request.setCharacterEncoding("UTF-8");
    response.setCharacterEncoding("UTF-8");
%>
```

**2. 세션 유지 문제** — 로그인이 예상보다 일찍 풀리면 세션 타임아웃 값부터 확인합니다.

```java
// 세션 타임아웃 확인
HttpSession session = request.getSession(false);
if (session != null) {
    int timeout = session.getMaxInactiveInterval();
    System.out.println("Session timeout: " + timeout + " seconds");
}
```

**3. DB 연결 문제** — DAO를 의심하기 전에 연결 자체가 되는지 확인하는 테스트 메소드를 둡니다.

```java
public class DBConnection {
    public static void testConnection() {
        try (Connection conn = getConnection()) {
            System.out.println("DB 연결 성공: " + conn.getMetaData().getURL());
        } catch (SQLException e) {
            System.err.println("DB 연결 실패: " + e.getMessage());
        }
    }
}
```

**4. JSP 컴파일 에러** — 다음을 순서대로 확인합니다.

- Tomcat logs 디렉터리의 catalina.out 파일 확인 (`startup.sh`로 시작한 Unix 계열 기준 — Windows에서는 `catalina.<날짜>.log`)
- JSP 파일의 import 문 확인
- 클래스패스 설정 확인

### 17. 프로젝트 구조 비유

JSP Model 1 아키텍처는 사서 한 명이 모든 일을 맡는 작은 도서관과 같습니다. 손님이 책을 빌리러 오면 사서가 직접 요청을 받고, 서가에서 책을 찾고, 대출카드에 기록을 남기는 것까지 혼자서 처리합니다.

이 프로젝트의 구성 요소도 같은 배역으로 움직입니다. JSP 페이지가 바로 이 사서로, 사용자 요청을 받는 일부터 데이터를 찾고 처리 결과를 보여 주는 일까지 한 파일 안에서 수행합니다. DAO는 도서 창고 관리자처럼 실제 데이터의 저장·검색·관리를 담당하고, DTO는 도서 대출카드처럼 계층 사이에서 정보를 실어 나르는 전달 수단이며, Util 클래스들은 라벨프린터나 바코드스캐너처럼 어느 업무에서나 꺼내 쓰는 도서관 비품에 해당합니다.

이 구조는 작은 도서관에서는 효율적이지만, 대형 도서관에서는 사서 한 사람이 너무 많은 일을 떠안아 복잡해집니다. 그래서 대규모 프로젝트에서는 요청을 받는 역할과 업무를 지휘하는 역할과 창고를 관리하는 역할을 분리하는 MVC 패턴으로 전환합니다.

### 18. 최종 체크리스트

마무리 전에 기능·보안·성능 세 축으로 점검합니다.

#### 기능 완성도 체크

- [ ] 회원가입/로그인/로그아웃
- [ ] 비밀번호 해싱 및 검증
- [ ] 세션 관리 및 자동 로그인
- [ ] 게시글 CRUD 기능
- [ ] 댓글 시스템
- [ ] 파일 업로드
- [ ] 권한 기반 접근 제어
- [ ] 관리자 기능

#### 보안 체크

- [ ] SQL 인젝션 방지 (PreparedStatement 사용)
- [ ] XSS 방지 (출력값 이스케이핑)
- [ ] 세션 하이재킹 방지
- [ ] 비밀번호 강도 검증
- [ ] 파일 업로드 보안

#### 성능 체크

- [ ] DB 인덱스 설정
- [ ] 페이징 구현
- [ ] 이미지 최적화
- [ ] 캐싱 전략 적용

이 가이드를 통해 JSP Model 1 기반의 완전한 블로그 시스템을 구현할 수 있습니다. 각 단계를 차근차근 따라 하면서 웹 개발의 기초를 탄탄히 다지기를 권합니다.

## 3. 블로그 미니프로젝트 — JDBC+JSP·서블릿 단계

[[guide-java-mini-projects]] 6절 블로그 작성하기 미니프로젝트의 개발 단계 중 Spring 이전 두 단계입니다. 3단계(Spring 프레임워크 적용)는 원래 페이지에 남아 있습니다.

### 1단계: JDBC + JSP 구현 (목록, 쓰기, 상세읽기, 수정하기, 삭제하기, 로그인)
- JDBC를 이용한 데이터베이스 연결 및 쿼리 실행
- JSP를 이용한 뷰 구현
- 각 기능별 JSP 페이지 구현
  - 로그인/회원가입 페이지
  - 게시글 목록/상세/작성/수정 페이지
  - 댓글 기능
  - 관리자 페이지

### 2단계: MVC 패턴 + 서블릿 구현 (목록, 쓰기, 상세읽기, 수정하기, 삭제하기, 로그인)
- 1단계 코드를 MVC 패턴으로 리팩토링
- 모델(DAO, DTO), 뷰(JSP), 컨트롤러(서블릿) 분리
  - 서블릿을 이용한 컨트롤러 구현
- Front Controller 패턴 적용
- 서비스 계층 추가

## 관련 페이지

- [[guide-java-mini-projects]] — 블로그 미니프로젝트(요구사항·Spring 단계)
- [[guide-java-tomcat-war-deploy]] — Tomcat WAR 배포
- [[java-study-ch08]] — Tomcat 실행과 설정
- [[java-study-ch11]] — 부록 안내
