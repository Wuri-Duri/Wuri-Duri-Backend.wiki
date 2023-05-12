## [GET] 선택한 책 불러오기

<br>
<br>

![book](https://github.com/Motiiv/motiiv-front/assets/55133871/025454b2-cfc5-4fa2-8a45-9ae041c3cf03)

<br>
<br>

| Method |     URL      |                    기능                    |
| :----: | :-----------: | :-----------------------------------------: |
|  GET   | /fairytale/book/:book_idx | 내 서재에서 티켓 클릭 시 해당 책 정보 불러오기 |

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
| :book_idx | 책 고유 번호 | INT  | NOT NULL |

<br>
<br>

### Response

<br>

<b>< Success >

```json
{
    "status": 200,
    "success": true,
    "message": "통신에 성공했습니다.",
    "data": [
        {
            "sentences": "어느 한 마을에 신데렐라가 살았어요. 신데렐라는 ́칠흙같이 까만 눈동자를 가진 소녀였어요. 하루는 신데렐라는 헨젤을 만나러 깊은 바닷속에 갔어요."
        },
        {
            "sentences": "원래 라푼젤은 왕자와 결혼하기로 약속했던 공주였어요."
        },
        {
            "sentences": "하지만 자신이 마녀라고 거짓말을 한 라푼젤은 왕자와 결혼하기를 거부하고 탑에 갇힌 채 탑 속에서만 살게 됩니다."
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