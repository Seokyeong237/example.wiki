Twitter 서버 API 명세서
=======================
### 📌 BASE URI: http://어쩌구~
|Route|설명|링크|
|------|---|---|
|테스트1|테스트2|Link: [Google][googlelink]

[googlelink]: https://google.com "Go google"|
|테스트1|테스트2|테스트3|
|테스트1|테스트2|테스트3|

### 📌 공통 Request-Header
|Name|Type|비고
|------|---|---|
|테스트1|테스트2|테스트3|

### 📌 공통 JWT error Response-Body
> 요청 시 User JWT token 만료

    {
        "status": 401,
        "success": false,
        "message": "Token is not valid"
    }
> x-auth-token 없이 요청 시

    {
        "status": 401,
        "success": false,
        "message": "No token, authorization denied"
    }

### 📌 Model

