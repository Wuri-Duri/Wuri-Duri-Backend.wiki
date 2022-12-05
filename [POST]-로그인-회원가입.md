## [POST] 로그인/회원가입

<br>
<br>

이미지는 뷰 나오면 추가 예정

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | /user | 로그인/회원가입 |




<br>
<br>




### Request Body

```json
{
    "snsId" : STRING,
    "username" : STRING
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* snsId: 소셜 로그인(카카오 기준) SDK 사용시 얻을 수 있는 값입니다. 그대로 보내주세요!
* username: 소셜 로그인을 사용해 얻은 사용자 이름


<br>
<br>

### Response

<br>

<b>< Success >

```json
{
    "status": 200,
    "success": true,
    "message": "로그인 성공",
    "data": {
        "userIdx": 3,
        "accesstoken": "토큰 작업중"
    }
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* userIdx: 유저 고유번호
* accesstoken: 인증 작업을 위한 토큰(아직 작업중입니다.)


**ㅤ**

<br>

<b> < Fail >

1. 데이터 누락

```json
{
  "status": 400,
  "success": false,
  "message": "필요한 값이 없습니다"
}
```

2. DB 오류

```json
{
  "status": 500,
  "success": false,
  "message": "오류가 발생했습니다"
}
```