`문제상황` : 토큰시간을 3초로 짧게하여 테스트를 하던 도중 인증(토큰)이 필요 없는 정보페이지에 진입했을 때 요청에 대한 결과를 받아오지 못하고 reissue 로직을 탐 (header에 유효하지 않은 Authorization이 들어옴)

`해결방안` : Security에서 antmatchers를 허용하더라도 토큰의 키값이 들어오게되면 일단 검증로직을 탐 (filter의 토큰 검증 조건이 토큰이 있을 시 였기 때문) → 유효하지 않은 상태의 토큰을 사용하여 인증객체(SecurityContext의 Authentication객체)를 필요로 하지 않는 요청을 보냈을 때도 필터에서 검증을 하고 Exception을 발생시킴 →  인증이 필요없는 uri로 들어오는 경우 검증을 하지 않도록 수정해야 했음
→ customFilter에서 HttpservletRequest 객체를 통해 uri를 확인할 수 있다는 걸 알게 됨 → 로그인이 필요없는 요청에 대해서는 검증을 하지 않도록 수정하여 해결함.