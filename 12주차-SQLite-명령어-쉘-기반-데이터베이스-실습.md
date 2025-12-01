### 테이블 생성 (CREATE)
학과 정보를 저장할`department` 테이블을 생성합니다. 다음 SQL 명령어를 입력하고 Enter를 누르세요.
```
CREATE TABLE department (
    departid INT NOT NULL,
    name VARCHAR(32) NOT NULL,
    numstudent INT NULL,
    PRIMARY KEY (departid)
);
```
* `departid`: 학과 ID (정수, 필수 입력, 기본키)
* `name`: 학과 이름 (문자열, 필수 입력)
* `numstudent`: 학생 수 (정수, 선택 입력)


#### 1. 테이블 생성 확인
다음 명령어를 입력하여 테이블이 정상적으로 생성되었는지 확인합니다.
```
.table
```
결과:`department`가 출력되어야 합니다.

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/f7779833-0fbe-464f-9453-19f32cc73fac" />

#### 2. 데이터 삽입 (INSERT)
생성된 `department` 테이블에 학과 정보를 입력합니다.
* 첫 번째 레코드 삽입:
```
INSERT INTO department VALUES (1, '컴퓨터정보공학과', 40);
```
* 데이터 확인:
```
SELECT * FROM department;
```
* 중복 키 오류 확인 (실습):
이미 존재하는 `departid`인 `1`을 사용하여 다시 입력을 시도해 봅니다.
```
INSERT INTO department VALUES (1, '컴퓨터시스템공학과', 80);
```
* 예상 결과: `Runtime error: UNIQUE constraint failed: department.departid (19)` 오류 메시지가 출력되어야 합니다. (기본키 제약조건 확인)
* 추가 레코드 삽입:
오류를 확인한 후, 정상적인(중복되지 않는) ID로 데이터를 추가 입력합니다.
```
INSERT INTO department VALUES (2, '컴퓨터시스템공학과', 80);
INSERT INTO department VALUES (3, '컴퓨터정보통신공학과', 120);
```
#### 3. 전체 데이터 조회 (SELECT)
입력된 모든 데이터를 조회하여 확인합니다.
```
SELECT * FROM department;
```

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/2492ffd7-6cc0-41d2-9eed-238299b24e36" />

```
결과는
1|컴퓨터정보공학과|40
2|컴퓨터시스템공학과|80
3|컴퓨터정보통신공학과|120
```

#### 4. 데이터베이스 파일 저장 및 불러오기
* 파일로 저장: 현재 메모리에 있는 데이터베이스를 파일로 저장합니다.
```
.save univ
```

* 파일 불러오기: 저장된 데이터베이스 파일을 다시 엽니다.

```
.open univ
```
* 테이블 확인: 불러온 데이터베이스에 테이블이 존재하는지 확인합니다.

```
.tables
```
* 결과: `department`가 출력합니다.
* 데이터 확인: `SELECT * FROM department;`
* 결과:
```
1|컴퓨터정보공학과|40
2|컴퓨터시스템공학과|80
3|컴퓨터정보통신공학과|120
```

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/5bf3c02d-e3c2-4e9a-bf73-d689e60ea69b" />

#### TMI

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/3bde78ca-ac5d-478c-a484-5600747f0067" />

* 처음 .save univ → 성공
* .open univ → 성공
* .tables 및 SELECT * FROM department; → 정상적으로 데이터 확인됩니다.
* 그런 상태에서 다시 .save univ를 시도하면
`Error: database is locked` SQLite가 이미 파일을 열어 쓰기 잠금(lock)을 걸어둔 상태입니다.

###### 결론
```
데이터베이스 파일 저장과 불러오기 과정 자체는 성공했습니다.
이후 .save 시 잠금 오류가 발생한다고 해서 저장/불러오기 과정이 실패한 것은 아닙니다.
즉, 지금까지 하신 작업은 완전히 정상적으로 작동한 상태입니다.
```
## 실습 소감 

이번 실습에서는 SQLite를 사용하여 학과 정보를 저장할 테이블을 생성하고 데이터를 삽입·조회해보았습니다.
 
 `department` 테이블에 학과 정보를 삽입하면서 중복 키 오류를 확인하는 과정을 수행했습니다.

 이미 존재하는 `departid`인 `1`을 사용하여 `INSERT INTO department VALUES (1, '컴퓨터시스템공학과', 80);` 를 시도했을 때,

 `Runtime error: UNIQUE constraint failed: department.departid (19)` 오류 메시지가 출력되는 것을 확인했습니다.

 이 과정을 통해 데이터베이스가 중복된 데이터를 허용하지 않고 최소화한다는 것을 배울 수 있게 되었습니다. 

그리고 메모리 상의 데이터베이스를 파일로 저장하고 다시 불러오는 것을 확인했습니다.

메모리 상의 데이터베이스를 `.save univ`로 파일로 저장하고, `.open univ`로 다시 불러와 `.tables와 SELECT * FROM department;`로 정상적으로 데이터를 확인하였습니다.

 이후 데이터가 제대로 저장되었는지 확인하고자 `.save univ`를 다시 시도했으나, `Error: database is locked`가 발생하여 이를 조사해보았더니 

  SQLite가 이미 파일을 열어 잠금을 걸었기 때문이며, 저장과 불러오기 과정 자체는 성공했다는 것을 알게 되었습니다.

이러한 경험을 통해, 잠금이 걸려도 저장과 불러오기 과정이 정상적으로 이루어진다는 점에서 데이터베이스가 무결성을 유지하며 안전하게 데이터를 관리한다는 특징을 직접 확인할 수 있었습니다.
