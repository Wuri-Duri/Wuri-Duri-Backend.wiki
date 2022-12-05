## [POST] 책 생성 완료

<br>
<br>

이미지는 뷰 나오면 추가 예정

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | /fairytale/create | 동화 창작 - 책 생성 완료 |




<br>
<br>




### Request Body

```json
{
    "bookIdx" : 16,
    "title" : "책 제목"
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* bookIdx: 책 고유 번호
* title: 사용자에게 입력받은 책 제목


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