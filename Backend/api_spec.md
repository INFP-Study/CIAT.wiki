- [개요](#개요)
- [회원 API](#회원-api)
  - [회원 전체 조회](#회원-전체-조회)
  - [회원가입](#회원가입)
- [게시판 API](#게시판-api)
  - [게시판 조회](#게시판-조회)
  - [게시판 생성](#게시판-생성)
  - [게시판 수정](#게시판-수정)
  - [게시판 삭제](#게시판-삭제)

<br>

# 개요
* api 스펙

<br>

# 회원 API
## 회원 전체 조회
* api: /users
* http method: GET
* 요청 헤더
```json
Content-Type: application/json;charset=UTF-8
```

## 회원가입
* api: /users
* http method: POST
* 요청 헤더
```json
Content-Type: application/json;charset=UTF-8
Authorization: "bearer <토큰>"
```
* request_body
```json
{
    "title": "",
}
```

<br>

# 게시판 API
## 게시판 조회
* api: /boards/{board_id}
* http method: GET
* 요청 헤더
```json
Content-Type: application/json;charset=UTF-8
```

## 게시판 생성
* api: /boards
* http method: POST
* 요청 헤더
```json
Content-Type: application/json;charset=UTF-8
Authorization: "bearer <토큰>"
```
* request_body
```json
{
    "title": "",
}
```

## 게시판 수정
* api: /boards/{board_id}
* http method: PUT
* 요청 헤더
```json
Content-Type: application/json;charset=UTF-8
Authorization: "bearer <토큰>"
```
* request_body
```json
{
    "title": "",
}
```

## 게시판 삭제
* api: /boards/{board_id}
* http method: DELETE
* 요청 헤더
```json
Content-Type: application/json;charset=UTF-8
Authorization: "bearer <토큰>"
```
