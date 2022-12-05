## [POST] 첫 문장 생성

<br>
<br>

<p align="center">
  <img width="50%" src="https://user-images.githubusercontent.com/55133871/205631346-2ff6688d-1155-4531-8c5c-511e5bdd64ea.png">
</p>

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | /fairytale/create/first | 동화 창작 - 첫 문장 생성 |




<br>
<br>




### Request Body

```json
{
    "userIdx" : 1,
    "numOfPeople" : INT,
    "backgroundPlace" : STRING,
    "lengthOfBook" : INT
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* userIdx: 유저 고유 번호. 우선 지금은 1로 보내주세요!
* numOfPeople: 등장인물 선택 수 (데모 버전은 1~2만 가능)
* backgroundPlace : 장소
* lengthOfBook : 책 길이(반복 횟수)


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
        "bookIdx": 16,
        "firstSentence": "어느 한 마을에 백설공주가 살았어요. 백설공주는 ́굉장히 멋진 자동차를 가졌어요. 하루는 백설공주는 앨리스를 만나러 산 속 오두막에 갔어요."
    }
}
```
* bookIdx : 생성된 책 고유 번호
* firstSentence : 생성된 첫 문장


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