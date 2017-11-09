# MongoDB 집계함수

## count
 - 컬렉션내문서의갯수조회
 - example
  > db.person.count()
  > db.person.find({ name:"neo"}).count()

## distinct
 - 지정된키에대한중복제거
 - 컬렉션과키를반드시지정해야함
 - example
  > db.runCommand({"distinct":"person", "key":"age"})
  > db.phones.distinct('components.number', {components.number':{$lt:5500005}})
  
 ## group
  - 지정된키에대한그룹핑
  - sort/limit등을사용하기어려움
  - reduce명령을직접지정가능
  - example
   > db.person.group({key:{age:1}, initial: {count:0}, $reduce: "function(obj, prev){prev.count++;}"})
     [{"age":21, "count":2}]
   > db.access.group({
     "key":{ "path":1 }, // grouping key 
     "initial": {"count":0}, // count value initializing
     "reduce": function(curr, result) {result.count++;}
   });
 

# MongoDB Aggregation Framework 집계프레임워크
## 특징
- 콜렉션내의문서들을변환하고결합
- 맴리듀스명령어사용보다쉬움
- 내부적으로는 MapReduce를 사용하지만, 맵리듀스 명령어 사용보다 쉬움
- 빠른 성능 보장
- 기본적으로 여과, 선출, 묶음, 정렬, 제한, 건너뛰기 등과 같은 몇 개의 구성 요소를 통해서 문서의 흐름을 처리하는 파이프라인 만들 수 있음
- 모든 결과는 클라이언트로 반환되어야 함(콜렉션 기록 불가)

## 주요개념 - Pipelines
 - Unix의 pipe와 동일
 - MongoDB pipeline은 document를 stream화
 - pipeline operators는 document의 stream을 처리
 - map-reducing과 같은 원리
## 주요개념 - Expressions
 - input document를 수행한 계산값을 기반으로 output document를 생성
 - $addToSet, $first, $last, $max, $min, $avg, $push, $sum 등 지원
## SQL <> MongoDB Mapping
 - WHERE <> $match, GROUP BY <> $group, HAVING <> $match,
   SELECT <> $preject, ORDER BY <> $sort, LIMIT <> $limit,
   SUM() <> $sum, COUNT() <> $sum
## Example
 > db.articles.aggreagte({"$preject":{author":1}}, {"$group":{"_id":"$author", "count":{$sum":1}}}, {"sort":{"count":-1}}, {"$limit":5});

# MongoDB 데이터 백업/복구 종류
## MongoDump, MongoRestore
 - 가장 흔하게 사용하는 백업 방법
 - MongoDB내의 데이터를 컬렉션, 데이터베이스, 전체 데이터 단위로 백업 가능
 - 백업된 데이터는 *BSON*형태로 저장되어 문자열 형태로 저장된 데이터보다 더 빠르게 백업, 복구 가능
 - mongorestore 명령어를 통해 복구 가능
## MongoExport, MongoImport
 - 백업시 json, csv, TSV 형태로 백업 가능
 - BSON 형태보다 속도면에서 느릴 수 밖에 없음
 - 데이터 마이그레이션 할 때 외부 툴의 도움 받기 가능
## Primary, Secondaty & Replica
## SnapShot 백업

