# 회원
## 가입
```http
POST /users
```

* Request
```json
{
"id" : "abc",
"password" : " ",
"student_num" : 12345678,
"name" : "홍길동",
"position" : "회장",
"sex" : "남",
"phone_number" : "010-1234-5678"
}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

## 비밀번호 변경
```http
PUT /users
```

* Request
```json
{
"password" : " "
}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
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
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

## 탈퇴
```http
DELETE /users/{user_seq}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

# 임원 소개
```http
GET /executives
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" , "data" : 
[
{
"student_num" : 12345678,
"name" : "홍길동",
"position" : "회장",
"sex" : "남",
"phone_number" : "010-1234-5678"
},
{
"student_num" : 87654321,
"name" : "성춘향",
"position" : "부회장",
"sex" : "여",
"phone_number" : "010-8765-4321"
}
]
}
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

# 스터디 게시판
## 게시물 작성
```http
POST /board/study
```

* Request
```json
{
"title" : "제목",
"writer" : "성춘향",
"content" : "내용"
}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

## 게시물 수정
```http
PUT /board/study/{board_seq}
```

* Request
```json
{
"title" : "제목",
"content" : "내용"
}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```


## 게시물 리스트
```http
GET /board/study
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" , "data" : 
[
{
"seq" : 1,
"title" : "제목1",
"reply_count" : 0,
"writer" : "홍길동",
"reg_date" : "2018-01-01"
},
{
"seq" : 2,
"title" : "제목2",
"reply_count" : 0,
"writer" : "성춘향",
"reg_date" : "2018-01-01"
}
]
}
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

## 게시물 상세
```http
GET /board/study/{board_seq}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" , "data" : 
{
"seq" : 1,
"title" : "제목1",
"reply_count" : 0,
"writer" : "홍길동",
"content" : "내용",
"reg_date" : "2018-01-01"
}
}
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

## 게시물 삭제
```http
DELETE /board/study/{board_seq}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

## 댓글 작성
```http
POST /board/study/{board_seq}/reply
```

* Request
```json
{
"writer" : "홍길동",
"content" : "댓글"
}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

## 댓글 수정
```http
PUT /board/study/{board_seq}/reply/{reply_seq}
```

* Request
```json
{
"content" : "댓글"
}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

## 댓글 리스트
```http
GET /board/study/{board_seq}/reply
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" , "data" : 
[
{
"writer" : "홍길동",
"content" : "댓글",
"reg_date" : "2018-01-01"
},
{
"writer" : "홍길동",
"content" : "댓글",
"reg_date" : "2018-01-01"
}
]
}
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

## 댓글 삭제
```http
DELETE /board/study/{board_seq}/reply/{reply_seq}
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```

# 캘린더(임시)
```http
GET /calendar
```

* Response
```json
SUCCESS { "code" : 200, "message" : "Success" }
```
```json
FAIL { "code" : 500, "message" : "Fail" }
```