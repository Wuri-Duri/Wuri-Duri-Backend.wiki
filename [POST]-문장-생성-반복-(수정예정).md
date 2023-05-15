## [POST] 문장 생성 반복

<br>
<br>

![making](https://github.com/Wuri-Duri/Wuri-Duri-Backend/assets/55133871/739d0eda-6236-49fa-9572-d833b4479142)

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | /fairytale/create | 동화 창작 - 릴레이 창작 |




<br>
<br>




### Request Body

```json
{
    "bookId" : INT,
    "inputSentence" : "STRING",
    "pageColor" : "STRING"
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* bookId: 사전 설정 후 얻은 책 고유 번호
* inputSentence: Hyperclova에 보낼 사용자의 input 문장 (누적)
* pageColor: 컬러가 생성되는 턴에서는 컬러코드(헥사) 값을 함께 보내주세요.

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
    "data": {
      "q_type" : INT,
      "created_text": "신데렐라는 라푼젤을 보고 반해버리고 말았어요. (AI 제작 문장)"
      "options" : [
        "q_type이 3일 경우",
        "다음과 같은 보기들이 함께 전송됩니다.",
        "3이 아닐 경우 빈 배열"
      ]
    }
}
```
* q_type
  - 1 : 일반적인 릴레이 창작
  - 2 : 질문에 답변하기
  - 3 : 보기 중 하나 선택하기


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

2. HyperClova 오류
```json
{
    "status": 500,
    "success": false,
    "message": "HyperClova API와 통신 중에 오류가 발생했습니다"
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