# 믿GO알바

**후기로 믿고 찾는 동네 알바**

광주광역시 동구 동명동을 대상으로 만든 아르바이트 구인·구직 웹 서비스입니다.
사장님은 공고를 등록하고 지원자를 채용하며, 알바생은 이력서를 작성하고 공고에 지원합니다.
채용 이후에는 실시간 채팅으로 근무 일정을 조율하고, 사장님이 단계별 후기를 남길 수 있습니다.

## 실제 화면

| 공고 목록 | 지원자 관리 | 채용 후 채팅 |
| :---: | :---: | :---: |
| <img src="docs/images/job-list.png" width="250" alt="지역별 공고 목록"> | <img src="docs/images/applicants.png" width="250" alt="경력·스킬을 확인하고 채용한 지원자 목록"> | <img src="docs/images/chat.png" width="250" alt="채용 후 대화와 읽음 표시"> |

로컬에서 실행한 실제 화면이며, 계정·공고·지원 내용은 시연용 데이터입니다.
공고 목록에는 `7c7527f`의 별점 수정을 반영했습니다. 급구 표시는 제목에 ‘급구’가 포함된 공고를 분류하는 로컬 보완을 적용했습니다.

## 주요 기능

| 기능 | 구현 내용 |
| --- | --- |
| 회원가입·로그인 | 사장님·알바생 구분, BCrypt 비밀번호 해싱, HTTP 세션 기반 로그인 |
| 공고 등록·조회 | 가게명, 시급, 근무 요일·시간, 지역·주소 등록 및 지역·검색어에 따른 목록 조회 |
| 이력서 관리 | 희망 근무 조건, 자기소개, 경력, 보유 스킬 저장 |
| 지원·채용 관리 | 이력서 또는 간단 지원, 중복 지원 방지, 지원자 이력서 열람, 채용·거절 처리 |
| 실시간 채팅 | 채용 시 지원 건별 채팅방 생성, 메시지 저장·조회, WebSocket 메시지 송수신 |
| 읽음 표시 | 사용자별 마지막 읽은 메시지 저장 및 읽음 이벤트 실시간 전달 |
| 단계별 후기 | 사장님이 채용된 알바생에게 별점·코멘트 작성, 지원 건·후기 단계별 중복 작성 방지 |

후기는 채용 직후(`INITIAL`), 1개월(`MONTH_1`), 3개월(`MONTH_3`)로 구분합니다.
화면에서는 채용 시각을 기준으로 1개월·3개월 후기 작성 버튼을 표시합니다.
별점은 0~5점 사이에서 0.5점 단위로 입력합니다.

## 이용 흐름

```mermaid
flowchart LR
    A[사장님: 공고 등록] --> B[알바생: 이력서 작성·지원]
    B --> C[사장님: 지원자 확인·채용]
    C --> D[지원 건별 채팅방 생성]
    D --> E[실시간 대화·읽음 확인]
    C --> F[사장님: 단계별 후기 작성]
    F --> G[알바생: 받은 후기 확인]
```

## 기술 구성

| 구분 | 기술 |
| --- | --- |
| Backend | Java 17, Spring Boot 4.0.1, Spring MVC |
| Persistence | Spring Data JPA, Hibernate, MySQL |
| Frontend | JSP, CSS, JavaScript ES Modules, Fetch API |
| 실시간 통신 | Spring WebSocket, STOMP, SockJS |
| 인증 | HTTP Session, Spring Security Crypto의 BCrypt |
| 빌드 | Maven Wrapper, WAR 패키징 |

JSP가 화면의 기본 구조를 제공하고 JavaScript 화면 모듈이 REST API로 내용을 갱신합니다.
채팅은 REST로 기존 대화를 불러온 뒤 STOMP로 새 메시지와 읽음 이벤트를 주고받습니다.

## 데이터 구조

총 10개 테이블로 회원, 이력서, 구인 공고, 지원, 채팅, 후기를 관리합니다.

| 테이블 | 역할 |
| --- | --- |
| `users` | 계정, 사장님 여부, 이름·연락처 |
| `job_posts` | 구인 공고와 근무 조건 |
| `resumes` | 이력서와 희망 근무 조건 |
| `resume_experiences` | 이력서별 경력 |
| `resume_skills` | 이력서별 보유 스킬 |
| `applications` | 지원, 이력서 연결, 처리 상태·열람·채용 시각 |
| `chat_rooms` | 채용된 지원 건의 사장님·알바생 채팅방 |
| `chat_messages` | 채팅방별 메시지와 발신자 |
| `chat_room_reads` | 채팅방·사용자별 마지막 읽은 메시지 |
| `reviews` | 지원 건별 후기 단계, 별점, 코멘트 |

