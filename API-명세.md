<html>
<body>
<!--StartFragment--><html><head></head><body><h1>API 명세</h1>
<h2>개요</h2>
<ul>
<li><strong>Base URL</strong>: <code>/api/v1</code></li>
<li><strong>인증 방식</strong>: JWT Bearer Token</li>
<li><strong>Content-Type</strong>: <code>application/json</code> (기본값)</li>
<li><strong>문자 인코딩</strong>: UTF-8</li>
</ul>
<h2>API 카테고리</h2>
<ul>
<li><strong>인증 (AUTH)</strong>: 회원가입, 로그인, 로그아웃</li>
<li><strong>메시징 (MSG)</strong>: 채팅, 메시지 관리</li>
<li><strong>채팅방 (ROOM)</strong>: 채팅방 관리</li>
<li><strong>사용자 (USER)</strong>: 프로필, 친구 관리</li>
<li><strong>알림 (NOTI)</strong>: 알림 설정</li>
</ul>
<hr>
<h2>인증 (AUTH)</h2>
<h3>회원가입</h3>
<pre><code>POST /auth/register
</code></pre>
<p><strong>Request Body:</strong></p>
<pre><code class="language-json">{
  "loginId": "user1234",
  "password": "mypassword123",
  "nickname": "홍길동"
}
</code></pre>

필드 | 타입 | 필수 | 설명 | 제약사항
-- | -- | -- | -- | --
loginId | string | O | 로그인 아이디 | 4-20자, 영문+숫자만
password | string | O | 비밀번호 | 8-20자
nickname | string | O | 닉네임 | 2-10자


<p><strong>Response:</strong></p>
<pre><code class="language-json">200 OK
{
  "userId": "usr_1a2b3c4d",
  "loginId": "user1234",
  "nickname": "홍길동",
  "userTag": "홍길동#1234",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
</code></pre>
<p><strong>Error:</strong></p>
<pre><code class="language-json">401 Unauthorized
{
  "error": "INVALID_CREDENTIALS",
  "message": "로그인 아이디 또는 비밀번호가 올바르지 않습니다"
}
</code></pre>
<h3>로그아웃</h3>
<pre><code>POST /auth/logout
Authorization: Bearer {token}
</code></pre>
<p><strong>Request Body:</strong> 없음</p>
<p><strong>Response:</strong></p>
<pre><code class="language-json">200 OK
{
  "message": "로그아웃되었습니다"
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>