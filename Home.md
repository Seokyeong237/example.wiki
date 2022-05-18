Twitter 서버 API 명세서
=======================
### 📌 BASE URI: http://어쩌구~
|Route|설명|링크|
|------|---|---|
|테스트1|테스트2|[Google](https://google.com, "google link")|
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
User.ts
<details>
<summary>User 모델</summary>
<div markdown="1">       

|필드|type|비고|required|
|------|---|---|---|
|_id|ObjectId|유저 고유 아이디||

</div>
</details>
     
Group.ts
<details>
<summary>Group 모델</summary>
<div markdown="1">       

|필드|type|비고|required|
|------|---|---|---|
|_id|ObjectId|그룹 고유 아이디||

</div>
</details>

Schedule.ts
<details>
<summary>Schedule 모델</summary>
<div markdown="1">       

|필드|type|비고|required|
|------|---|---|---|
|_id|ObjectId|그룹 전체 일정 고유 id||

</div>
</details>

Board.ts
<details>
<summary>Board 모델</summary>
<div markdown="1">       

|필드|type|비고|required|
|------|---|---|---|
|_id|ObjectId|그룹 보드 고유 id||

</div>
</details>

Tendency.ts
<details>
<summary>Tendency 모델</summary>
<div markdown="1">       

|필드|type|비고|required|
|------|---|---|---|
|_id|ObjectId|그룹 성향 결과 고유 id||

</div>
</details>