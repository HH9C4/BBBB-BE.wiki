`문제상황` : Nginx를 활용해 무중단배포를 진행하였는데, CORS 오류 및 SSE 연결이 되지 않는 문제가 발생

`해결방안` :  

NGINX를 도입한 이후 Allow Origin을 설정하여 프리플라이트 요청은 성공했으나 메인요청에서 오류가 발생했다. NGINX 도입 전 Https 통신을 위해 사용한 SSL인증서와 중복되어 충돌되는 문제임을 깨닫고 기존 keystore파일을 비활성화 하여 해결하였습니다.
SSE 연결의 경우, Nginx 의 업스트림 요청이 http 1.0 버전을 사용함에 따라, 추가적인 헤더설정이 필요하다는 사실을 알게 되었다. 따라서 프로토콜을 http 1.1로 설정하고 설정 파일에 proxy_buffering off; , proxy_cache off;, chunked_transfer_encoding off; 를 추가 하여 SSE 연결 문제를 해결하였습니다.
그러나 위 설정이 웹소캣 연결 시 문제를 야기하여 socket 요청과 분리하여 SSE 구독요청에 대해서만 적용되도록 처리하여 해결하였습니다.

✔ CORS 오류 : Nginx 설정 파일에  Access-Control-Allow-Origin ‘https://www.boombiboombi.com/’ 추가 → preflight는 통과가 되는데 메인 요청이 여전히 CORS 오류 → nginx 도입 전 Https 통신을 위한 keyStore 파일이 저장되어 있었음을 깨달음 →  application.yml에 server:ssl:enabled: ' false 추가하여 중복된 인증서 문제를 해결

✔ SSE연결 오류 : Nginx는 기본적으로 Upstream 요청시에 HTTP/1.0버전을 사용한다는 것을 확인 → HTTP/1.1은 지속연결이 기본이기 때문에 헤더를 따로 설정해줄 필요가 없지만, Nginx에서 백엔드 WAS로 요청을 보낼때에는 HTTP/1.0을 사용하고 `Connection: close` 헤더를 사용하게 됨 → Nginx 설정 파일에 HTTP 1.1 , proxy_buffering off; , proxy_cache off;, chunked_transfer_encoding off; 를 추가 →  웹소켓에 문제가 생김 -> Location을 나누어서 설정하여 sse연결 요청에 대해서만 헤더에 위의 구문을 추가하도록 조치하여 해결
