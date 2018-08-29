# Welcome to the start-spring-data-mongo wiki!

## 1. Start to mongo
* 넥샵 MSA 프로젝트 어벤져스팀에서 디바이스 관리 서비스 개발
* 초반 Maria DB 기반 개발 시작
  - spring-boot, spring-data-jpa
  - test : h2
* Kris 제안 
  - 왜 몽고 안쓰는거야? 제안
  - #새벽2시, #불면증?, #카카오톡, #영어, #RDB vs Mongo

## 2. Mongo로 전환하기
#### 현재 상태 (프로젝트 시작하고 3주 지난 시점)
* spring-data-jpa를 사용해서 개발 및 테스트 환경(unit test) 구축
* Maria DB 환경 구축
* 디바이스 등록 기능 개발
* CI/CD 구축

#### 어벤져스팀 상황 
* content-service, schedule-service보다 1달 늦게 투입
* 기능 개발을 할 수 있도록 빨리 개발환경 구축을 완료하고, 다른 서비스에서 연계준비 해야하는 상황
* Mongo DB 사용경험 없음. 러닝커브 존재
* 기능 개발을 진행해야 했기 때문에, DB 전환은 사실 부담이었음. 다시 개발환경, 운영환경 구축 부담
  - Kris가 개발자들끼리 결정해라. 너희 팀의 결정 존중한다했다
  - 디바이스 관리는 RDB로 진행 / 로그 수집은 별도 마이크로서비스 생성, 그때 Mongo 사용하자 결정
  - 근데 왜 2시에 카톡하니?
  - 근데 왜 탁구칠때마다 몽고 안쓰냐고 물어보니?
  - 왜 그레이스한테 너희 팀 몽고 안쓰기로 했냐고 물어보니? 나도 말은 못하지만 다 들려...
  - 이럴거면 그냥 전환하라고 하지.

#### 다시보자 Mongo vs Maria
* 개발시점: Mongo 3.2.10 버전 (트랜잭션 관리 미지원, Mongo v4.0부터 support)
![mongo vs maria](https://github.com/gregor77/start-spring-data-mongo/blob/master/assets/mongo-vs-mysql.png)

#### Why Mongo?
* [참조 When to Use MongoDB Rather than MySQL (or Other RDBMS): The Billing Example](https://dzone.com/articles/when-use-mongodb-rather-mysql)

> 디바이스 로그 수집하여 현재 상태 판단, 동시에 2000천대 요청 처리 가능해야한다
* High write load !
* 2000천대 기준 ? SaaS 서비스 수행시 현재 운영중인 서비스 기준 예상되는 장치 갯수

> 넥샵 MSA는 SaaS 운영 고려, 쉽게 HA 구성가능해야 한다
* Mongo는 쉽게 replicaSet구성이 가능하고 장애발생한 node 복구가 쉽다

> SaaS 서비스 운영시 Big Data 가능성이 크다. 쉽게 Scale out 가능해야 한다
* Mongo는 shardig, scale out 쉽다
* MySQL table performance will degrade when crossing the 5-10GB per table

> Data Model 관점으로 resource 관리 가능
* 서버단 어플리케이션 복잡도 낮춰준다. 
* 기존 repository 역할이 store level로 역할 축소
* **물론 이를 위해서는 제대로된 스키마 디자인 필요**

#### Are U ready?
* spring-data-mongo
* embedded mongo
* [mongo db atlas](https://www.mongodb.com/cloud/atlas) : 무료 tier 사용가능
* [mongo docs is best](https://docs.mongodb.com/manual/core/document/)
* nosql bootster for mongo >>>>>> mongo compas

#### Hello spring-data-mongo
> 가장 러닝커브 적고, 최소한의 변경으로 빠르게 전환이 가능해야 한다 -> 많은 user story가 우릴 기다려...
* spring에서 쉽게 mongo 사용가능한 high level mongo client -> spring-data-common을 공유한다
  - 몽고 command가 api로 추상화 잘 되어있어 사용하기 편하고, 레퍼런스가 많다
  - CRUDRepository
  - awesome query method. 조회 쿼리를 method 명명을 이용하여 조회 쿼리 사용가능
  - annotation 기반의 쉬운 document 정의

> 테스트 케이스 작성이 쉬워야 한다
* embedded mongo를 사용하여 test case 작성시 데이터 정합성 유지할 필요없다
  - like H2 DB
  - [de.flapdoodle.embed.mongo](https://github.com/flapdoodle-oss/de.flapdoodle.embed.mongo)

>


