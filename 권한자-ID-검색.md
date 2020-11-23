# 권한자 ID 검색 (/apply/idSearch?id={id})

<img src="https://user-images.githubusercontent.com/59650255/98460418-92dc3880-21e7-11eb-93b7-9fc7616ab17a.PNG" width="20%" height="30%">

# Request

### URL
[GET] ~/apply/idSearch?id={id})

### Header
|메소드|파라미터|설명|
|------|---|---|
|Content-Type|application/json||
||||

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
|aAuthName|검색된 권한자의 첫번째 권한명|
|aAuthCnt|검색된 권한자 총 권한 수|
### success
    {
        "status": 200,
        "success": true,
        "message": "권한자 id 검색 성공",
        "data": }