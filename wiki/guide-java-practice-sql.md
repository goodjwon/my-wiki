---
title: "실습 — DB 설계 시나리오와 SQL 연습"
type: synthesis
tags: [java, practice, database, sql, ch07]
sources: [java-study-ch07, java-study/java-study-ch07-데이터접근과SQL.md]
created: 2026-12-04
updated: 2026-12-04
description: "7장 데이터 접근과 SQL을 읽은 뒤 손으로 풀어 보는 DB 설계 시나리오, SQL 연습문제와 풀이, 설계 Q&A를 모은 실습 페이지입니다."
---

# 실습 — DB 설계 시나리오와 SQL 연습

> **이 페이지는**: [[java-study-ch07]](데이터 접근과 SQL)의 7.4 데이터베이스 설계와 7.5 SQL 기본기를 읽은 뒤 손으로 풀어 보는 연습 자료입니다. 1절은 설계 시나리오, 2~3절은 SQL 연습문제와 풀이, 4절은 설계할 때 자주 묻는 질문입니다.

---

## 1. DB 설계 추가 시나리오

**🎯 목표**: 추가 시나리오로 설계 감각을 넓힌다.

아래 시나리오 다섯 개는 가상의 기획자가 전달한 서비스 요구사항을 따옴표 안에 그대로 옮긴 것입니다. [[java-study-ch07]] 7.4에서 잡은 `개체 -> 관계 -> 제약조건 -> 인덱스` 순서를 다른 도메인에 다시 적용해 보는 연습 자료로, 시나리오 1은 요구사항을 테이블 정의서까지 옮긴 풀이 예시를 함께 싣고, 시나리오 2~5는 같은 방식으로 직접 설계해 보는 과제입니다.

### 시나리오 1: 온라인 학습 플랫폼

"우리 서비스는 학생과 교사가 온라인에서 효과적으로 학습할 수 있는 교육 플랫폼을 목표로 합니다. 사용자는 학생과 교사로 구분되어 회원가입 및 로그인할 수 있어야 합니다. 교사는 다양한 주제의 강의를 생성하고, 각 강의에는 제목, 설명, 난이도, 대상 학년이 포함되어야 합니다.

강의 내에서 교사는 여러 개의 강의 자료(문서, 비디오, 퀴즈 등)를 업로드할 수 있어야 하며, 각 자료는 특정 순서로 정렬되어야 합니다. 학생들은 강의에 등록하고, 진도율을 확인할 수 있어야 합니다.

상호작용을 위해 학생들은 각 강의 자료에 질문을 남길 수 있으며, 교사나 다른 학생들이 이에 답변할 수 있어야 합니다. 또한 질문에 대한 추가 질문(대댓글)도 가능해야 합니다.

효과적인 학습 관리를 위해 각 학생의 퀴즈 점수와 과제 제출 현황을 추적할 수 있어야 하며, 교사는 전체 학생의 성취도를 대시보드에서 확인할 수 있어야 합니다.

마지막으로, 검색 기능을 통해 학생들이 관심 있는 주제나 키워드로 강의를 찾을 수 있도록 각 강의에는 여러 주제 태그를 지정할 수 있어야 합니다."

### 온라인 학습 플랫폼 테이블 정의서

위 요구사항을 관계형 스키마로 옮기면 아래 테이블 20개가 나옵니다. 표 하나가 테이블 하나이고, 각 행은 그 테이블의 컬럼입니다. 어떤 문장이 어떤 테이블·FK로 바뀌었는지 대응시키며 읽습니다.

