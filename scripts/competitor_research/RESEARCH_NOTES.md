# 주간 리서치 노트 — 2026-11-23

## 네트워크 상황 (10주 연속 동일 패턴 재확인)

이번 주도 세션 egress 정책이 브랜드 공식 도메인과 vogue.com을 포함한
외부 일반 도메인을 전반적으로 차단했다. 확인한 내용:

- `WebFetch https://www.aloyoga.com/ko-kr` → `getaddrinfo ENOTFOUND`
- `WebFetch https://www.uniqlo.com/us/en/products/E465185-000/00` →
  `getaddrinfo ENOTFOUND` (지시사항대로 Uniqlo는 한 번만 재시도)
- `curl https://www.aloyoga.com/ko-kr` → 연결 실패(HTTP 코드 000)
- 프록시 상태(`$HTTPS_PROXY/__agentproxy/status`)의 `recentRelayFailures`
  로그에서 `www.aloyoga.com:443`에 대해 게이트웨이가 `403`(정책 차단)으로
  CONNECT를 거부한 것을 확인 — 애플리케이션 레벨 봇 차단이 아니라
  네트워크 egress 정책 차단이므로 헤드리스 브라우저(Playwright)로도
  우회되지 않는다. 따라서 이번 주도 `npm install playwright`는 시도하지
  않았고, `git status`로 `package.json`/`package-lock.json` 변경 없음을
  확인했다.

Task 1·2 전부 `WebSearch` 결과만으로 조사했다. `WebFetch`/직접 `curl`은
브랜드 도메인·vogue.com에서 전혀 성공하지 않았다.

## 브랜드별 결과

| 브랜드 | 상태 | 캡처 수 | 실측(cm) 있음 | fit 설명만 | 설명 없음 | 비고 |
|---|---|---|---|---|---|---|
| Alo Yoga | WebSearch 대체 | 5 (남3/여2) | 0 | 5 | 0 | 남성: Energy Crew Shirt(Backcountry, Slim fit crew), Tranquility T-Shirt LS(Regular-fit crew, 재확인), Idol Long Sleeve Performance Tee(Equinox, Slim/relaxed fit). 여성: Lithe Tee(Oversized, high-low), Echo Tee(Cropped, relaxed, muscle-tee 지향) |
| Lululemon | WebSearch 대체 | 5 (남2/여3) | 0 | 5 | 0 | 상품 상세는 Cloudflare 봇 체크로 여전히 열람 불가, 공식 카테고리/상품 페이지 스니펫으로 확인. 남성 Everyday Cotton-Blend Classic T-Shirt(Classic Fit), Heavyweight Cotton Jersey T-Shirt(Relaxed Fit). 여성 Classic Jersey Tee(Classic Fit, Hip Length), Forever Favourite Tee(Relaxed Fit, Bum-Covering Length), Going Steady Tee(Oversized Fit, Bum-Covering Length, 신규 확인) |
| Uniqlo | WebSearch 대체 | 4 (남2/여2) | 0 | 4 | 0 | 직접 접근 재시도 1회(Access Denied/DNS 차단) 후 중단. 남성 AIRism Cotton Oversized Crew Neck T-Shirt(E465185, Oversized)·U Crew Neck T-Shirt(E422992, Regular Fit, 지난주 재확인치 유지). 여성 AIRism Relaxed T-Shirt(E474415, Relaxed/Oversized hip-length)·AIRism Cotton Relaxed Long T-shirt(말레이시아 카테고리 페이지, Relaxed fit, 신규 확인) |
| Vuori | WebSearch 대체 | 5 (남2/여3) | 0 | 5 | 0 | 공식 `vuoriclothing.com` 상품 상세 URL 다수 재확인/신규 확인. 남성 Heavyweight Cotton Tee·Strato Tech Tee(모두 Relaxed Fit). 여성 Everyday Cotton Stretch Relaxed Tee(Relaxed, high hip), Short Sleeve Heavyweight Cotton Relaxed Tee(Relaxed, hip), Energy Classic Tee(relaxed-fit style, 신규 확인) |
| On Running | WebSearch 대체 | 3 (남2/여1) | 0 | 3 | 0 | 공식 `on.com` 상품 URL 재확인. Run-T 남/여 모두 Fit Regular. Performance-T(남, 스웨덴 공식 페이지에 "Fit: Close" 명시, 신규 확인) — 리테일러 설명은 slim/relaxed로 엇갈려 공식 페이지 표기만 `fitRaw`에 채택 |
| Aritzia (참고용) | WebSearch 대체 | 4 (전부 여성) | 0 | 4 | 0 | 경쟁사 아님, 별도 파일(`reference_brand_aritzia_draft.json`). Key Cotton Thessa T-Shirt(Boxy, relaxed)·Aro T-Shirt(Oversized, dropped shoulders)·Foundation BF T-Shirt(Oversized, ribbed crew)·Tour T-Shirt(Boxy, dropped shoulders) |

**실측(cm) 스펙이 있는 항목: 0건 / 전체 26건(경쟁사 22건 + Aritzia 4건).**
이번 주도 사이즈 차트 테이블을 한 페이지도 직접 열람하지 못했으므로
(`WebFetch`·`curl` 모두 egress 정책으로 전면 차단), draft에는 숫자
스펙(`spec`)을 전혀 채우지 않았다 — 하드 룰 준수. WebSearch 결과에
"220 GSM", "29인치 바디 렝스" 같은 수치가 간헐적으로 등장했지만, 이는
사이즈 차트 테이블이 아니라 소재 중량(GSM)·단일 바디 렝스 표기에서
나온 값이라 `spec`에 넣지 않고 제외했다. "모델 착용 사이즈/키" 캘아웃
(예: On Run-T 모델 184cm/사이즈 M)도 전혀 수치로 환산하지 않았다.
`fitRaw`는 브랜드 공식 페이지 본문이나 리테일러 상세페이지가 명시적으로
인용한 fit 용어(예: "Regular Fit", "Slim Fit", "Relaxed Fit, Hip Length",
"Oversized Fit")가 있을 때만 채웠다.

## Task 1 메모

이번 주 Vogue 대체 트렌드 조사(`vogue_trend_summary.md`)에서는
NET-A-PORTER·W Magazine이 공통적으로 슬림/테일러드 복귀를 보도했고,
Vogue Singapore는 디올·프라다 SS27 남성복에도 루즈한 스트리트웨어
실루엣이 여전히 견고하다고 지적했다. Task 2에서 확인한 실제 경쟁사
판매 제품은 여전히 Relaxed/Oversized 비중이 높아(Alo 여성, Lululemon
Going Steady Tee, Vuori 전체, Aritzia 전반), 런웨이 보도와 리테일
매대 사이의 시차가 이번 주도 유지된다.

## 중요 — 데이터 반영 전 필수 검토

`src/data/marketEntries.json`은 수작업으로 큐레이션된 프로덕션 데이터다.
이 draft(`brand_products_draft.json`, `reference_brand_aritzia_draft.json`)의
숫자/문구를 그 어떤 것도 리뷰 없이 머지해서는 안 된다. 과거 한 번,
검토되지 않은 수작업 입력에서 경쟁사 숄더 치수가 `3832cm`로 오타가 나
대시보드에 눈에 띄는 버그가 발생한 사례가 있었다 — 이번 draft도 동일한
위험을 피하기 위해 사람 검토를 거쳐야 한다.
