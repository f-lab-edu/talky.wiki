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
<hr>
<h2>인증 (AUTH)</h2>
<h3>회원가입</h3>
<pre><code>POST /auth/register
</code></pre>
<p><strong>Request Body:</strong></p>
<pre><code class="language-javascript">{
  "loginId": "string",
  "password": "string",
  "nickname": "string"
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
  "userId": "string",
  "loginId": "string",
  "nickname": "string",
  "tag": "string",
  "token": "string"       // JWT 토큰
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