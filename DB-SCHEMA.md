# USER TABLE
### 사용자 정보
**ID |** 사용자 아이디(from 회원 정보 입력)

**Name |** 사용자 이름(from 사용자 입력)

**PubKey |** 사용자의 공개키

// facebook으로 받은 내용

**Email |** 이메일

**AccessToken |** 인증 토큰.(자세히는 모르겠지만 사용자에 대한 인증이 완료됐다는 정보를 담은 토큰인 듯)

**Password |** 해시된 비밀번호

**기본키 : ID**
**ID**|Name|PubKey|Email|AccessToken|Password
--|----|------|-----|-----------|--------
jahyun|김자현|abcd1234|jahyun97@naver.com|acesstoken1|000000

<br><br><br>


## 사용자가 권한을 등록할 때 2개의 테이블(AUTH TABLE && REGISTED TABLE)에 엔터티 추가됨

# AUTH TABLE 

**AuthNumber |** 권한 고유 번호

**AuthType |** 권한 종류

**AuthName |** 권한 이름

**AuthInfo |** 권한 내용

**AuthExpDate |** 권한 만료 기간

AuthNumber|AuthType|AuthName|AuthInfo|AuthExpDate
----------|--------|--------|--------|-----------
1928|결제 비밀번호|카카오페이|000000|20210101
3948|티켓|노트북 2020년 12월 25일 12:25 k열 13|abcd123|20201225

<br><br>

# REGISTED_AUTH TABLE

AUTH TABLE에서 A_ID, AuthDelegReq, AuthDelegAck 애트리뷰트가 추가됨 

**A_ID |** 권한을 등록한 사용자 아이디

**AuthNumber |** 권한 번호

**AuthType |** 권한 종류

**AuthName |** 권한 이름

**AuthInfo |** 권한 내용

**AuthExpDate |** 권한 만료 기간

**AuthDelegReq |** 권한 위임 신청 여부

**AuthDelegAck |** 권한 위임 신청 승인 여부 

구분|AuthDelegReq|AuthDelegAck
---------------------------------------------------------------------------|-------------|------------
등록만 되고 위임 신청 안들어온 경우 (위임 신청 시 권한 목록 조회)|0|0
위임 신청 들어왔지만 수락 전 (승인할 내권한 목록 조회) |1|0
위임 신청 들어와서 수랑 함 (승인한 내권한 목록 조회, 마이페이지-준 권한 조회) |1|1

**A_ID**|**AuthNumber**|AuthType|AuthName|AuthInfo|AuthExpDate|AuthDelegReq|AuthDelegAck
----|----------|--------|--------|--------|-----------|------------|------------
jahyun|1928|결제 비밀번호|카카오페이|000000|20210101|0|0
nahyun|3948|티켓|노트북 2020년 12월 25일 12:25 k열 13|abcd123|20201225|1|0


<br><br>

# DELEGATED AUTH TABLE
### 위임받은 권한 테이블

**P_ID |** 위임 받은 사람 아이디

**A_ID |** 원래 소유자 아이디

**AuthNumber |** 권한 번호

**AuthType |** 권한 종류

**AuthName |** 권한 이름

**AuthInfo |** 권한 내용

**AuthExpDate |** 권한 만료 기간

**P_ID**|A_ID|**AuthNumber**|AuthType|AuthName|AuthInfo|AuthExpDate
----|----|----------|--------|--------|--------|-----------
sery|nahyun|3948|티켓|노트북 2020년 12월 25일 12:25 k열 13|abcd123|20201225

<br><br>

# E-R DIAGRAM 

<img src="https://user-images.githubusercontent.com/54326150/101163343-d440f600-3676-11eb-972e-ba7a2731fbf0.jpg">
