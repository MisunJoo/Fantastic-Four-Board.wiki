```mysql
CREATE TABLE article_file(
    id INT(10) UNSIGNED NOT NULL AUTO_INCREMENT ,   
    article_id BIGINT NOT NULL,  
    origin_name VARCHAR(255) NOT NULL, -- 원래 이름
    stored_name VARCHAR(255) NOT NULL, -- 저장된 이름(같은 이름의 파일이 안겹치게)
    size BIGINT NOT NULL,
    path VARCHAR(255) NOT NULL,		   -- 저장된 경로(stored_name에 같이 ?)
    PRIMARY KEY(id),
    FOREIGN KEY(article_id) REFERENCES article(id)
);
```