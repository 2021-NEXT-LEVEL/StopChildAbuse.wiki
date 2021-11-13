## Users

#### 로그인
<code>POST /login</code> : 로그인 정보 전달

#### 회원가입
<code>POST /register</code> : 회원가입 작성 내역 전달

## User
<code>POST /user/request</code> : 사용자 요청  
<code>GET /user/result</code> : 사용자의 전체 요청 기록 리스트   
<code>GET /user/result/{postID}</code> : 사용자 요청 기록

## Admin
<code>GET /admin/checkRequest</code> : 전체 사용자의 요청 기록 리스트   
<code>GET /admin/checkRequest/{postID}</code> : 사용자 요청 기록   
<code>POST /admin/result</code> : 암호화 완료된 영상 정보 혹은 거부, 완료 진행 상황 저장

