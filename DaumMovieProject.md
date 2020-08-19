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
## 1-1. Table 제작
#### daum_movie : 영화 데이터
```
CREATE TABLE daum_movie(
    no NUMBER,
    cateno NUMBER,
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
    CONSTRAINT dm_no_pk PRIMARY KEY(no)
);
```

#### daum_reply : 댓글 데이터
- MSG : 댓글
- ID : 멤버 테이블에서 참조

```
CREATE TABLE daum_reply(
    no NUMBER,
    mno NUMBER,
    id VARCHAR2(20) CONSTRAINT dr_id_nn NOT NULL,
    msg CLOB CONSTRAINT dr_msg_nn NOT NULL,
    regdate DATE DEFAULT SYSDATE,
    CONSTRAINT dr_no_pk PRIMARY KEY(no),
    CONSTRAINT dr_mno_fk FOREIGN KEY(mno)
    REFERENCES daum_movie(no)
);
```


```
CREATE TABLE daum_news(
    
    
    


);
```
# 3. 