#### 1. 사용자(users)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 사용자 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| email | VARCHAR(255) | 이메일 주소 | UNIQUE, NOT NULL |
| password | VARCHAR(255) | 비밀번호(해시화) | NOT NULL |
| name | VARCHAR(100) | 사용자 이름 | NOT NULL |
| user_type | ENUM('student', 'teacher') | 사용자 타입 | NOT NULL |
| created_at | DATETIME | 생성 일시 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | DATETIME | 수정 일시 | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |
#### 2. 학생(students)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 학생 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| user_id | INT | 사용자 ID | FOREIGN KEY (users.id), UNIQUE, NOT NULL |
| grade_level | VARCHAR(50) | 학년 정보 | NULL |
| created_at | DATETIME | 생성 일시 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | DATETIME | 수정 일시 | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |
#### 3. 교사(teachers)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 교사 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| user_id | INT | 사용자 ID | FOREIGN KEY (users.id), UNIQUE, NOT NULL |
| specialization | VARCHAR(100) | 전문 분야 | NULL |
| created_at | DATETIME | 생성 일시 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | DATETIME | 수정 일시 | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |
#### 4. 강의(courses)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 강의 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| teacher_id | INT | 교사 ID | FOREIGN KEY (teachers.id), NOT NULL |
| title | VARCHAR(255) | 강의 제목 | NOT NULL |
| description | TEXT | 강의 설명 | NULL |
| difficulty | ENUM('beginner', 'intermediate', 'advanced') | 난이도 | NOT NULL |
| target_grade | VARCHAR(50) | 대상 학년 | NULL |
| created_at | DATETIME | 생성 일시 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | DATETIME | 수정 일시 | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |
#### 5. 강의 자료(course_contents)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 강의 자료 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| course_id | INT | 강의 ID | FOREIGN KEY (courses.id), NOT NULL |
| title | VARCHAR(255) | 자료 제목 | NOT NULL |
| content_type | ENUM('document', 'video', 'quiz', 'assignment') | 자료 타입 | NOT NULL |
| order_index | INT | 자료 순서 | NOT NULL |
| created_at | DATETIME | 생성 일시 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | DATETIME | 수정 일시 | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |
#### 6. 문서(contents)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 문서 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| content_id | INT | 강의 자료 ID | FOREIGN KEY (course_contents.id), UNIQUE, NOT NULL |
| content_type | ENUM | 구분 (video/document) | NOT NULL |
| file_path | VARCHAR(255) | 파일 경로 | NOT NULL |
| file_type | VARCHAR(50) | 파일 타입 | NOT NULL |
#### 7. 비디오(videos)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 비디오 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| content_id | INT | 강의 자료 ID | FOREIGN KEY (course_contents.id), UNIQUE, NOT NULL |
| video_url | VARCHAR(255) | 비디오 URL | NOT NULL |
| duration | INT | 비디오 길이(초) | NULL |
#### 8. 퀴즈(quizzes)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 퀴즈 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| content_id | INT | 강의 자료 ID | FOREIGN KEY (course_contents.id), UNIQUE, NOT NULL |
| title | VARCHAR(255) | 퀴즈 제목 | NOT NULL |
| total_points | INT | 총 점수 | DEFAULT 100, NOT NULL |
#### 9. 퀴즈 문항(quiz_questions)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 문항 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| quiz_id | INT | 퀴즈 ID | FOREIGN KEY (quizzes.id), NOT NULL |
| question_text | TEXT | 문제 내용 | NOT NULL |
| question_type | ENUM('multiple_choice', 'true_false', 'short_answer') | 문제 타입 | NOT NULL |
| points | INT | 배점 | DEFAULT 1, NOT NULL |
| order_index | INT | 문제 순서 | NOT NULL |
#### 10. 퀴즈 보기(quiz_options)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 보기 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| question_id | INT | 문항 ID | FOREIGN KEY (quiz_questions.id), NOT NULL |
| option_text | TEXT | 보기 내용 | NOT NULL |
| is_correct | BOOLEAN | 정답 여부 | NOT NULL |
| order_index | INT | 보기 순서 | NOT NULL |
#### 11. 과제(assignments)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 과제 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| content_id | INT | 강의 자료 ID | FOREIGN KEY (course_contents.id), UNIQUE, NOT NULL |
| title | VARCHAR(255) | 과제 제목 | NOT NULL |
| description | TEXT | 과제 설명 | NULL |
| due_date | DATETIME | 제출 기한 | NULL |
#### 12. 질문(questions)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 질문 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| content_id | INT | 강의 자료 ID | FOREIGN KEY (course_contents.id), NOT NULL |
| student_id | INT | 학생 ID | FOREIGN KEY (students.id), NOT NULL |
| content | TEXT | 질문 내용 | NOT NULL |
| created_at | DATETIME | 생성 일시 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | DATETIME | 수정 일시 | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |
#### 13. 답변(answers)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 답변 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| question_id | INT | 질문 ID | FOREIGN KEY (questions.id), NOT NULL |
| user_id | INT | 사용자 ID | FOREIGN KEY (users.id), NOT NULL |
| parent_answer_id | INT | 부모 답변 ID | FOREIGN KEY (answers.id), NULL |
| content | TEXT | 답변 내용 | NOT NULL |
| created_at | DATETIME | 생성 일시 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | DATETIME | 수정 일시 | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |
#### 14. 퀴즈 제출(quiz_submissions)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 제출 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| quiz_id | INT | 퀴즈 ID | FOREIGN KEY (quizzes.id), NOT NULL |
| student_id | INT | 학생 ID | FOREIGN KEY (students.id), NOT NULL |
| score | INT | 획득 점수 | NOT NULL |
| submitted_at | DATETIME | 제출 일시 | DEFAULT CURRENT_TIMESTAMP |
#### 15. 퀴즈 답안(quiz_answers)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 답안 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| submission_id | INT | 제출 ID | FOREIGN KEY (quiz_submissions.id), NOT NULL |
| question_id | INT | 문항 ID | FOREIGN KEY (quiz_questions.id), NOT NULL |
| selected_option_id | INT | 선택한 보기 ID | FOREIGN KEY (quiz_options.id), NULL |
| answer_text | TEXT | 주관식 답변 | NULL |
| is_correct | BOOLEAN | 정답 여부 | NOT NULL |
| points_earned | INT | 획득 점수 | NOT NULL |
#### 16. 과제 제출(assignment_submissions)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 제출 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| assignment_id | INT | 과제 ID | FOREIGN KEY (assignments.id), NOT NULL |
| student_id | INT | 학생 ID | FOREIGN KEY (students.id), NOT NULL |
| submission_file | VARCHAR(255) | 제출 파일 경로 | NULL |
| submission_text | TEXT | 제출 내용 | NULL |
| status | ENUM('pending', 'graded') | 상태 | DEFAULT 'pending', NOT NULL |
| grade | INT | 성적 | NULL |
| feedback | TEXT | 피드백 | NULL |
| submitted_at | DATETIME | 제출 일시 | DEFAULT CURRENT_TIMESTAMP |
#### 17. 태그(tags)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 태그 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| name | VARCHAR(50) | 태그 이름 | UNIQUE, NOT NULL |
| created_at | DATETIME | 생성 일시 | DEFAULT CURRENT_TIMESTAMP |
#### 18. 강의-태그(course_tags)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 관계 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| course_id | INT | 강의 ID | FOREIGN KEY (courses.id), NOT NULL |
| tag_id | INT | 태그 ID | FOREIGN KEY (tags.id), NOT NULL |

