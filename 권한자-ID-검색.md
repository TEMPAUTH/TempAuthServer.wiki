## 권한자 ID 검색 (/apply/idSearch?id={id})
![캡처](https://user-images.githubusercontent.com/59650255/98460418-92dc3880-21e7-11eb-93b7-9fc7616ab17a.PNG)

## Request
### URL
[GET]~/apply/idSearch?id={id})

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

## Response
### Description
|변수명|설명|
|------|---|
|aAuthId|검색된 권한자의 id|
|name|검색된 권한자의 이름|
|authName||
|aAuthId|검색된 권한자의 id|
