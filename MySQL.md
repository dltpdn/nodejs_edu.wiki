### MySQL 다운로드
* http://www.mysql.com
    * 다운로드 > 맨아래 MySql Community Edition  > Community Server

###    DB 및 테이블 생성

* Data Base 생성
```sh    
    show databases;
    create database test;

    show tables;
    use test
```
* 테이블 생성

```sql
    CREATE TABLE board (
        _id     INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
        title TEXT NOT NULL,
        content TEXT ,
        writer VARCHAR(20)
    )

    desc board;
```
* Data 입력
```sql
insert into board(title, content, writer) values ('title1', 'content1', 'aaa');
insert into board(title, content, writer) values ('title2', 'content2', 'aaa');
insert into board(title, content, writer) values ('title3', 'content3', 'bbb');
```

* ORM
    * Sequelize : http://docs.sequelizejs.com/en/v3/
    * 사용법 참조 : https://hyunseob.github.io/2016/03/27/usage-of-sequelize-js/