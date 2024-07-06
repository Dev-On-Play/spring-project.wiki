# 전체 Oauth 로그인 플로우 정리

1. 프론트 페이지에서 구글 로그인 버튼을 클릭하면 다음 URL로 리다이렉션 되어 사용자에게 구글 로그인을 진행하도록 한다.
https://accounts.google.com/o/oauth2/v2/auth?client_id=515309964870-orka712n8macbi4pd45v1915untpa9be.apps.googleusercontent.com&redirect_uri=http://localhost:8080/oauth/login/success&scope=https://www.googleapis.com/auth/userinfo.email https://www.googleapis.com/auth/userinfo.profile&response_type=code

2. 해당 URL에서 사용자가 로그인을 진행해서 성공하면 자동으로 다음 URL로 리다이렉션 된다.

http://localhost:8080/oauth/login/success?code=4/0ATx3LY7h8XH4s8MSRz-SJ0yONIIs7X1tGT4GgbbiqP4Gasy_6NLdqY4GXwE-VKZfq-MjHQ&scope=email%20profile%20openid%20https://www.googleapis.com/auth/userinfo.profile%20https://www.googleapis.com/auth/userinfo.email&authuser=0&prompt=consent

위 URL의 ? 뒤에 쿼리 파라미터 중 code = ~~~ 라고 되어 있는 부분이 향후 백엔드 서버에 로그인 요청을 할 때 함께 보내줘야 하는 인증 코드 값이다.

3. code 값을 추출해서 body에 담아 다음 URL로 로그인 API 요청을 보낸다.
```
URL : 서버주소/api/auth/login

body 형식
{
	"oauthProvider" : "google",
	"code" : "4/0ATx3LY5-FlsU29WKRMwYGMyjrJtk9SY1pbitnI2L1x14SIjR65MV27LG7sPUXThT94wB5A"
}

```

4. 앞선 로그인 요청이 성공하게 되면 access token과 refresh token을 발급받게 된다. access token의 유효 기간은 1시간이며 refresh token의 유효기간은 2주일이다. access token은 프론트 단에서 로컬 스토리지에 보관해두고 인가가 필요한 기능을 수행하는 API 호출 시 Authoriaztion 헤더에 Bearer 형식으로 담아 보내면 된다.

```
Authorization : Bearer "accessToken"
```

5. refresh token은 로그인이 성공했을 시 서버단에서 쿠키에 저장하도록 구현했습니다. 따라서 리프레시 토큰이 만료되지 않는 이상 accessToken이 만료되었을 때는 프론트 단에서 `서버주소/api/auth/refresh` 로 요청을 주면 정상적으로 accessToken과 refreshToken이 재발급된다. 새롭게 발급받은 accessToken을 다시 로컬 스토리지에 보관해서 꺼내 사용하면 된다.

6. 로그아웃 요청은 `서버주소/api/auth/logout`을 통해 수행할 수 있다.

7. 앞선 과정을 거쳐 Oauth 로그인을 최초로 수행한 사용자에 대한 정보는 멤버 관련 API를 사용해 조회하거나 수정할 수 있다.
