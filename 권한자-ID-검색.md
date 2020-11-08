# 권한자 ID 검색 (/apply/idSearch?id={id})

<img src="https://user-images.githubusercontent.com/59650255/98460418-92dc3880-21e7-11eb-93b7-9fc7616ab17a.PNG" width="20%" height="30%">

# Request

### URL
[GET] ~/apply/idSearch?id={id})

### Header
|메소드|파라미터|설명|
|------|---|---|
|Content-Type|application/json||
|token|{token}|토큰|

### Params(Query)

|변수|타입|설명|
|------|---|---|
|id|String|검색할 권한자의 id|

***

# Response

### Description
|변수명|설명|
|------|---|
|aAuthId|검색된 권한자의 id|
|name|검색된 권한자의 이름|
|authName|검색된 권한명|
|authDetail|검색된 권한 상세정보|
|authImg|검색된 권한의 이미지|

### success
    {
        "status": 200,
        "success": true,
        "message": "권한자 id 검색 성공",
        "data": }