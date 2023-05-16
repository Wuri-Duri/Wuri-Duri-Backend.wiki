## [GET] 선택한 책 불러오기

<br>
<br>

![reading](https://github.com/Wuri-Duri/Frontend/assets/55133871/8a3c036e-c393-48ea-8aad-96110189c846)

<br>
<br>

| Method |     URL      |                    기능                    |
| :----: | :-----------: | :-----------------------------------------: |
|  GET   | /fairytale/book/:ticket_id | 내 서재에서 티켓 클릭 시 해당 책 정보 불러오기 |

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
| :ticket_id | 티켓 고유 번호 | INT  | NOT NULL |

<br>
<br>

### Response

<br>

<b>< Success >

```json
{
    "status": 200,
    "success": true,
    "message": "책 내용을 불러왔습니다.",
    "data": [
        {
            "img" : "https://wuri-duri-server.s3.ap-northeast-2.amazonaws.com/images/1.png"
            "text": "피터팬은 할머니께 여쭤봤어요. 할머니, 우리 꼬막을 잡으러 가면 안 돼요?"
        },
        {
            "img" : "https://wuri-duri-server.s3.ap-northeast-2.amazonaws.com/images/2.png"
            "text": "마을은 아주 평화로웠습니다."
        },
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