> 인덱스: UNIQUE (course_id, tag_id) — 중복 방지

#### 19. 학생-강의(student_courses)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 등록 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| student_id | INT | 학생 ID | FOREIGN KEY (students.id), NOT NULL |
| course_id | INT | 강의 ID | FOREIGN KEY (courses.id), NOT NULL |
| progress_percentage | FLOAT | 진도율(%) | DEFAULT 0, NOT NULL |
| enrolled_at | DATETIME | 등록 일시 | DEFAULT CURRENT_TIMESTAMP |
| last_accessed_at | DATETIME | 마지막 접속 일시 | DEFAULT CURRENT_TIMESTAMP |

> 인덱스: UNIQUE (student_id, course_id) — 중복 방지

#### 20. 학생 컨텐츠 진도(student_content_progress)

| 컬럼명 | 데이터 타입 | 설명 | 제약조건 |
|---|---|---|---|
| id | INT | 진도 식별자 | PRIMARY KEY, AUTO_INCREMENT |
| student_id | INT | 학생 ID | FOREIGN KEY (students.id), NOT NULL |
| content_id | INT | 강의 자료 ID | FOREIGN KEY (course_contents.id), NOT NULL |
| is_completed | BOOLEAN | 완료 여부 | DEFAULT FALSE, NOT NULL |
| last_accessed_at | DATETIME | 마지막 접속 일시 | DEFAULT CURRENT_TIMESTAMP |
| completed_at | DATETIME | 완료 일시 | NULL |

> 인덱스: UNIQUE (student_id, content_id) — 중복 방지

##### 시나리오 2: 레시피 공유 애플리케이션

"우리 앱은 요리 애호가들이 자신만의 레시피를 공유하고 다른 사람들의 레시피를 발견할 수 있는 플랫폼을 제공합니다. 사용자는 고유 아이디로 가입하여 프로필을 설정할 수 있으며, 각 프로필에는 요리 전문 분야와 짧은 자기소개가 포함됩니다.

사용자는 레시피를 등록할 수 있으며, 각 레시피에는 제목, 요리 시간, 난이도, 재료 목록, 조리 단계, 완성된 요리 사진이 포함되어야 합니다. 조리 단계는 순서대로 표시되어야 하며, 각 단계마다 텍스트 설명과 선택적으로 사진을 추가할 수 있어야 합니다.

사용자들은 레시피에 별점을 매기고 리뷰를 남길 수 있으며, 리뷰에는 텍스트 설명과 함께 실제로 요리해본 사진을 첨부할 수 있어야 합니다. 레시피 작성자는 리뷰에 답변을 달 수 있어야 합니다.

사용자들이 원하는 레시피를 쉽게 찾을 수 있도록 요리 종류(한식, 중식, 양식 등), 재료, 조리 방법(찜, 볶음, 구이 등)에 따라 레시피를 분류하고 태그를 지정할 수 있어야 합니다.

추가 기능으로, 사용자들은 마음에 드는 레시피를 저장하여 나중에 쉽게 찾아볼 수 있어야 하며, 일주일치 식단을 계획할 수 있는 캘린더 기능도 제공되어야 합니다."

##### 시나리오 3: 프리랜서 마켓플레이스

