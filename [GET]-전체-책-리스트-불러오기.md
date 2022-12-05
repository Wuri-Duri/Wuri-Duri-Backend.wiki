## [GET] 전체 책 리스트 불러오기

<br>
<br>

<p align="center">
  <img width="50%" src="https://user-images.githubusercontent.com/55133871/205631339-39562479-b4b3-441d-9223-9c09ff522c6d.png">
</p>

<br>
<br>

| Method |     URL      |                    기능                    |
| :----: | :-----------: | :-----------------------------------------: |
|  GET   | /fairytale/main/:user_idx | 메인 뷰 진입 시 사용자가 만든 전체 책 리스트 출력 |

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
    "message": "통신에 성공했습니다.",
    "data": [
        {
            "id": 16,
            "title": "책 제목",
            "length": 10,
            "characters": "백설공주,앨리스",
            "background": "산 속 오두막"
        },
        {
            "id": 18,
            "title": "책 제목 예시2",
            "length": 20,
            "characters": "신데렐라,헨젤",
            "background": "깊은 바닷속"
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