# albalog
광주광역시 동구 동명동의 후기 남길 수 있는 알바 사이트

## 실행 방법

DB 접속 정보는 코드에 넣지 않고 환경변수로 받습니다.

```bash
export DB_HOST=<DB 주소>
export DB_USERNAME=<DB 사용자>
export DB_PASSWORD=<DB 비밀번호>
cd albalog && ./mvnw spring-boot:run
```
