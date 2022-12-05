## [POST] 책 생성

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
    "userIdx" : 1, //로그인 기능 완성하기 전까지는 1로 보내주시면 됩니다.
    "title" : STRING,
    "lengthOfBook" : INT,
    "characters" : STRING[],
    "backgroundPlace" : STRING,
    "contents" : STRING
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* userIdx: 사용자의 고유 인덱스
* title: 사용자에게 입력받은 책 제목
* lengthOfBook: 책 길이
* characters: 등장인물 이름 STRING 배열
* backgroundPlace: 배경 장소
* contents: 제작한 전체 동화 문구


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
    "data": INT
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* data: 생성된 책의 고유 인덱스(bookID)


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