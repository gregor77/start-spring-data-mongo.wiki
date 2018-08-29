# Schema design
mongo는 document에 json object형태로 저장하기 때문에, front에서 정의한 data model과 가장 유사하게 관리할 수 있다.
개발 스타일이 변경될 수 있다. RDB는 table에 데이터를 저장하고, consumer를 위한 형태로 data를 변경하는 데이터 중심의 개발이었다.
하지만 mongo는 data model과 유사한 형태로 데이터 저장이 가능하다.
repository의 역할이 축소된다

## [0-N Schema design](https://www.mongodb.com/blog/post/6-rules-of-thumb-for-mongodb-schema-design-part-1)
* https://jdm.kr/blog/18