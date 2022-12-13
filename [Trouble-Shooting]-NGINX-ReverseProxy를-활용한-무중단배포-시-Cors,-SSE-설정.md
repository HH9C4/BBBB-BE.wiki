`문제상황` : Nginx를 활용해 무중단배포를 진행하였는데, CORS 오류 및 SSE 연결이 되지 않는 문제가 발생

`해결방안` :  

✔ CORS 오류 : Nginx 설정 파일에  Access-Control-Allow-Origin ‘https://www.boombiboombi.com/’ 추가 → preflight는 통과가 되는데 메인 요청이 여전히 CORS 오류 → nginx 도입 전 Https 통신을 위한 keyStore 파일이 저장되어 있었음을 깨닳음 →  application.yml에 server:ssl:enabled: ' false 추가하여 중복된 인증서 문제를 해결

✔ SSE연결 오류 : Nginx는 기본적으로 Upstream 요청시에 HTTP/1.0버전을 사용한다는 것을 확인 → HTTP/1.1은 지속연결이 기본이기 때문에 헤더를 따로 설정해줄 필요가 없지만, Nginx에서 백엔드 WAS로 요청을 보낼때에는 HTTP/1.0을 사용하고 `Connection: close` 헤더를 사용하게 됨 → Nginx 설정 파일에 HTTP 1.1 , proxy_buffering off; , proxy_cache off;, chunked_transfer_encoding off; 를 추가 →  웹소켓에 문제가 생김 -> Location을 나누어서 설정하여 sse연결 요청에 대해서만 헤더에 위의 구문을 추가하도록 조치하여 해결
