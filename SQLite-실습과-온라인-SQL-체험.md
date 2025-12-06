# 과제 1

<img width="585" height="411" alt="image" src="https://github.com/user-attachments/assets/dcee05fe-f293-4bd3-9c44-ac9b1a276a04" />

실습 소감 : 1학기 때 데이터를 다루는 수업에서 Rstudio를 사용했었는데, DBMS인 SQL과 데이터를 다룬다는 점에서 매우 유사한 관계에 있다는 점을 느꼈다.
그리고 데이터베이스를 공부하면서 SQl이 무엇인지 잘 와 닿지 않았었는데, 이번 실습을 통해 대략적인 sql을 알게 되어 유익한 실습인 것 같다.

데이터 베이스 기본 동작 원리 

1. 서로 관계있는 데이터들을 table로 정의하고, 데이터베이스를 만든다. (table 속 데이터들은 Key로 연결되어있음.)
2. 만들어진 데이터베이스를 파일로 저장하고, 필요할 때 불러와 응용한다.

# 과제 2


<img width="983" height="594" alt="image" src="https://github.com/user-attachments/assets/6754cfac-326c-4faf-8fe2-12695cd4839b" />

위 사진은 실습환경

<!--StartFragment-->
단계 | SQL 명령어 | 실행 목적
-- | -- | --
A-1. 구조 확인 | DESCRIBE mysql_test_a; | mysql_test_a 테이블의 **관계 스키마(속성 이름 및 자료형)**를 확인하고 캡처합니다.
<!--EndFragment-->

<img width="892" height="478" alt="image" src="https://github.com/user-attachments/assets/3af8b7ef-00fa-49c4-834b-343ba891c719" />


<!--StartFragment-->
단계 | SQL 명령어 | 실행 목적
-- | -- | --
A-2. 전체 조회 | SELECT * FROM mysql_test_a; | 테이블에 저장된 **모든 데이터(튜플/레코드)**를 조회하여 현재 데이터 상태를 파악합니다.
<!--EndFragment-->

<img width="881" height="435" alt="image" src="https://github.com/user-attachments/assets/f2b378e9-46e4-4d35-9526-116394eab4a1" />

<!--StartFragment-->
단계 | SQL 명령어 | 실행 목적 및 보고서 내용
-- | -- | --
B-1. 데이터 입력 (INSERT) | INSERT INTO mysql_test_a (id, firstname, lastname, email) VALUES (6, 'YourName', 'Test', 'yourname@email.com'); | 새로운 레코드(튜플)를 추가하고, SELECT *로 추가된 결과를 캡처합니다.
<!--EndFragment-->

<img width="1912" height="1023" alt="스크린샷 2025-12-06 214646" src="https://github.com/user-attachments/assets/10997261-4db7-4d44-9c71-674f4af22a91" />


<!--StartFragment-->
B-2. 데이터 수정 (UPDATE) | UPDATE mysql_test_a SET email = 'new_email@test.com' WHERE id = 1; | id가 1인 레코드의 이메일 주소를 수정하고, SELECT *로 수정된 결과를 캡처합니다.
-- | -- | --
<!--EndFragment-->

<img width="875" height="410" alt="image" src="https://github.com/user-attachments/assets/07362660-ccf8-48dd-9dce-242ce34e0ddb" />

<!--StartFragment-->
B-3. 데이터 조회 (SELECT 조건) | SELECT firstname, email FROM mysql_test_a WHERE id >= 3; | 특정 조건(id가 3 이상)을 만족하는 데이터의 특정 속성(firstname, email)만 조회한 결과를 캡처합니다.
-- | -- | --
<!--EndFragment-->

<img width="895" height="443" alt="image" src="https://github.com/user-attachments/assets/25c8003b-fecf-4b04-baad-c82242c7b0ec" />


<!--StartFragment-->
B-4. 데이터 삭제 (DELETE) | DELETE FROM mysql_test_a WHERE id = 6; | 자신이 삽입한 레코드를 삭제하고, SELECT *로 삭제된 최종 결과를 캡처합니다.
-- | -- | --
<!--EndFragment-->

<img width="863" height="424" alt="image" src="https://github.com/user-attachments/assets/7a121553-765e-4d20-9d7d-bb7b975c76ab" />



관계 스키마 vs 속성

관계 스키마 : 데이터베이스에서 테이블의 구조를 정의한 것. 테이블 이름과 안에 포함된 속성들의 집합으로 표현됨. ex) 학생(학번 이름 학과) 여기서 학생은 관계 스키마.
속성 : 관계 스키마 안에 포한된 개별 컬럼. 각 속성은 특정 값의 범위를 가짐. ex) 학번,이름,학과 등

DROP VS DELETE

DELETE : DML 명령어. 테이블 내의 데이터를 삭제함. 테이블 구조는 유지됨.
DROP : DDL의 명령어. 테이블이 더 이상 존재하지 않음. DROPTABLE학생 -> 학생 테이블 자체가 삭제됨.

- DELETE: 데이터만 삭제, 테이블은 남음.
- DROP: 테이블 자체를 삭제, 데이터와 구조 모두 사라짐.
