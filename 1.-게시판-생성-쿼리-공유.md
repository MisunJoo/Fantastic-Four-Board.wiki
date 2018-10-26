# CREATE Fantastic Four board

## create database

```mysql
create database ffboard;
use ffboard;
```

## create table

- 게시판 카테고리

```mysql
CREATE TABLE category (
	id INT(10) UNSIGNED NOT NULL AUTO_INCREMENT ,   
	name VARCHAR(255) NOT NULL,           			-- 카테고리 이름
	PRIMARY KEY(id));
```



- 권한

```mysql
CREATE TABLE permission (
    name VARCHAR(50) NOT NULL,		-- 권한명
    category_id INT(10) UNSIGNED,   -- 카테고리 식별자 
    PRIMARY KEY(name),
    FOREIGN KEY(category_id) REFERENCES category (category_id)
);
```



- 권한매핑

```mysql
CREATE TABLE memberpermission (
	permissionName VARCHAR(50),
    memberId BIGINT
    PRIMARY KEY (permissionName),
    FOREIGN KEY(memberId) REFRENCES
);
```



- 회원 테이블(member)

```mysql
CREATE TABLE member (
	id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
	name VARCHAR(20) UNIQUE KEY,
	password VARCHAR(20),
	email VARCHAR(50),
	perm_name VARCHAR(50) DEFAULT "일반회원",	-- 권한명
    FOREIGN KEY(perm_name) REFERENCES permission (name),
	PRIMARY KEY(id));
```

- 아티클

```mysql
CREATE TABLE article (
	id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
	title VARCHAR(255) NOT NULL,		-- 제목
    hit INT(10) DEFAULT 0,				-- 조회수
    name VARCHAR(20) NOT NULL,			-- 작성자
    group_id BIGINT DEFAULT 0, 			-- 답글 그룹
    depth_level INT(5),					-- 들여쓰기
    -- group_seq INT(5),					-- 답글간의 순서
    regdate DATE,						-- 등록날짜
    upddate DATE,						-- 수정날짜
    ip VARCHAR(20),						-- ip주소
    category_id INT(10) UNSIGNED NOT NULL, 
    PRIMARY KEY(id),
    FOREIGN KEY(category_id) REFERENCES category (id)
	);
```

- 댓글

```mysql
CREATE TABLE comment (
	id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
	article_id BIGINT UNSIGNED NOT NULL,	-- 댓글이 달린 게시글의 id
	name VARCHAR(20) not null,				-- 작성자 
	content VARCHAR(255),					-- 내용
	group_id BIGINT NOT NULL,				-- 대댓글 그룹
    group_depth INT(5),						-- 들여쓰기
    -- group_seq INT(5),						-- 답글간의 순서
	regdate DATE,							-- 등록날짜
    upddate DATE,							-- 수정날짜
    ip VARCHAR(20),							-- ip 주소
	PRIMARY KEY(id),
	FOREIGN KEY(article_id) REFERENCES article (id));
```

- 페이지

```mysql
/*
페이징 처리를 위한 테이블 생성 쿼리(전체 게시글의 수)
*/
CREATE TABLE page (					
	category_id INT(10) UNSIGNED,
	count INT(10), 				
    PRIMARY KEY(category_id),
	FOREIGN KEY(category_id) REFERENCES category (id));
```

- 내용

```mysql
CREATE TABLE content (
	article_id BIGINT UNSIGNED,
	content LONGTEXT,
    PRIMARY KEY(article_id),
	FOREIGN KEY(article_id) REFERENCES article (id));
```

- 파일 전용

```mysql
CREATE TABLE file (
	name VARCHAR(50) NOT NULL,
    size BIGINT,
    PRIMARY KEY(name)
)
```

- 테이블 삭제

```mysql
drop table article;
drop table permmision;
drop table category;
drop table comment;
drop table content;
drop table member;
drop table page;
commit;
```