"우리 플랫폼은 프리랜서와 프로젝트 의뢰인을 연결하는 마켓플레이스입니다. 사용자는 프리랜서나 의뢰인으로 회원가입하고 프로필을 작성할 수 있습니다. 프리랜서 프로필에는 이름, 직업, 전문 분야, 경력, 포트폴리오, 시간당 요율이 포함되어야 합니다.

의뢰인은 프로젝트를 등록할 수 있으며, 각 프로젝트에는 제목, 상세 설명, 필요한 기술, 예산 범위, 마감일이 명시되어야 합니다. 프리랜서들은 이에 맞춰 제안서를 제출할 수 있어야 하며, 제안서에는 가격 견적, 작업 기간, 접근 방식 등이 포함됩니다.

의뢰인은 제출된 제안서들을 검토하고 프리랜서를 선택할 수 있어야 하며, 계약이 체결되면 작업 진행 상태를 추적할 수 있어야 합니다. 작업은 여러 단계(마일스톤)로 나뉠 수 있으며, 각 단계가 완료될 때마다 결제가 이루어질 수 있어야 합니다.

프로젝트 완료 후에는 의뢰인과 프리랜서가 서로에 대한 리뷰와 평점을 남길 수 있어야 하며, 이는 각 사용자의 평판 점수에 반영됩니다.

효율적인 검색을 위해 프로젝트와 프리랜서 모두 관련 기술이나 산업 분야로 태그를 지정할 수 있어야 하며, 의뢰인은 필요한 기술을 갖춘 프리랜서를 쉽게 찾을 수 있어야 합니다."

##### 시나리오 4: 여행 계획 및 리뷰 플랫폼

"우리 서비스는 여행자들이 여행 경험을 공유하고 새로운 여행을 계획할 수 있는 플랫폼입니다. 사용자는 개인 프로필을 만들어 방문한 국가와 도시, 여행 스타일 등을 설정할 수 있습니다.

사용자는 방문한 장소에 대한 리뷰를 작성할 수 있으며, 각 리뷰에는 장소명, 방문 날짜, 평점, 상세 설명, 사진 등이 포함됩니다. 또한 방문한 장소의 카테고리(숙소, 식당, 관광지 등)를 지정하고 예산 범위, 추천 방문 시간대 등의 정보도 제공할 수 있어야 합니다.

사용자들은 다른 사람의 리뷰에 댓글을 남기거나 질문을 할 수 있으며, 리뷰 작성자는 이에 대해 답변할 수 있어야 합니다. 유용한 정보를 제공한 리뷰에는 '도움이 됨' 표시를 할 수 있습니다.

여행 계획 기능을 통해 사용자는 방문할 도시와 날짜를 선택하고, 일별 일정에 방문할 장소를 추가할 수 있어야 합니다. 계획된 여행은 다른 사용자들과 공유하거나 비공개로 설정할 수 있어야 합니다.

효과적인 검색을 위해 리뷰와 장소에는 지역, 활동 유형(모험, 문화, 휴식 등), 여행자 유형(가족, 커플, 솔로 등)에 따른 태그를 지정할 수 있어야 합니다."

##### 시나리오 5: 헬스케어 및 피트니스 트래킹 앱

"우리 앱은 사용자들이 건강 목표를 설정하고 일상적인 운동과 영양 섭취를 추적할 수 있는 종합적인 헬스케어 플랫폼입니다. 사용자는 가입 시 기본 정보(나이, 성별, 키, 체중)와 함께 건강 목표(체중 감량, 근육 증가, 전반적인 건강 개선 등)를 설정할 수 있습니다.

사용자는 매일의 운동 세션을 기록할 수 있으며, 각 세션에는 운동 유형, 지속 시간, 강도, 소모 칼로리, 운동 중 느낌 등을 포함할 수 있습니다. 특히 웨이트 트레이닝의 경우 각 운동별 세트, 횟수, 무게를 상세히 기록할 수 있어야 합니다.

식단 추적 기능을 통해 사용자는 매 끼니마다 섭취한 음식과 양을 기록할 수 있으며, 이를 통해 총 칼로리와 영양소(단백질, 탄수화물, 지방, 비타민 등) 섭취량을 자동으로 계산해야 합니다.

사용자들은 자신만의 운동 루틴이나 건강식 레시피를 커뮤니티에 공유할 수 있으며, 다른 사용자들은 이에 댓글을 달거나 '좋아요'를 표시할 수 있습니다. 또한 비슷한 목표를 가진 사용자들이 서로 응원하고 동기부여할 수 있는 그룹 기능도 필요합니다.

정기적인 건강 체크를 위해 사용자는 체중, 체지방률, 근육량 등의 신체 측정치를 기록할 수 있어야 하며, 이러한 데이터를 기반으로 한 진행 상황 그래프와 분석 정보를 제공해야 합니다."

### 추가로 설계해볼 수 있는 시나리오 아이디어

