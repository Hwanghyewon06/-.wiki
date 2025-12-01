---

# 📘 SQL 실습 보고서 (GitHub Wiki용)

## 1. 실습 환경

### 1-1. 실습 사이트 접속

교수님 지시에 따라 온라인 SQL 실습 사이트에 접속하여 실습을 진행하였다.

* 실습 사이트: [https://sqltest.net/](https://sqltest.net/)

### 1-2. 데이터베이스 선택

교수님 지시에 따라, 사이트 상단의 데이터베이스 선택 메뉴에서 **MySQL 5.6**을 선택하고 실습을 수행하였다.

---

## 2. 실습 목표

본 실습의 목적은 다음과 같다.

* 관계형 데이터베이스의 기본 구조와 개념 이해
* 스키마, 속성, 레코드의 역할 파악
* SELECT, INSERT, UPDATE, DELETE 등 기본 DML 명령어 실행
* SQL 명령어의 수행 결과를 직접 확인하여 데이터 처리 절차를 이해

---

## 3. 실습 내용

### A. 테이블 구조 확인 및 전체 조회

#### A-1. 테이블 구조 확인

| 단계         | SQL 명령어                  | 실행 목적                                           |
| ---------- | ------------------------ | ----------------------------------------------- |
| A-1. 구조 확인 | `DESCRIBE mysql_test_a;` | mysql_test_a 테이블의 **관계 스키마(속성명, 자료형, 제약조건)** 확인 |

![DESCRIBE 실행 결과](https://github.com/user-attachments/assets/81c03d10-dabf-4f02-995a-fa775ce1a425)



#### A-2. 전체 조회

| 단계         | SQL 명령어                       | 실행 목적                          |
| ---------- | ----------------------------- | ------------------------------ |
| A-2. 전체 조회 | `SELECT * FROM mysql_test_a;` | 테이블에 저장된 **모든 데이터(튜플/레코드)** 확인 |

![SELECT \* 실행 결과](https://github.com/user-attachments/assets/33d73fd7-3745-409a-87dc-1696ddfa2b4b)

---

### B. 데이터 조작 실습 (DML)

#### B-1. 데이터 입력 (INSERT)

| 단계          | SQL 명령어                                                                                                           | 실행 목적                                  |
| ----------- | ----------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| B-1. 데이터 입력 | `INSERT INTO mysql_test_a (id, firstname, lastname, email) VALUES (6, 'YourName', 'Test', 'yourname@email.com');` | 새로운 레코드(튜플) 추가, **SELECT *로 추가 결과 확인** |

![INSERT 후 SELECT 결과](https://github.com/user-attachments/assets/d091fe79-1504-4f30-9f90-691586fc4710)

#### B-2. 데이터 수정 (UPDATE)

| 단계          | SQL 명령어                                                              | 실행 목적                                         |
| ----------- | -------------------------------------------------------------------- | --------------------------------------------- |
| B-2. 데이터 수정 | `UPDATE mysql_test_a SET email = 'new_email@test.com' WHERE id = 1;` | id가 1인 레코드의 이메일 주소 수정, **SELECT *로 수정 결과 확인** |

![UPDATE 후 SELECT 결과](https://github.com/user-attachments/assets/1132ad63-22c1-4d4e-9ef2-d4984321f990)

#### B-3. 조건 조회 (SELECT)

| 단계         | SQL 명령어                                                    | 실행 목적                                              |
| ---------- | ---------------------------------------------------------- | -------------------------------------------------- |
| B-3. 조건 조회 | `SELECT firstname, email FROM mysql_test_a WHERE id >= 3;` | 조건(id ≥ 3)에 맞는 데이터의 **특정 속성(firstname, email)** 조회 |

![조건 조회 결과](https://github.com/user-attachments/assets/d5ae96da-695d-45f5-a423-f655017cf44d)

#### B-4. 데이터 삭제 (DELETE)

| 단계          | SQL 명령어                                  | 실행 목적                                       |
| ----------- | ---------------------------------------- | ------------------------------------------- |
| B-4. 데이터 삭제 | `DELETE FROM mysql_test_a WHERE id = 6;` | 삽입한 레코드 삭제, **SELECT *로 삭제 후 최종 데이터 상태 확인** |

![DELETE 후 SELECT 결과](https://github.com/user-attachments/assets/d3ced579-844b-4e42-90d8-d9df501589af)

---

## 4. 개념 정리

### 🔹 관계 스키마 (Relation Schema)

* 테이블의 전체 구조를 정의하는 설계도
* 테이블명, 속성명, 자료형, 제약조건 포함
* 예: firstname, lastname, email 등

### 🔹 속성 (Attribute)

* 테이블을 구성하는 개별 열(column)
* 실제 데이터가 저장되는 위치

**→ 스키마 = 전체 구조 / 속성 = 구조의 구성요소**

---

### 🔹 DELETE vs DROP

#### DELETE

* 테이블의 데이터(레코드)만 삭제
* 테이블 구조는 유지
* 예: `DELETE FROM mysql_test_a WHERE id=6;`

#### DROP

* 테이블 자체를 삭제
* 구조, 데이터, 제약조건 모두 제거
* 복구 어려움

**→ DELETE는 내용 삭제 / DROP은 테이블 자체 삭제**

---

이제 이 보고서는 **이미지 그대로 포함**, **GitHub Wiki용 마크다운**, **교수님 지시 스타일**로 완전히 맞춰졌습니다.

---

원하면 내가 **이 보고서를 GitHub Wiki에 바로 붙여넣기 가능한 완전 마크다운 파일(.md) 형태**로 만들어서 전달할 수도 있습니다.

혹시 그렇게 해드릴까요?