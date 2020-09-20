## 회원가입

> router('register')

> request 객체 
1. id
2. pwd
3. name
4. phone_number

> 동작

1. user table에 request 객체 등록

2. 사용자에게 회원가입 성공 알림

## 로그인

> router('login')

> request 객체

1. id

2. pwd


> 동작

1. table_pwd = SELECT pwd FROM user table 

2. if( request.pwd == table_pwd) 
    
   true -> send('1') // 로그인 성공

   false -> send('0') // 로그인 실패 

##  마이페이지

> router('mypage')


> response 객체

 1. name

 2. id

 3. i_auth // 권한 등록 정보. 



> 동작 

 res객체에 정보 담아서 클라에 send


## 권한등록

> router ('auth_register')

> request 객체

 1. b_code : 건물코드

 2. address : 건물주소

 3. pwd : 비밀번호 확인 (본인 인증), 이 값은 DB에는 저장되지 않음.

 4. option : 위임 금지 옵션 설정 여부 1 or 0

> 동작

 1. if (pwd != user table의 pwd )
      error

 2. else // 본인 인증 완료
       user table의 I_AUTH 갱신 

 3. 권한 등록 완료 send




## 권한요청

> 권한 요청 &승인 이벤트 설명

 O가 서버에 방문 예약 신청 (request)

 서버는 해당 request의 PID 생성하고 reserve table에 INSERT (단, 승인여부 = null)

 서버는 I에게 권한 요청 승인 send 날림

 I는 서버에 승인 여부 request (t/f)

 true면 reserve table의 승인여부 = 1 && o에게 알림 send
 
 false면 reserve table의 승인여부 = 0 && o에게 알림 send

 

> router('reserve/o')

> request 객체

 1. o_id // user table의 기본키. o 사용자 정보 땡겨옴.

 2. i_id // user table의 기본키. i 사용자 정보 땡겨옴.

 3. purpose // 권한 발급 목적, 문자열

 4. time // 권한 유지 기한 YYMMDDHHMMSS

> 동작

 1. PID 생성 // YYMMDD+난수4자리 

 2. reserve table에 INSERT // 기본키 :PID , 승인 여부 디폴트 값 : null

 3. I에게 **승인 여부 확인하는 객체** response



## 권한승인

> router('reserve/i')

> response 객체 날리기

 권한 발급 요청 (reserve table에 새로 생성된 레코드) 가져와서 i에게 send
 

> request 객체

 i로부터 request 받기

 승인여부 : true or false

> 동작

 [ if(true) -> reserve table 갱신 . 승인여부 attribute 갱신. 1

 O에게 승인여부 send
 
]

 [ else -> reserve table 갱신 . 승인여부 attribute 갱신. 0

 o에게 승인여부 send

]


## 마이페이지


## 위임신청

> router('delegate/o1')

> request 객체

 1. reserve table의 PID
 
 2. o2의 id

 3. o1의 위임사유

> 동작

 1. request객체의 PID 로 reserve table에서 예약 신청 레코드 가져옴

 2. delegate table에 insert

 3. 이 레코드를 o2에게 response

## 위임승인

> router('delegate/o2')

> request 객체

  승인 여부 T/F

> 동작

 승인여부 T면 reserve table의 ID 갱신.
         
             o1, o2, i 에게 위임완료 알림 send.

 승인여부 F면 이벤트 종료.