- 게시판 애플리케이션을 설계해 봅니다.
- 블로그 플랫폼을 설계해 봅니다.
- SNS(소셜 네트워크 서비스)를 설계해 봅니다.
- 칼로리 계산 앱을 설계해 봅니다.
- RPG 던전 게임을 설계해 봅니다 (예: 도스 명령 기반 프로토타입 → Unity로 포팅, JSON으로 데이터 저장).

---

---

## 2. SQL 연습 문제

**🎯 목표**: SQL을 연습 문제로 굳힌다.

#### 개요

이 문서는 `SQL 기본기: DDL, DML, JOIN, 집계`를 읽은 뒤 바로 이어서 푸는 실전문제 모음입니다. 초중급 Java 개발자가 SQL 기본기와 실무 감각을 함께 익힐 수 있도록 구성했습니다. 단순히 문법을 외우기보다, 스키마를 읽고 JOIN, 집계, 서브쿼리, 윈도우 함수를 상황에 맞게 선택하는 힘을 기르는 것을 목표로 합니다.

#### 어떻게 활용하면 좋은가

- 먼저 스키마를 직접 생성합니다.
- 샘플 데이터를 넣고 문제를 한 번 스스로 풉니다.
- 그 다음 `EXPLAIN`, 인덱스, 실행 순서를 함께 생각합니다.
- 가능하면 JPA 또는 MyBatis 코드로도 한 번 연결해봅니다.
#### 실습용 스키마

```sql
CREATE DATABASE company_db;
USE company_db;

CREATE TABLE departments (
  department_id INT PRIMARY KEY,
  department_name VARCHAR(50) NOT NULL
);

CREATE TABLE employees (
  employee_id INT PRIMARY KEY,
  first_name VARCHAR(50),
  last_name VARCHAR(50),
  email VARCHAR(100),
  hire_date DATE,
  department_id INT,
  CONSTRAINT fk_department FOREIGN KEY (department_id) REFERENCES departments (department_id)
);

CREATE TABLE salaries (
  salary_id INT PRIMARY KEY,
  employee_id INT,
  salary_amount DECIMAL(10,2),
  start_date DATE,
  end_date DATE,
  CONSTRAINT fk_employee FOREIGN KEY (employee_id) REFERENCES employees (employee_id)
);
```

#### 샘플 데이터

이 문서는 정해진 샘플 데이터 스크립트를 따로 제공하지 않습니다. 부서 두세 개와 직원 몇 명, 급여 이력을 직접 `INSERT`해서 시작하고, 필요하면 직원을 더 추가해서 난이도를 높입니다. 중요한 것은 문제를 풀 수 있는 최소 데이터셋을 직접 손에 익히는 것입니다. 이때 현재 유효한 급여 행은 `end_date = '9999-12-31'`로 넣습니다 — 종료일이 아직 정해지지 않은 이력을 나타내는 이 문제집의 표기 규약입니다.

#### 문제 구성

##### 1. 기본 SELECT와 JOIN

- 모든 직원 조회
- 특정 부서 직원 조회
- 직원과 부서를 조인해서 조회
- 현재 급여만 필터링해서 조회
- 입사일 기준 정렬과 상위 N건 조회
##### 2. DDL과 DML

- 부서 추가
- 직원 추가
- 컬럼 추가
- 특정 직원 수정
- 트랜잭션 시작 후 ROLLBACK 연습
##### 3. 집계와 GROUP BY

- 부서별 직원 수
- 부서별 평균 급여
- 급여 구간별 분포
- 중복 이메일 탐지
##### 4. 서브쿼리와 고급 JOIN

- 두 번째로 높은 급여 찾기
- 평균 이상 급여 직원 찾기
- 부서 평균보다 높은 급여 찾기
- 직원 수가 평균 이상인 부서 찾기
##### 5. 윈도우 함수

- `ROW_NUMBER()`로 입사 순위 매기기
- `RANK()`로 부서별 급여 순위 계산
- `LAG()`로 급여 증가율 계산
- `SUM() OVER (...)`로 누적합 계산
#### 예시 문제

아래 세 문제는 문제 제목 바로 밑에 정답 SQL을 함께 실은 풀이 예시입니다. 나머지 문제의 풀이는 3절에서 다룹니다.

##### 문제 1. 현재 재직 중인 직원의 현재 급여 조회

```sql
SELECT e.employee_id, e.first_name, e.last_name, s.salary_amount
FROM employees e
JOIN salaries s ON e.employee_id = s.employee_id
WHERE s.end_date = '9999-12-31';
```

##### 문제 2. 부서별 평균 급여 구하기

```sql
SELECT d.department_name, ROUND(AVG(s.salary_amount), 2) AS avg_salary
FROM departments d
JOIN employees e ON d.department_id = e.department_id
JOIN salaries s ON e.employee_id = s.employee_id
WHERE s.end_date = '9999-12-31'
GROUP BY d.department_name;
```

