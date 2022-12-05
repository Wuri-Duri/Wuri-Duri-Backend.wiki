## [POST] 첫 문장 생성

<br>
<br>

이미지는 뷰 나오면 추가 예정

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
    "numOfPeople" : INT,
    "backgroundPlace" : STRING,
    "lengthOfBook" : INT
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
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
        "characters": [
            "앨리스",
            "백설공주"
        ],
        "length": 10,
        "background": "산 속 오두막",
        "firstSentence": "어느 한 마을에 앨리스가 살았어요. 하루는 앨리스는 백설공주를 만나러 산 속 오두막에 갔어요."
    }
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