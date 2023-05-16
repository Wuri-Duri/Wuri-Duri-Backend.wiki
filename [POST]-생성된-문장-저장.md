## [POST] 생성된 문장 저장

<br>
<br>

![create](https://github.com/Wuri-Duri/Wuri-Duri-Backend/assets/55133871/c5693a21-9c06-4950-a3c6-638b84fb174a)

<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | /fairytale/savepage | 동화 창작 - 릴레이 창작 |




<br>
<br>




### Request Body

```json
{
    "ticket_idx" : INT,
    "text" : "STRING",
    "img" : "STRING"
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* ticket_idx: 사전 설정 후 얻은 책 고유 번호
* text: 이번 턴에서 생성된 문장
* img: 이번 턴에서 생성된 이미지

<br>
<br>

### Response

<br>

<b>< Success >

```json
{
    "status": 200,
    "success": true,
    "message": "새로운 페이지를 저장했습니다.",
    "data": true
}
```

**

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