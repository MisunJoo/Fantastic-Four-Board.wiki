- 게시판 목록보기

  ```mysql
  SELECT art.article_id, art.title, art.name, 
  art.hit, art.group_id, art.depth_level, art.regdate, cat.category_name
  FROM article art join category cat
  ON art.category_id = cat.category_id
  WHERE art.category_id=:category_id;
  ```



- 글 상세 보기

  ```mysql
  SELECT art.article_id, art.title, art.name, art.hit, art.regdate, 
  con.content, con.image_url
  FROM article art join content con 
  ON art.article_id = con.article_id
  WHERE art.article_id= :article_id;
  
  UPDATE article SET hit = hit+1 
  WHERE article_id=:article_id;
  ```



- 글 작성 하기 (미완성)

  ```mysql
  INSERT INTO article(title, name, regdate, 
                      category_id, group_id, depth_level)
  VALUES (:title, :name, :regdate, :category_id, :group_id, :depth_level);
  
  SELECT article_id FROM article
  WHERE 
  ```



- 글 수정 하기

  ```mysql
  UPDATE article SET title='스프링 재밌다', regdate = now()
  WHERE article_id=:article_id;
  
  UPDATE content SET content=:content, image_url=:image_url
  WHERE article_id=:article_id;
  ```



- 글 삭제하기

  ```mysql
  DELETE FROM article where article_id =:article_id;
  ```



- 댓글 작성하기

  ```mysql
  INSERT into comment (article_id, name, content, group_id, regdate)
  VALUES(:article_id, :name, :content, :group_id, now());
  ```



- 댓글 수정하기

  ```mysql
  UPDATE comment SET content=:content, regdate=now()
  WHERE comment_id=:comment_id;
  ```



- 댓글 상세보기

  ```mysql
  SELECT comment_id,name, content, group_id, regdate
  FROM comment
  WHERE article_id=:article_id;
  ```



- 댓글 삭제하기

  ```mysql
  DELETE FROM comment where comment_id=:comment_id;
  ```



- 회원가입

  ```mysql
  INSERT INTO member (name, password, email, auth_name)
  VALUES (:name, :password, :email, :auth_name);
  ```

- 로그인
  ```mysql
  SELECT m.name, m.email, m.auth_name, a.auth_level, a.category_id 
  FROM member m JOIN auth a
  ON m.auth_name = a.auth_name
  WHERE m.name=:name AND m.password=:password;
  ```

- 회원 정보보기 (관리자가)

  ```mysql
  SELECT m.name, m.email, m.auth_name, a.auth_level, a.category_id
  FROM member m JOIN auth a 
  ON m.auth_name = a.auth_name
  WHERE a.auth_name = :auth_name;
  ```



- 게시판(카테고리) 추가하기

  ```mysql
  INSERT INTO category (category_name)
  VALUES (:category_name)
  ```



- 게시판(카테고리) 삭제하기

  ```mysql
  DELETE FROM category WHERE category_id=:category_id;
  ```
