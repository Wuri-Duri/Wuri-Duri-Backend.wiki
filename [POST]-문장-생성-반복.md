## [POST] 문장 생성 반복

<br>
<br>

<p align="center">
  <img width="50%" src="https://user-images.githubusercontent.com/55133871/205631347-064b0ec4-97a6-48f2-86e6-27861cbbb40e.png">
</p>

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | /fairytale/create/others | 동화 창작 - 두 번째 이후 ~ 마지막 문장 생성 |




<br>
<br>




### Request Body

```json
{
    "bookIdx" : INT,
    "inputSentence" : STRING
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* bookIdx: 첫문장 생성 결과로 받은 책 고유 번호
* inputSentence: KoGPT에 보낼 사용자의 input 문장 (누적)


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
    "data": "신데렐라는 라푼젤을 보고 반해버리고 말았어요."
}
```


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

2. KoGPT 오류
```json
{
    "status": 500,
    "success": false,
    "message": "KoGPT API와 통신 중에 오류가 발생했습니다"
}
```

3. DB 오류

```json
{
  "status": 500,
  "success": false,
  "message": "오류가 발생했습니다"
}
```