## 로컬 실행

### 준비 사항

- JDK 17
- 실행 중인 MySQL 서버와 DB 생성 권한
- 최초 실행 시 Maven 의존성을 내려받을 인터넷 연결

저장소의 Maven Wrapper를 사용하므로 Maven을 별도로 설치하지 않아도 됩니다.

### 1. 저장소 받기

```bash
git clone https://github.com/pongyujin/albalog.git
cd albalog
```

### 2. 데이터베이스 생성

MySQL에서 다음 SQL을 실행합니다.

```sql
CREATE DATABASE IF NOT EXISTS albalog
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

DB 계정에는 `albalog` 데이터베이스에 대한 테이블 생성·변경 및 데이터 읽기·쓰기 권한이 필요합니다.
기본 설정의 `ddl-auto=update`가 엔티티에 맞춰 테이블을 생성·갱신합니다.
데이터베이스 자체는 먼저 만들어야 합니다.

### 3. 접속 정보 설정 및 실행

macOS·Linux 기준입니다. 실제 DB 접속 정보로 값을 바꿔 실행합니다.

```bash
export DB_HOST='localhost'
export DB_USERNAME='your_db_user'
export DB_PASSWORD='your_db_password'

cd albalog
bash mvnw spring-boot:run
```

실행 후 [http://localhost:8080](http://localhost:8080)에 접속합니다.
기본 DB 포트는 `3306`, 데이터베이스 이름은 `albalog`입니다.
DB 접속 정보는 환경변수로 전달하며 저장소에 기록하지 않습니다.

### 4. 주요 흐름 확인

1. 사장님 계정으로 가입해 공고를 등록합니다.
2. 별도의 브라우저 또는 시크릿 창에서 알바생 계정을 만듭니다.
3. 이력서에 경력·스킬을 저장하고 해당 공고에 지원합니다.
4. 사장님 계정의 공고관리에서 지원자를 확인하고 채용합니다.
5. 두 계정에서 채팅을 열어 대화와 읽음 표시를 확인합니다.
6. 사장님이 채용 직후 후기를 남기고 알바생 계정에서 확인합니다.

### WAR 빌드

애플리케이션 디렉터리(`albalog/albalog`)에서 실행합니다.

```bash
bash mvnw -DskipTests package
```

결과물은 `target/albalog-0.0.1-SNAPSHOT.war`입니다. 위 명령은 테스트를 생략한 패키징 명령입니다.

## 주요 API

| 메서드 | 경로 | 기능 |
| --- | --- | --- |
| `POST` | `/api/users/signup`, `/api/users/login`, `/api/users/logout` | 가입·로그인·로그아웃 |
| `GET` | `/api/users/me` | 로그인 사용자 조회 |
| `GET` | `/api/job-posts` | 공개 공고 목록 조회 |
| `POST` | `/api/owner/job-posts` | 사장님 공고 등록 |
| `GET` | `/api/jobs/mine` | 내 공고 조회 |
| `GET`, `PUT` | `/api/resumes/me` | 내 이력서 조회·저장 |
| `POST` | `/api/applications` | 공고 지원 |
| `GET` | `/api/applications/my` | 내 지원 내역 조회 |
| `GET` | `/api/applications/by-job/{jobId}` | 공고별 지원자 조회 |
| `PATCH` | `/api/applications/{id}/status?status=ACCEPTED` | 채용 처리 |
| `GET` | `/api/chat/rooms/by-application/{applicationId}` | 지원 건의 채팅방 조회 |
| `GET` | `/api/chat/rooms/{roomId}/messages` | 메시지 이력 조회 |
| `POST` | `/api/reviews` | 후기 작성 |
| `GET` | `/api/reviews/by-worker/{workerId}` | 알바생이 받은 후기 조회 |

실시간 채팅 연결 지점은 `/ws-chat`입니다. `/app/chat.send`와 `/app/chat.read`로 이벤트를 보내고,
`/topic/chat.room.{roomId}`와 `/topic/chat.read.{roomId}`를 구독합니다.

## 프로젝트 구조

```text
albalog/
├── pom.xml
├── mvnw / mvnw.cmd
└── src/main/
    ├── java/com/albalog/
    │   ├── config/       # WebSocket 설정
    │   ├── controller/   # REST·화면·STOMP 컨트롤러
    │   ├── service/      # 지원·채용·후기·채팅 로직
    │   ├── dao/          # JPA Repository
    │   ├── domain/       # 엔티티와 상태 정의
    │   └── dto/          # 요청·응답 객체
    ├── resources/
    │   ├── application.properties
    │   └── static/       # CSS·JavaScript 화면 모듈
    └── webapp/WEB-INF/views/index.jsp
```