##### 문제 3. 급여 순위 매기기

```sql
SELECT e.employee_id,
       e.first_name,
       e.last_name,
       s.salary_amount,
       DENSE_RANK() OVER (ORDER BY s.salary_amount DESC) AS salary_rank
FROM employees e
JOIN salaries s ON e.employee_id = s.employee_id
WHERE s.end_date = '9999-12-31';
```

#### 연습할 때 체크할 포인트

- `INNER JOIN`과 `LEFT JOIN`의 차이를 정확히 구분했는가
- 집계 쿼리에서 `GROUP BY`와 `WHERE`, `HAVING` 순서를 이해했는가
- 서브쿼리 대신 JOIN으로 바꿀 수 있는지 생각해봤는가
- 윈도우 함수가 일반 집계와 어떻게 다른지 이해했는가
#### Java 프로젝트와 연결하기

이 연습은 SQL만의 문제가 아닙니다.

- JPA에서는 어떤 쿼리가 N+1로 이어질지 감을 잡게 해줍니다.
- MyBatis에서는 어떤 조회를 XML로 분리하면 좋은지 감을 잡게 해줍니다.
- Querydsl에서는 어떤 조건 조합이 동적 쿼리 후보인지 보이기 시작합니다.
#### 정리

SQL 실력은 문법 암기보다 문제를 많이 풀어보는 과정에서 자랍니다. 특히 JOIN, 집계, 윈도우 함수는 실무에서 계속 반복되므로, 단순한 정답 작성보다 왜 그 쿼리를 선택했는지 설명할 수 있어야 합니다.

#### 한 줄 정리

SQL 연습의 목표는 쿼리를 쓰는 손보다, 데이터를 읽는 눈을 기르는 데 있습니다.

---

---

## 3. SQL 연습 문제 풀이

**🎯 목표**: SQL 연습 문제 풀이를 단계별로 확인한다.

### 개요
이 문서는 `SQL 연습 문제`의 풀이 가이드입니다. 정답만 나열하기보다, 왜 그 쿼리를 선택했는지와 다른 방식으로 풀 수 있는지까지 함께 보는 것이 목적입니다. 초중급 Java 개발자라면 결과를 맞히는 것에서 멈추지 않고, 실행 방식과 대안까지 설명할 수 있어야 합니다.

### 풀이를 읽는 방법
- 먼저 문제를 스스로 풀어봅니다.
- 그 다음 이 문서의 풀이와 비교합니다.
- 결과가 같아도 JOIN 방식, 필터 위치, 윈도우 함수 사용 여부를 다시 봅니다.
- 가능하면 `EXPLAIN`으로 실행 계획까지 확인합니다.

### 기본 SELECT와 JOIN 풀이

#### 모든 직원 정보 조회
```sql
SELECT *
FROM employees;
```
가장 단순한 형태입니다. 실제 서비스에서는 `SELECT *`보다 필요한 컬럼만 고르는 습관이 더 좋습니다.

#### 특정 부서 직원 조회
```sql
SELECT e.employee_id, e.first_name, e.last_name, d.department_name
FROM employees e
JOIN departments d ON e.department_id = d.department_id
WHERE d.department_name = 'Sales';
```
이 문제의 핵심은 `employees`만으로는 부서명을 알 수 없기 때문에 `JOIN`이 필요하다는 점입니다.

#### 특정 직원의 급여 이력 조회
```sql
SELECT salary_id, employee_id, salary_amount, start_date, end_date
FROM salaries
WHERE employee_id = 101
ORDER BY start_date ASC;
```
이력 조회에서는 정렬 기준이 빠지기 쉽습니다. 시간 축이 있는 데이터는 정렬까지 포함해야 의미가 살아납니다.

### 집계와 GROUP BY 풀이

#### 부서별 직원 수
```sql
SELECT d.department_id, d.department_name, COUNT(e.employee_id) AS employee_count
FROM departments d
LEFT JOIN employees e ON d.department_id = e.department_id
GROUP BY d.department_id, d.department_name
ORDER BY d.department_id;
```
부서에 속한 직원이 한 명도 없더라도 결과에 보여야 하므로 `LEFT JOIN`이 자연스럽습니다.

#### 부서별 평균 급여
```sql
SELECT d.department_name, ROUND(AVG(s.salary_amount), 2) AS avg_salary
FROM departments d
JOIN employees e ON d.department_id = e.department_id
JOIN salaries s ON e.employee_id = s.employee_id
WHERE s.end_date = '9999-12-31'
GROUP BY d.department_name;
```
현재 급여만 보려면 종료일 조건을 함께 둬야 합니다. 그렇지 않으면 과거 급여 이력까지 평균에 섞입니다.

### DDL과 DML 풀이

