---

# 📘 SQL 실습 보고서

## 1. 실습 환경

### 1-1. 실습 사이트 접속

교수님 지시에 따라 온라인 SQL 실습 사이트에 접속하여 실습을 진행하였습니다.

* **실습 사이트:** [https://sqltest.net/](https://sqltest.net/)

### 1-2. 데이터베이스 선택

교수님 지시에 따라, 사이트 우측 상단의 데이터베이스 선택 메뉴에서 **MySQL 5.6**을 선택하고 실습을 진행하였습니다.



## 2. 실습 목표

교수님 지시에 따라, 온라인 SQL 실습 사이트를 활용하여 관계형 데이터베이스의 구조(관계 스키마)와 기본 데이터 조작 명령어(DML: INSERT, SELECT, UPDATE, DELETE)를 직접 실행해 보고 SQL 명령어의 실제 동작을 이해하는 것을 목표로 하였습니다.



## 3. 실습 내용

### A. 테이블 구조 확인 및 전체 조회

#### A-1. 구조 확인

| 단계         | SQL 명령어                  | 실행 목적                                          |
| ---------- | ------------------------ | ---------------------------------------------- |
| A-1. 구조 확인 | `DESCRIBE mysql_test_a;` | `mysql_test_a` 테이블의 관계 스키마(속성명, 자료형, 제약조건)를 확인 |


<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/75ac7229-11ef-4c14-a6e8-e28350b57111" />

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/81c03d10-dabf-4f02-995a-fa775ce1a425" />



#### A-2. 전체 조회

| 단계         | SQL 명령어                       | 실행 목적                                       |
| ---------- | ----------------------------- | ------------------------------------------- |
| A-2. 전체 조회 | `SELECT * FROM mysql_test_a;` | 테이블에 저장된 모든 데이터(튜플/레코드)를 조회하여 현재 데이터 상태를 파악 |

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/6fe67f48-fb73-44da-a2cc-a70506951059" />

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/33d73fd7-3745-409a-87dc-1696ddfa2b4b" />

### B. 데이터 조작 실습

#### B-1. 데이터 입력 (INSERT)

| 단계          | SQL 명령어                                                                                                           | 실행 목적                                    |
| ----------- | ----------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| B-1. 데이터 입력 | `INSERT INTO mysql_test_a (id, firstname, lastname, email) VALUES (6, 'YourName', 'Test', 'yourname@email.com');` | 새로운 레코드(튜플)를 추가하고, `SELECT *`로 추가된 결과 확인 |

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/a09cce4b-cc56-4eae-9dec-ec82e22f69d1" />

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/d091fe79-1504-4f30-9f90-691586fc4710" />



#### B-2. 데이터 수정 (UPDATE)

| 단계          | SQL 명령어                                                              | 실행 목적                                           |
| ----------- | -------------------------------------------------------------------- | ----------------------------------------------- |
| B-2. 데이터 수정 | `UPDATE mysql_test_a SET email = 'new_email@test.com' WHERE id = 1;` | id가 1인 레코드의 이메일 주소를 수정하고, `SELECT *`로 수정된 결과 확인 |

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/c5f72f92-4fe8-45cc-a84e-70e569fee75e" />

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/1132ad63-22c1-4d4e-9ef2-d4984321f990" />



#### B-3. 데이터 조회 (SELECT 조건)

| 단계          | SQL 명령어                                                    | 실행 목적                                                |
| ----------- | ---------------------------------------------------------- | ---------------------------------------------------- |
| B-3. 데이터 조회 | `SELECT firstname, email FROM mysql_test_a WHERE id >= 3;` | 특정 조건(id ≥ 3)을 만족하는 데이터의 특정 속성(firstname, email)만 조회 |


<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/d92f7e00-97dd-443c-81ec-dedcf759e42a" />

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/d5ae96da-695d-45f5-a423-f655017cf44d" />



#### B-4. 데이터 삭제 (DELETE)

| 단계          | SQL 명령어                                  | 실행 목적                                       |
| ----------- | ---------------------------------------- | ------------------------------------------- |
| B-4. 데이터 삭제 | `DELETE FROM mysql_test_a WHERE id = 6;` | 자신이 삽입한 레코드를 삭제하고, `SELECT *`로 삭제된 최종 결과 확인 |

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/e540cf93-d54f-4b5d-8a70-1300a57e4b53" />


<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/d3ced579-844b-4e42-90d8-d9df501589af" />



## 4. 개념 정리

### 🔹 관계 스키마 vs 속성

* **관계 스키마(Relation Schema)**
   : 관계의 구조를 정의하며, 정적인 특성을 가짐
   , 관계 이름과 속성 이름이 처음에 결정되면 시간의 흐름과 관계없이 동일한 내용이 계속 유지됨
  * 테이블의 전체 구조를 정의하는 설계도
  * 테이블명, 속성명, 자료형, 제약조건 등을 포함
  * 예: firstname, lastname, email 등

* **속성(Attribute)**: 
  관계에서 각 열을 의미

  * 테이블을 구성하는 개별 필드(컬럼)
  * 실제 데이터가 저장되는 위치

→ 즉, **스키마 = 구조 / 속성 = 구조의 구성요소**



### 🔹 DELETE vs DROP

* **DELETE**

  * 테이블의 데이터(레코드)를 삭제하는 DML 명령어
  * 테이블 구조는 그대로 유지됨
  * 실습에서 `id=6` 레코드를 삭제한 것이 예시

* **DROP**

  * 테이블 자체를 삭제하는 명령어
  * 구조, 데이터, 제약조건 모두 제거됨
  * 복구가 어려움

 **즉 DELETE는 내용만 삭제 / DROP은 테이블 자체 삭제**



