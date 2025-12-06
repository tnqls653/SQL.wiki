# 온라인 SQL 체험 및 보고서

---

## 1.  테이블 구조 이해 (관계 스키마 및 속성)
* ### A-1 구조 확인
명령어: DESCRIBE mysql_test_a;

<img width="500" height="300" alt="스크린샷 2025-12-06 211308" src="https://github.com/user-attachments/assets/d6cfb045-1fce-438d-a5ee-3c9cb1cfa475" />


<img width="601" height="290" alt="스크린샷 2025-12-06 211415" src="https://github.com/user-attachments/assets/9231894c-7d81-4c59-a43e-be43c3ab04c9" />

* ### A-2 전체 조회
명령어: SELECT * FROM mysql_test_a;

<img width="500" height="300" alt="스크린샷 2025-12-06 211513" src="https://github.com/user-attachments/assets/2bc7df39-bf5f-4ad6-b8c7-7442c2ba1eb8" />

<img width="601" height="290" alt="스크린샷 2025-12-06 211551" src="https://github.com/user-attachments/assets/3aabe86e-6c87-4619-b674-9e7f7a85153c" />

## 2. 데이터 조작 언어 (DML) 실습
* ### B-1  데이터 입력 (INSERT)
실행 명령어: INSERT INTO mysql_test_a (id, firstname, lastname, email) VALUES (6, 'YourName', 'Test', 'yourname@email.com');
SELECT * FROM mysql_test_a;

<img width="500" height="300" alt="스크린샷 2025-12-06 211909" src="https://github.com/user-attachments/assets/05523347-9186-4480-a9ef-d3b380dc26f4" />

<img width="601" height="290" alt="스크린샷 2025-12-06 211930" src="https://github.com/user-attachments/assets/0016e213-f347-4810-9e12-6736a6dfaf12" />

* ### B-2 데이터 수정 (UPDATE)
명령어: UPDATE mysql_test_a SET email = 'new_email@test.com' WHERE id = 1;

<img width="500" height="300" alt="스크린샷 2025-12-06 212657" src="https://github.com/user-attachments/assets/e714bcbe-f761-41d7-aa9c-199eb612c562" />

<img width="601" height="290" alt="스크린샷 2025-12-06 212715" src="https://github.com/user-attachments/assets/aa848db3-6bdc-475e-b622-26e9b0dcc769" />

* ### B-3 데이터 조회 (SELECT 조건)
명령어: SELECT firstname, email FROM mysql_test_a WHERE id >= 3;

<img width="500" height="300" alt="스크린샷 2025-12-06 212823" src="https://github.com/user-attachments/assets/57139faf-b3f8-4ac5-ad92-78e958b12c5c" />

<img width="601" height="290" alt="스크린샷 2025-12-06 212836" src="https://github.com/user-attachments/assets/47e0c18d-5cc3-4e42-838b-ac3b28d737d2" />

* ### B-4 데이터 삭제 (DELETE)
명령어: DELETE FROM mysql_test_a WHERE id = 6;

<img width="500" height="300" alt="스크린샷 2025-12-06 213001" src="https://github.com/user-attachments/assets/be360806-4a18-426f-8e05-b6ecb9b8125d" />

<img width="601" height="290" alt="스크린샷 2025-12-06 213017" src="https://github.com/user-attachments/assets/973e0005-ffe3-49e8-9fef-153e3a3d157b" />

---

## 3. 개념 정리

### 관계 스키마 vs. 속성
* 관계스키마: 테이블의 전체 구조를 정의한 것으로, 테이블 이름과 그 안에 포함된 속성들의 구성을 의미한다.  
* 속성: 관계 스키마를 구성하는 개별 컬럼(열)이며, 각각의 속성은 어떤 형태의 데이터를 저장할지 결정한다.

즉, 관계 스키마는 **테이블의 구조**, 속성은 **그 구조를 이루는 컬럼**이다.

---

### 3-2. DROP vs. DELETE
* DELETE 명령어: 테이블 안의 데이터만 삭제하는 DML 명령어이다. 테이블 구조는 그대로 유지되며, WHERE 절을 이용해 특정 행만 선택적으로 삭제할 수 있다. 또한 필요 시 삭제한 데이터를 복구할 수 있다.

* DROP 명령어: 테이블 자체를 삭제하는 DDL 명령어로, 테이블 구조와 데이터가 모두 제거된다. 한 번 삭제하면 복구가 어렵고, 명령 실행 시 즉시 반영된다.

즉, DELETE는 테이블 안의 데이터를 제거하는 반면, DROP은 테이블 자체를 제거한다고 볼 수 있다.

---

## 4. 결론
이번 실습을 통해 관계형 데이터베이스에서 테이블과 데이터를 다루는 명령어의 차이를 명확히 이해할 수 있었다. 
또한, 관계 스키마와 속성의 개념을 직접 확인함으로써 데이터베이스 구조와 데이터의 관계를 이해할 수 있었다.


