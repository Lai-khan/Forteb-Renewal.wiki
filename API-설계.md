# API 설계
API URL, Request, Response 형식을 명시한다.

## 1. 악보 목록

URL : `GET /music/:page`

Request

Response

## 2. 악보 검색 결과

URL : `GET /music/{query}/:page`

Request

Response

## 3. 기타 악보 파일

URL : `GET /music/:sheet`

Request

Response

## 4. 악보 업로드

URL : `POST /music`

Request

Response

## 5. 로그인

URL : `POST /auth/login`

Request
```
{
  "id": "something",
  "password": "123456"
}
```

Response
```
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9....(생략)"
}
```

## 6. 회원가입

URL : `POST /auth/signup`

Request
```
{
  "id": "something",
  "password": "123456"
}
```

Response
```
201 Created
```

## 7. 내 정보

URL : `GET /myinfo`

Request

Response