## [POST] 티켓 커버 생성

<br>
<br>

![ex](https://github.com/Wuri-Duri/Wuri-Duri-Backend/assets/55133871/f3035d34-d4a8-492b-986f-9d8a356ec6fa)

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | /fairytale/createCover | 동화 창작 - 책 생성 완료 |




<br>
<br>




### Request Body

```json
{
    "bookId" : INT
    "title" : "STRING"
    "coverImage" : IMG FILE
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* bookId: 책 고유 번호
* title: 사용자에게 입력 받은 책 제목
* coverImage : 사용자가 고른 커버 이미지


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
    "data": true
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.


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