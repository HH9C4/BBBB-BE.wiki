## ✨ Boombi Boombi project login process
붐비붐비 프로젝트의 로그인은 JWT토큰과 Spring Security, Redis를 활용하여 구현하였다.

Access Token의 경우 키 값을 Authorization으로 지정하였으며 두 토큰 모두 Bearer를 붙여 통신하였다.

Access Token의 만료시간은 24h, Refresh Token의 경우 7days이다.

Access Token은 DB에 저장하지 않으며, Refresh Token은 Redis에 저장한다.

## ✨ Our discussion
사용자의 access token이 만료되었을 시 올바른 Token 재발급 방식을 고민하였다. 

프로젝트마다 구현하는 사람마다 견해가 다르고 재발급해주는 방식이 달라 오랜시간 고민했다.

우리가 생각했던 토큰재발급 방식은 다음과 같다.
1. accessToken과 refreshToken을 함께 주고 받으며 accessToken 만료 시 refreshToken을 검증하여 accessToken을 재발급 해주는 과정을 Filter단에서 진행하는 방식. 이 때 탈취 등의 위험으로 부터 대안책으로 refreshToken도 함께 재발급 해주고 DB저장되어있는 refreshToken 역시 재발급을 진행한다.

2. 로그인 시 accessToken과 refreshToken을 발급 하여 통신시에는 accessToken만 주고 받으며 재발급하는 api를 따로 둠으로써 accessToken 만료 시 해당 api로 refreshToken과 함께 요청을 보내게끔 (프론트 단에서) 하여 재발급 해주는 방식. refresh token은 재발급하지 않는다.

3. 로그인 시 accessToken과 refreshToken을 발급 하여 통신시에는 accessToken만 주고 받으며 accessToken 만료 시 로그인 요청 alert을 띄워 로그인을 유도하는 방식

## ✨ Reissue Process
위의 세 가지 방식중 우리 프로젝트에 적용한 reissue process는 **2번**이다.

1번의 경우 refresh token을 함께 주고 받는 것은 굳이 주고 받을 필요가 없을 뿐 더러 refresh token 탈취의 위험이 크다. Access Token 만료 시 재발급을 해주는 과정에서 Refresh Token이 만료되었다면 재로그인을 유도하는 것이 보안적으로 안전하다.

3번의 경우 Access Token 만료시에 바로 로그인을 유도한다면 Refresh Token의 존재이유의 타당성이 떨어지고, 유저입장에서 너무 자주 로그인을 해야하기 때문에 불편함을 느낄 수 있고, 이는 유저 이탈을 야기한다.

따라서 우리는 2번의 방법으로 Access Token이 만료되면, 만료되었다는 에러코드와 메세지를 front에게 전달하고 front는 에러코드를 interceptor로 catch하여 refresh token을 reissue api로 전송한다. 전송받은 api를 redis에서 조회하여 토큰이 존재하는지, 유효한 토큰인지를 확인하고 유효하다면 Access Token을 재발급해준다. 만료시간이 지났거나 유효하지 않은 Refresh Token인 경우에는 401 error를 전달하고, 프론트는 유저에게 재로그인을 요청한다.
