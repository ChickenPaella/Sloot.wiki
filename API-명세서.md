# 회원
## 가입
```http
POST /users/join
```

* Request
```json
{
"id" : "abc",
"password" : " ",
"student_num" : "12345678",
"name" : "홍길동",
"position" : "회장",
"sex" : "남",
"phone_number" : "010-1234-5678"
}
```

* Response
```json
SUCCESS { "code" : "200", "message" : "Success" }
```
```json
FAIL { "code" : "500", "message" : "Fail" }
```

## 로그인
```http
POST /users/login
```

* Request
```json
{
"id" : "abc",
"password" : " "
}
```

* Response
```json
SUCCESS { "code" : "200", "message" : "Success" }
```
```json
FAIL { "code" : "500", "message" : "Fail" }
```

## 탈퇴


# 임원 소개
```http
GET /executives
```

* Response
```json
SUCCESS { "code" : "200", "message" : "Success" , "content" : 
[
{
"student_num" : "12345678",
"name" : "홍길동",
"position" : "회장",
"sex" : "남",
"phone_number" : "010-1234-5678"
},
{
"student_num" : "87654321",
"name" : "성춘향",
"position" : "부회장",
"sex" : "여",
"phone_number" : "010-8765-4321"
}
]
```
```json
FAIL { "code" : "500", "message" : "Fail" }
```

# 스터디 게시판
```http
GET /board/study
```

* Response
```json

```