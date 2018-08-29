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

#### Mongo vs Maria
* 개발시점: Mongo 3.2.10 버전 (트랜잭션 관리 미지원, Mongo v4.0부터 support)
![mongo vs maria](https://github.com/gregor77/start-spring-data-mongo/blob/master/assets/mongo-vs-mysql.png)
*

