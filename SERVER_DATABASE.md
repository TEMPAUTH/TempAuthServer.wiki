1. **USER T**
- ID : 앱 아이디. 주 키
- NAME : 사용자의 실명
- PWD : 앱 패스워드
- P_NUM : 사용자의 전화번호
- I_AUTH : I 권한 등록
    - B_CODE : 건물 코드
    - ADDRESS : 건물 상세 주소
    - OPTION : 위임 금지 설정

          - 권한 등록 시, 사용자는 본인 인증을 위해 비밀번호 입력해야 함. 입력된 비밀번호와 회원가입 시 입력한 PWD 비교.

          

**2.   RESERVE T**

- PID : 주키. YYMMDD + 난수 4자리 로 RANDOM하게 생성
- O_ID : 발급 신청자 ID. User T 에서 가져오는 ID. 위임 시, 위임 대상자의 ID로 갱신되는 attribute.
- I_ID :  발급 신청 대상자 ID. User T에서 가져오는 ID.
- PURPOSE : 발급 목적
- TIME : 방문 예정 시간. 권한 유지 기간
- APPROVED : 승인 여부

**3.  DELEGATE T**

- PID : 외래 키. RESERVE T에서 가져옴.
- O_ID : 위임 신청자 ID
- DELEGATE_ID : 위임 대상자 ID
- REASON : 위임 사유
- DELEGATE_APPROVED : 위임 신청 승인 여부
