## [POST] 책 사전 설정

<br>
<br>

![setting](https://github.com/Wuri-Duri/Wuri-Duri-Backend/assets/55133871/5dc3dc2b-260a-44c5-aa53-29602cb3c125)

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | /fairytale/preset | 동화 창작 - 사전 설정 |




<br>
<br>




### Request Body

```json
{
    "userIdx" : 1,
    "characters" : ["STRING", "STRING", "STRING"],
    "bgPlace" : "STRING",
    "length" : INT (10 or 14 or 18)
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* userIdx: 사용자 고유번호
* characters: 뽑기 결과로 나온 캐릭터 이름 1~3개가 담긴 배열
* bgPlace: 사용자가 선택한 배경 장소
* length: 사용자가 선택한 책 길이


<br>
<br>

### Response

<br>

<b>< Success >

```json
{
    "status": 200,
    "success": true,
    "message": "새로운 티켓을 생성했습니다.",
    "data": 1
}
```
* data는 생성된 ticket_idx입니다.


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