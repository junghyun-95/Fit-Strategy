# Vogue/Runway 트렌드 요약 — 2026-11-23

> vogue.com은 이번 주도 WebFetch 시도 시 도메인 레벨로 차단되어(과거
> 10주 연속 재확인된 패턴과 동일) 재시도하지 않았다. 브랜드 공식 도메인
> (aloyoga.com, uniqlo.com 등) 역시 `getaddrinfo ENOTFOUND`로 차단되었고,
> 프록시 상태(`$HTTPS_PROXY/__agentproxy/status`)의 `recentRelayFailures`
> 로그에서 `www.aloyoga.com:443` 연결이 게이트웨이로부터 `403`(정책
> 차단)으로 거부된 것을 확인했다 — 이는 Cloudflare/Akamai 같은
> 애플리케이션 레벨 봇 차단이 아니라 세션 네트워크 egress 정책 차단이므로
> 헤드리스 브라우저로도 우회되지 않는다. 따라서 Playwright 설치는
> 시도하지 않았다. Task 1·2 전부 WebSearch로만 진행했다.

이번 주 보도는 FW26 런웨이에서 슬림/테일러드 복귀가 우세하다는
흐름을 재확인했다. [NET-A-PORTER](https://www.net-a-porter.com/en-us/porter/article-c99dca08ba956cfc/fashion/art-of-style/fw26-fashion-trends)는
바이어 임원 인용으로 "슬림 테일러링과 구조화된 실루엣이 런웨이를
지배했다"며 뉴욕타임스의 "오버사이즈는 끝났다" 평가를 재인용했다.
[W Magazine](https://wmagazine.com/fashion/fall-2026-fashion-trends)도
생로랑·구찌·톰포드에서 슬림한 테일러드 수트가 등장했다고 짚었지만,
아우터만은 과장된 숄더 라인이 예외적으로 유지됐다고 밝혔다. 다만
[Vogue Singapore](https://vogue.sg/schlubby-shirt-summer/)는 디올·
프라다 SS27 남성복에 슬림 룩이 등장했음에도 루즈한 스트리트웨어
실루엣이 여전히 견고하다고 짚었다. Task 2 경쟁사 티셔츠(Alo Lithe
Tee, Lululemon Going Steady Tee, Vuori Relaxed 라인, Aritzia Aro/
Foundation BF)도 Oversized·Relaxed 비중이 높아, 런웨이와 매대 사이
시차가 이번 주도 이어진다.
