## [GET] 전체 책 리스트 불러오기

<br>
<br>

<p align="center">
  <img width="50%" src="https://github.com/Wuri-Duri/Wuri-Duri-Backend/assets/55133871/43474c17-e9b5-4ce0-a2e3-7508a7e3a2d0.png">
</p>


<br>
<br>

| Method |     URL      |                    기능                    |
| :----: | :-----------: | :-----------------------------------------: |
|  GET   | /fairytale/main/:user_idx | 내 서재 진입 시 사용자가 만든 전체 책 리스트 출력 |

<br>
<br>

### Request Header

```
{
    "accesstoken" : 로그인했을 때 받은 토큰 보내주시면 됩니다. //추후 추가 예정 지금은 없어도 됨!
}
```

<br>
<br>


### Request Query

| key       | 설명             | 타입 | 비고     |
| --------- | ---------------- | ---- | -------- |
| :user_idx | 사용자 고유번호 | INT  | NOT NULL |

<br>
<br>

### Response

<br>

<b>< Success >

```json
{
    "status": 200,
    "success": true,
    "message": "티켓 리스트 정보를 불러왔습니다.",
    "data": [
        {
            "id": 16,
            "title": "바다로 간 피터팬",
            "length": 14,
            "coverImage":"https://wuri-duri-server.s3.ap-northeast-2.amazonaws.com/images/1.png"
        },
        {
            "id": 21,
            "title": "닌자 인어공주",
            "length": 10,
            "coverImage":"https://wuri-duri-server.s3.ap-northeast-2.amazonaws.com/images/11.png"
        }
    ]
}
```

<br>

<b>< Fail >

1. 데이터 누락

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
}
```

2. 서버 에러

```json
{
    "status": 500,
    "success": false,
    "message": "서버 에러"
}
```