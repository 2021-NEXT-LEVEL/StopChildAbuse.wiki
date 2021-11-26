## Users

#### 로그인
<code>POST /login</code> : 로그인 정보 전달

#### 회원가입
<code>POST /register</code> : 회원가입 작성 내역 전달

## User
<code>POST /user/request</code> : 사용자 요청  
<code>POST /user/result</code> : 사용자의 전체 요청 기록 리스트   
<code>POST /user/result/{postID}</code> : 사용자 요청 기록  
<code>POST /user/userDecode</code> : 사용자가 입력한 암호키 전달 
<code>POST /user/downloadVideo</code> : 사용자 다운로드 버튼 클릭 시

## Admin
<code>GET /master/getUserList</code> : 전체 가입된 사용자 리스트  
<code>GET /master/checkRequest</code> : 전체 사용자의 요청 기록 리스트  
<code>POST /master/checkRequest/{postID}</code> : 사용자 요청 기록   
<code>POST /master/rejectRequest/{postID}</code> : 적절성 체크  
<code>POST /master/allowRequest</code> : 암호화 제외할 아이 선택  
