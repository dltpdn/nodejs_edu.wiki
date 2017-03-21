## MongoDB 
### Download
* https://www.mongodb.com/download-center?jmp=nav#community

### 초기화 및 생성

```sh
mkdir c:\mongo\db   
c:\mongodb\bin>mongod --storageEngine=mmapv1 --dbpath c:\mongodb\db
c:\mongodb\bin>mongo
>use admin
>db.shutdownServer()
>exit
```

```sh
>show dbs
>db.stats();
```

### collection 생성 및 save
```sh
>use test
>db

> db.createCollection('board');
{ "ok" : 1 }

> db.board.save({_id:1, title:'title1', content:'content1', writer:'aaa'});
WriteResult({ "nInserted" : 1 })

> db.board.insert({_id:2, title:'title2', content:'content2', writer:'bbb'});
WriteResult({ "nInserted" : 1 })

> db.board.insert({_id:3, title:'title3db', content:'content3', writer:'bbb'});
WriteResult({ "nInserted" : 1 })

> db.board.insert({_id:4, title:'title4', content:'content4', writer:'aaa'});
WriteResult({ "nInserted" : 1 })

> db.board.find();
{ "_id" : ObjectId("56e97f93a25261128344f571"), "id" : 1, "title" : "title1", "c
ontent" : "content1", "writer" : "aaa" }
{ "_id" : ObjectId("56e97fbca25261128344f572"), "id" : 2, "title" : "title2", "c
ontent" : "content2", "writer" : "bbb" }
{ "_id" : ObjectId("56e97fd3a25261128344f573"), "id" : 3, "title" : "title3", "c
ontent" : "content3", "writer" : "bbb" }
{ "_id" : ObjectId("56e97feba25261128344f574"), "id" : 4, "title" : "title4", "c
ontent" : "content4", "writer" : "aaa" }

> db.update({id:2}, {$set: {writer:'zzz'}});

> db.board.remove({id:4});
WriteResult({ "nRemoved" : 1 })

> db.board.find({writer:'aaa'});
{ "_id" : ObjectId("56e97f93a25261128344f571"), "id" : 1, "title" : "title1", "c
ontent" : "content1", "writer" : "aaa" }
>
```