#### 직원 추가
```sql
INSERT INTO employees (employee_id, first_name, last_name, email, hire_date, department_id)
VALUES (121, 'David', 'Kim', 'david.kim2@example.com', '2023-08-01', 30);
```
샘플 데이터와 충돌하지 않도록 새로운 식별자를 쓰는 것이 안전합니다.

#### 트랜잭션과 ROLLBACK
```sql
START TRANSACTION;

UPDATE employees
SET first_name = CONCAT(first_name, '_updated')
WHERE employee_id < 105;

ROLLBACK;
```
이 문제는 SQL 문법보다, 변경 내용을 실제로 되돌릴 수 있다는 점을 체감하는 것이 중요합니다.

### 서브쿼리와 고급 JOIN 풀이

#### 두 번째로 높은 급여
```sql
SELECT e.employee_id, e.first_name, e.last_name, s.salary_amount
FROM employees e
JOIN salaries s ON e.employee_id = s.employee_id
WHERE s.end_date = '9999-12-31'
  AND s.salary_amount = (
      SELECT DISTINCT salary_amount
      FROM salaries
      WHERE end_date = '9999-12-31'
      ORDER BY salary_amount DESC
      LIMIT 1, 1
  );
```
이 문제는 단순 정렬과 `LIMIT`만으로도 풀 수 있지만, 윈도우 함수로 다시 풀어보면 더 안정적인 해법을 익힐 수 있습니다.

#### 평균 이상 급여 직원 조회
```sql
SELECT e.employee_id, e.first_name, e.last_name, s.salary_amount
FROM employees e
JOIN salaries s ON e.employee_id = s.employee_id
WHERE s.end_date = '9999-12-31'
  AND s.salary_amount > (
      SELECT AVG(salary_amount)
      FROM salaries
      WHERE end_date = '9999-12-31'
  );
```
이 문제에서는 전체 평균을 먼저 계산한 뒤 비교하는 사고가 중요합니다.

### 윈도우 함수 풀이

#### 급여 순위 계산
```sql
SELECT e.employee_id,
       e.first_name,
       e.last_name,
       s.salary_amount,
       DENSE_RANK() OVER (ORDER BY s.salary_amount DESC) AS salary_rank
FROM employees e
JOIN salaries s ON e.employee_id = s.employee_id
WHERE s.end_date = '9999-12-31';
```
윈도우 함수는 집계 결과를 행 단위 데이터와 함께 보여줄 수 있다는 점이 핵심입니다.

#### 급여 증가율 계산
```sql
SELECT e.employee_id,
       s.salary_amount,
       LAG(s.salary_amount) OVER (PARTITION BY e.employee_id ORDER BY s.start_date) AS previous_salary
FROM employees e
JOIN salaries s ON e.employee_id = s.employee_id;
```
`LAG`를 이해하면 이력 데이터 분석 문제를 훨씬 쉽게 풀 수 있습니다.

### 자주 틀리는 포인트
- `LEFT JOIN`이 필요한 문제를 `INNER JOIN`으로 푸는 경우
- 현재 급여 조건을 빠뜨리는 경우
- `GROUP BY` 컬럼과 SELECT 컬럼 관계를 놓치는 경우
- 윈도우 함수와 일반 집계 함수를 혼동하는 경우

### 정리
풀이 문서는 정답 확인용 문서가 아니라, SQL 문제를 어떤 관점으로 접근해야 하는지 보여주는 해설서로 읽는 것이 좋습니다. 같은 결과를 내더라도 더 명확하고 유지보수하기 쉬운 SQL을 쓰는 방향으로 계속 다듬는 연습이 필요합니다.

### 한 줄 정리
좋은 SQL 풀이란 정답을 맞히는 것보다, 왜 그 쿼리가 적절한지 설명할 수 있는 풀이입니다.

---

## 4. 자주 묻는 질문 — 데이터베이스 설계 Q&A

**🎯 목표**: 정규화·인덱스·트랜잭션에 대한 자주 묻는 판단 기준을 잡는다.

### 개요
이 문서는 데이터베이스 설계를 공부할 때 자주 마주치는 질문을 정리한 Q&A 문서입니다. 설계 원칙은 단순하게 보이지만, 실제로는 성능, 일관성, 운영, 백업까지 같이 고민해야 합니다.

### 왜 중요한가
초중급 개발자는 종종 `정규화가 무조건 좋은가`, `인덱스는 많이 만들수록 좋은가`, `트랜잭션은 언제 신경써야 하나` 같은 질문에서 막힙니다. 이 문서는 그 판단 기준을 잡기 위한 참고 문서입니다.

### 정규화를 하면 성능이 떨어지나요
정규화 자체가 문제라기보다, 정규화된 구조 위에서 어떤 조회 패턴이 반복되는지가 더 중요합니다.

