* 실습 사이트: https://sqltest.net/
* 환경 설정: 사이트에 접속하여 우측 상단의 데이터베이스를 MySQL로 선택해야 하므로 MySQL 5.6을 선택하였습니다.

단계 | SQL 명령어 | 실행 목적
-- | -- | --
A-1. 구조 확인 | ``` DESCRIBE mysql_test_a; ``` | mysql_test_a 테이블의 **관계 스키마(속성 이름 및 자료형)**를 확인하고 캡처합니다.


<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/75ac7229-11ef-4c14-a6e8-e28350b57111" />


<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/81c03d10-dabf-4f02-995a-fa775ce1a425" />


단계 | SQL 명령어 | 실행 목적
-- | -- | --
A-2. 전체 조회 | ``` SELECT * FROM mysql_test_a; ``` | 테이블에 저장된 **모든 데이터(튜플/레코드)**를 조회하여 현재 데이터 상태를 파악합니다.

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/6fe67f48-fb73-44da-a2cc-a70506951059" />

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/33d73fd7-3745-409a-87dc-1696ddfa2b4b" />


단계 | SQL 명령어 | 실행 목적 및 보고서 내용
-- | -- | --
B-1. 데이터 입력 (INSERT) | ``` INSERT INTO mysql_test_a (id, firstname, lastname, email) VALUES (6, 'YourName', 'Test', 'yourname@email.com'); ```| 새로운 레코드(튜플)를 추가하고, SELECT *로 추가된 결과를 캡처합니다.


<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/a09cce4b-cc56-4eae-9dec-ec82e22f69d1" />

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/d091fe79-1504-4f30-9f90-691586fc4710" />



단계 | SQL 명령어 | 실행 목적 및 보고서 내용
-- | -- | --
B-2. 데이터 수정 (UPDATE) | ``` UPDATE mysql_test_a SET email = 'new_email@test.com' WHERE id = 1; ``` | id가 1인 레코드의 이메일 주소를 수정하고, SELECT *로 수정된 결과를 캡처합니다.

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/c5f72f92-4fe8-45cc-a84e-70e569fee75e" />

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/1132ad63-22c1-4d4e-9ef2-d4984321f990" />

단계 | SQL 명령어 | 실행 목적 및 보고서 내용
-- | -- | --
B-3. 데이터 조회 (SELECT 조건) | ``` SELECT firstname, email FROM mysql_test_a WHERE id >= 3;```  | 특정 조건(id가 3 이상)을 만족하는 데이터의 특정 속성(firstname, email)만 조회한 결과를 캡처합니다.

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/d92f7e00-97dd-443c-81ec-dedcf759e42a" />

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/d5ae96da-695d-45f5-a423-f655017cf44d" />

단계 | SQL 명령어 | 실행 목적 및 보고서 내용
-- | -- | --
B-4. 데이터 삭제 (DELETE) | ``` DELETE FROM mysql_test_a WHERE id = 6; ```| 자신이 삽입한 레코드를 삭제하고, SELECT *로 삭제된 최종 결과를 캡처합니다.


<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/e540cf93-d54f-4b5d-8a70-1300a57e4b53" />


<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/d3ced579-844b-4e42-90d8-d9df501589af" />
