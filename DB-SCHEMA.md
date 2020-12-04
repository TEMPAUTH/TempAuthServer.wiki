# USER TABLE
### 사용자 정보
**ID |** 사용자 아이디(이메일 일수도..)

**Name |** 사용자 이름

**Password |** 해시된 비밀번호



# AUTH TABLE
### 사용자가 권한 등록 할 때

**A_ID |** 사용자 아이디

**AuthNumber |** 권한 번호

**AuthType |** 권한 종류

**AuthName |** 권한 이름

**AuthInfo |** 권한 내용

**AuthExpDate |** 권한 만료 기간

**AuthUsage |** 권한 사용 여부 , DELEGATED AUTH T에 해당 권한 존재하면 0, 없으면 1

**AuthDelegated |** 권한 위임 여부

# DELEGATED AUTH TABLE
### 위임받은 권한 테이블

**P_ID |** 위임 받은 사람 아이디

**A_ID |** 원래 소유자 아이디

**AuthNumber |** 권한 번호

**AuthType |** 권한 종류

**AuthName |** 권한 이름

**AuthInfo |** 권한 내용

**AuthExpDate |** 권한 만료 기간



# E-R DIAGRAM 