- 정규화는 중복을 줄이고 수정 일관성을 높입니다.
- 대신 조회 시 JOIN이 늘어날 수 있습니다.
- 그러나 대부분의 서비스는 먼저 정규화된 설계로 시작하는 편이 안전합니다.

예를 들어 JOIN에 쓰이는 FK 컬럼에는 아래처럼 인덱스를 겁니다.

```sql
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_comments_post_id ON comments(post_id);
```
성능이 걱정된다면 보통은 역정규화보다 인덱스, 쿼리 최적화, 캐시를 먼저 검토합니다.

### 역정규화는 언제 고려하나요
역정규화는 읽기 성능이 압도적으로 중요하고, 계산 비용이 큰 값을 자주 보여줘야 할 때 고려합니다.
예를 들면:

- 게시글 목록에 댓글 수를 항상 보여줘야 하는 경우
- 상품 목록에 평균 평점과 리뷰 수를 반복적으로 노출하는 경우
- 집계 결과를 실시간처럼 읽어야 하는 경우

댓글 수를 게시글 테이블에 `comment_count` 컬럼으로 미리 저장해 두는 역정규화 예시는 이렇습니다.

```sql
CREATE TABLE posts (
    id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    comment_count INT DEFAULT 0
);
```
다만 중복된 값을 저장하면 수정 경로가 늘어나므로, 갱신 전략까지 같이 설계해야 합니다.

### 인덱스는 어떻게 잡아야 하나요
인덱스는 많이 만드는 것이 아니라, 자주 조회되는 조건에 맞게 만드는 것입니다.

- `WHERE` 조건에 자주 등장하는 컬럼
- `JOIN`에 사용되는 FK 컬럼
- 정렬과 페이징에 자주 사용되는 컬럼

```sql
CREATE INDEX idx_products_category_price ON products(category_id, price);
EXPLAIN SELECT *
FROM products
WHERE category_id = 5 AND price > 1000;
```
복합 인덱스는 컬럼 순서가 매우 중요합니다. 선택도가 높은 컬럼과 실제 조회 패턴을 같이 봐야 합니다.

### 트랜잭션과 락은 언제부터 의식해야 하나요
한 번의 처리에서 여러 데이터가 함께 바뀌는 순간부터 트랜잭션을 생각해야 합니다.
예를 들어:

- 주문 생성과 재고 차감
- 계좌 이체
- 좌석 예약

재고 차감과 주문 생성을 한 트랜잭션으로 묶으면 아래 모양이 됩니다.

```sql
START TRANSACTION;
SELECT stock_quantity FROM products WHERE id = 101 FOR UPDATE;
UPDATE products SET stock_quantity = stock_quantity - 1 WHERE id = 101;
INSERT INTO orders (product_id, quantity, user_id) VALUES (101, 1, 42);
COMMIT;
```
락은 데이터 일관성을 지키기 위한 도구지만, 너무 길게 잡으면 성능 저하와 교착 상태를 부릅니다.

### 백업은 어느 수준까지 준비해야 하나요
운영을 생각한다면 백업은 설계의 일부입니다.

- 정기 백업
- 다른 물리적 위치 보관
- 복원 테스트
이 세 가지가 함께 있어야 의미가 있습니다.

MySQL 기준의 백업·복원 명령 예시는 다음과 같습니다.

```bash
mysqldump -u root -p mydb > mydb_backup.sql
mysql -u root -p mydb < mydb_backup.sql
```
복원 테스트를 하지 않은 백업은 실제 장애 시 믿기 어렵습니다.

### 초중급 개발자가 가장 자주 하는 오해
- 정규화만 잘하면 성능 문제는 사라진다고 생각함
- 인덱스는 많을수록 좋다고 생각함
- 트랜잭션은 결제 시스템에만 필요하다고 생각함
- 백업은 운영팀의 일이라 개발자는 몰라도 된다고 생각함
실제로는 이 네 가지 모두 설계 단계에서 개발자가 이해하고 있어야 합니다.

### 정리
DB 설계 Q&A의 핵심은 정답 암기가 아니라 판단 기준을 만드는 데 있습니다. 구조를 먼저 단단하게 만들고, 실제 병목이 보일 때 인덱스와 역정규화, 캐시, 운영 전략을 조합하는 쪽이 더 건강한 접근입니다.

### 한 줄 정리
DB 설계의 좋은 답은 항상 하나가 아니라, 일관성·성능·운영 비용 사이의 균형에서 나옵니다.

---

## 관련 페이지

- [[java-study-ch07]] — 7장 데이터 접근과 SQL (이 페이지의 대응 장)
- [[guide-java-querydsl-deep-dive]] — 심화: Querydsl 실전 구성
- [[guide-java-practice-spring-library]] — 🧪 실습 과제 2 — 도서 대여 REST API (Spring Boot + JPA + H2)
