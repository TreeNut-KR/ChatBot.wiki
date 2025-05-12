# ChatBot 프로젝트 Flyway 적용 문서

## 1. 목적

- 데이터베이스 스키마 버전 관리를 위해 [Flyway](https://flywaydb.org/)를 도입하여,  
  모든 개발자와 서버 환경에서 **동일한 DB 구조를 자동으로 유지**할 수 있도록 한다.

---

## 2. 구조 및 적용 방식

### 2.1. 폴더 및 파일 구조

```
ChatBot/
├─ docker-compose.yml
├─ .env
├─ mysql/
│  ├─ Dockerfile
│  ├─ init.sql
│  └─ migrations/
│      ├─ V1.1.0__init.sql
│      ├─ V1.1.1__userid_column_type.sql
│      └─ ... (추가 마이그레이션)
```

---

### 2.2. `docker-compose.yml` 설정

- **flyway** 서비스가 별도로 존재하며,  
  MySQL 컨테이너가 정상 기동(healthcheck)된 후 마이그레이션을 수행한다.
- Flyway는 마이그레이션 SQL 파일을 `/flyway/sql`에 마운트하여 실행한다.

```yaml
flyway:
  image: flyway/flyway:7.15.0
  depends_on:
    mysql:
      condition: service_healthy
  volumes:
    - ./mysql/migrations:/flyway/sql
  command: [
    "-url=jdbc:mysql://mysql:3306/${MYSQL_DATABASE}",
    "-user=root",
    "-password=${MYSQL_ROOT_PASSWORD}",
    "-baselineOnMigrate=true",
    "migrate"
  ]
  environment:
    TZ: Asia/Seoul
```

---

### 2.3. 환경 변수 관리

- `./` 경로의 `.env` 파일에서 DB 접속 정보와 관리자 계정 정보를 관리한다.

```env
MYSQL_DATABASE=직접 입력
MYSQL_ROOT_USER=직접 입력
MYSQL_ROOT_PASSWORD=직접 입력
```

---

### 2.4. 마이그레이션 파일 작성 규칙

- 파일명은 `V{버전}__{설명}.sql`형식으로 작성한다.
  - 예: `V1.1.0__init.sql`, `V1.1.1__userid_column_type.sql` {설명}부분을 작성하기 어렵거나 길면 init으로 해도 문제 없이 동작한다. 허나 init으로 작성한 경우, 코드 내부에 주석은 제대로 구성해야 한다.

    ![image](https://github.com/user-attachments/assets/af3ad6e5-da3d-4717-8c92-f1c2baf9dd39)

- **이미 적용된 파일은 절대 수정하지 않고, 변경사항이 생기면 새 버전 파일을 추가**한다.
- Flyway는 `flyway_schema_history` 테이블을 통해 적용 이력을 관리하며,  
  아직 적용되지 않은 파일만 자동으로 순서대로 실행한다.

---

### 2.5. 기존 DB와의 연동

- 기존에 직접 SQL로 생성한 DB가 있다면,  
  최초 적용 시 `-baselineOnMigrate=true` 옵션을 사용하여  
  **현재 DB 상태를 베이스라인(최초 버전)으로 간주**한다.
- 이후 추가되는 마이그레이션만 실제로 실행된다.

---

### 2.6. 마이그레이션 실패 시 처리

- 실패한 마이그레이션 버전은 `flyway_schema_history` 테이블에서 해당 row를 삭제하고,
- DB에서 생성된 테이블/컬럼 등도 직접 삭제한 뒤,
- 마이그레이션 파일을 수정(또는 에러 원인 제거) 후 다시 migrate를 실행한다.

---

### 2.7. 신규 서버 환경 적용

- 신규 환경에서 코드를 내려받고 `docker-compose up`만 실행하면,
- Flyway가 아직 적용되지 않은 모든 마이그레이션을 자동으로 순서대로 실행하여  
  **DB 구조를 최신 상태로 맞춘다**.

---

## 3. 주요 적용 예시 (`V1.1.1__init.sql`)

### 3.1. userid 컬럼 타입 및 NOT NULL 일괄 적용

```sql
-- users 테이블의 userid 컬럼 타입 변경
ALTER TABLE users
MODIFY COLUMN userid VARCHAR(50) NOT NULL UNIQUE;

-- chatroom 테이블의 외래키 제약조건 삭제
ALTER TABLE chatroom DROP FOREIGN KEY chatroom_ibfk_1;

-- chatroom 테이블의 userid 컬럼 타입 변경
ALTER TABLE chatroom MODIFY COLUMN userid VARCHAR(50) NOT NULL;

-- chatroom 테이블의 외래키 제약조건 다시 추가
ALTER TABLE chatroom
    ADD CONSTRAINT chatroom_ibfk_1 FOREIGN KEY (userid) REFERENCES users(userid) ON DELETE CASCADE;

-- officeroom 테이블의 외래키 제약조건 삭제
ALTER TABLE officeroom DROP FOREIGN KEY officeroom_ibfk_1;

-- officeroom 테이블의 userid 컬럼 타입 변경
ALTER TABLE officeroom MODIFY COLUMN userid VARCHAR(50) NOT NULL;

-- officeroom 테이블의 외래키 제약조건 다시 추가
ALTER TABLE officeroom
    ADD CONSTRAINT officeroom_ibfk_1 FOREIGN KEY (userid) REFERENCES users(userid) ON DELETE CASCADE;
```

---

## 4. 참고 및 주의사항

- **DDL(테이블/컬럼 생성, 변경) 작업은 반드시 마이그레이션 파일로만 관리**한다.
- 운영 DB에 직접 쿼리를 실행하지 않는다.
- 마이그레이션 파일 작성 시,  
  외래키 제약조건 등으로 인해 컬럼 변경이 막힐 수 있으니  
  반드시 FK를 잠시 삭제 후 다시 추가하는 절차를 따른다.
- Flyway Community Edition : `Flyway 8.0.0-beta1` 이상은 MySQL 5.7을 지원하지 않으므로  
  7.15.0 버전을 사용한다. [참고](https://stackoverflow.com/questions/70438180/what-is-the-last-version-of-flyway-community-edition-that-supported-mysql-5-7)

---

## 5. FAQ

**Q. 마이그레이션 파일이 여러 개 있을 때, 새 개발자가 오면 어떻게 적용되나요?**  
A. Flyway가 아직 적용되지 않은 모든 파일을 자동으로 순서대로 실행합니다.

**Q. 마이그레이션 실패 시 롤백은 어떻게 하나요?**  
A. flyway_schema_history에서 해당 버전을 삭제하고,  
   DB에서 생성된 객체도 직접 삭제 후 다시 migrate를 실행합니다.

```bash
# 마이그레이션 실패로 인한 flyway_schema_history의 테이블 조회
# 문제가 되는 버전(예시 V1.1.1)이 적용이 되었는지 확인
SELECT * FROM flyway_schema_history;
```

| installed\_rank | version | description             | type     | script                  | checksum   | installed\_by | installed\_on       | execution\_time | success |
| --------------- | ------- | ----------------------- | -------- | ----------------------- | ---------- | ------------- | ------------------- | --------------- | ------- |
| 1               | 1       | `<< Flyway Baseline >>` | BASELINE | `<< Flyway Baseline >>` | NULL       | root          | 2025-05-12 18:20:42 | 0               | 1       |
| 2               | 1.1.0   | init                    | SQL      | V1.1.0\_\_init.sql      | -714523800 | root          | 2025-05-12 18:40:24 | 84              | 1       |
| 3               | 1.1.1   | init                    | SQL      | V1.1.1\_\_init.sql      | 1456308614 | root          | 2025-05-12 19:20:01 | 441             | 1       |

```bash
# 문제가 있는 버전(예시 V1.1.1)에 해당하는 마이그레이션 기록이 존재 시, 삭제 
DELETE FROM flyway_schema_history WHERE version = '1.1.1';
# 만약 적용한 마이그레이션 기록이 없다면 삭제 없이, 작성한 .sql파일을 수정 후 도커 재빌드
```
> ⚠️ **주의:** 마이그레이션 기록이 존재한다면
> `DELETE`만으로는 충분하지 않으며,
> 해당 마이그레이션으로 생성된 테이블, 컬럼, 인덱스, FK 등도 **직접 수동으로 삭제**
> 이후 이전 버전까지 맞춰 놓은 뒤, **재시도**해야 합니다.

**Q. 기존 DB와 마이그레이션 파일이 다르면?**  
A. 반드시 DB 구조와 마이그레이션 파일이 일치하도록 맞춘 후 baseline 처리하세요.

---

## 6. 참고 링크

- [Flyway 공식 문서](https://flywaydb.org/documentation/)
- [MySQL 공식 문서](https://dev.mysql.com/doc/)
