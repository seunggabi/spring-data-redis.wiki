### docs
- https://github.com/spring-projects/spring-data-redis
- https://docs.spring.io/spring-data/data-redis/docs/current/reference/html/
- https://lettuce.io/core/release/reference/index.html
- https://wlswoo.tistory.com/44
- https://jronin.tistory.com/126
- https://basketdeveloper.tistory.com/77

### start
```
brew install redis
brew services start redis

redis-cli
```
```
➜  ~ redis-cli
127.0.0.1:6379> keys *
1) "member:115"
2) "member"
127.0.0.1:6379> hgetall member:115
 1) "_class"
 2) "com.seunggabi.springdataredis.member.Member"
 3) "age"
 4) "15"
 5) "email"
 6) "eee@naver.com"
 7) "id"
 8) "115"
 9) "name"
10) "Oh"
127.0.0.1:6379>
```
```
// localhost:8080/redis-test/member POST
{
  "id": "115",
  "name": "Oh",
  "email": "eee@naver.com",
  "age": 15
}
```