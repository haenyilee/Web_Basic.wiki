# 1. 데이터 수집
# 2. 테이블 제작
- 컬럼명
- 데이터형
- 제약조건
- 테이블 만드는 형식
```
CREATE TABLE table_name
(
    컬럼명 데이터형 [제약조건(NOT NULL | DEFAULT)],
    컬럼명 데이터형 [제약조건(NOT NULL | DEFAULT)],
    컬럼명 데이터형 [제약조건(NOT NULL | DEFAULT)],
    [제약조건(CHECK | FOREIGN | PRIMARY) => 여러 컬럼을 동시 처리 가능],
    [제약조건],
);
```
### 1-1. Daum Movie Table 제작
```
CREATE TABLE daum_movie(
    no NUMBER,
    cno NUMBER,
    title VARCHAR2(200) CONSTRAINT dm_title_nn NOT NULL,
    poster VARCHAR2(300) CONSTRAINT dm_poster_nn NOT NULL,
    regdate VARCHAR2(200),
    genre VARCHAR2(100) CONSTRAINT dm_genre_nn NOT NULL,
    grade VARCHAR2(100) CONSTRAINT dm_grade_nn NOT NULL,
    actor VARCHAR2(100),
    score VARCHAR2(20),
    director VARCHAR2(100) CONSTRAINT dm_director_nn NOT NULL,
    strory CLOB,
    key VARCHAR2(50),
    CONSTRAINT dm_no_pk PRIMARY KEY(no),

);

CREATE TABLE daum_reply(
    no NUMBER,
    cno NUMBER,
    s
    
    
    
    
    
    
    
);
```
# 3. 