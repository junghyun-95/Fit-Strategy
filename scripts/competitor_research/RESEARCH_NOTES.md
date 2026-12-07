# 주간 리서치 노트 — 2026-12-07

## 네트워크 상황 (12주 연속 동일 패턴 재확인)

이번 주도 세션 egress 정책이 브랜드 공식 도메인과 vogue.com을 포함한
외부 일반 도메인을 전반적으로 차단했다.

- `WebFetch https://www.aloyoga.com/ko-kr` → `getaddrinfo ENOTFOUND`
  (지시사항대로 "한 번만 확인" 후 나머지 4개 브랜드는 추가 WebFetch
  재시도 없이 바로 WebSearch로 전환).
- DNS 단계에서 실패하는 `ENOTFOUND` 패턴은 지난 11주와 동일하며,
  애플리케이션 레벨 봇 차단(Cloudflare/Akamai)이 아니라 세션 네트워크
  egress 정책 차단으로 보인다 — 따라서 헤드리스 브라우저(Playwright)로도
  우회되지 않을 것으로 판단해 설치를 시도하지 않았다. `git status`로
  `package.json`/`package-lock.json` 변경 없음을 확인했다.
- 이 세션은 무인(스케줄) 실행이라 네트워크 허용 목록 확장을 사람에게
  즉시 승인받을 수 없어, 환경 설정 변경 제안은 하지 않고 과거 11주와
  동일하게 WebSearch 대체 조사로 진행했다.

Task 1·2 전부 `WebSearch` 결과만으로 조사했다. `WebFetch`/직접 접속은
이번 주도 브랜드 도메인·vogue.com에서 전혀 성공하지 않았다.

## 브랜드별 결과

| 브랜드 | 상태 | 캡처 수 | 실측(cm) 있음 | fit 설명만 | 설명 없음 | 비고 |
|---|---|---|---|---|---|---|
| Alo Yoga | WebSearch 대체 | 5 (남3/여2) | 0 | 5 | 0 | 남성: Energy Crew Shirt(Slim, raglan), Tranquility LS Tee(Regular-fit crew), Triumph Crew-Neck Tee(Regular, tri-blend). 여성: Lithe Tee(Oversized, drop-back hem, 현재 sold out), Echo Tee(Cropped muscle-tee, 현재 sold out) |
| Lululemon | WebSearch 대체 | 5 (남2/여3) | 0 | 5 | 0 | 상품 상세는 여전히 봇 체크 가능성이 있어 카테고리/상품 메타 스니펫으로 확인. 남성 Organic Cotton Classic-Fit Tee(Classic Fit), Heavyweight Cotton Jersey Tee(Relaxed). 여성 Going Steady Tee(Oversized), All Yours Tee(Loose/large-side 리뷰), Classic Jersey Tee(Classic Fit) |
| Uniqlo | WebSearch 대체 | 4 (남2/여2) | 0 | 4 | 0 | 직접 접근 재시도는 하지 않고 WebSearch로만 진행. 남성 AIRism Cotton Oversized Crew Neck Tee(E465185, Oversized, 전세계 베스트셀러)·U Crew Neck Tee(E422992, Fit: Regular). 여성 AIRism Cotton Tee(E465755, 페이지별로 "Relaxed"와 "classic regular silhouette"가 상충 — fitRaw에 상충 사실 명시)·AIRism Cotton Tee Stripes(E480054, Relaxed+사이드슬릿+비대칭 헴) |
| Vuori | WebSearch 대체 | 5 (남2/여3) | 0 | 5 | 0 | 공식 `vuoriclothing.com` 상품 상세 URL 다수 확인. 남성 Heavyweight Cotton Tee(Relaxed Fit), Strato Tech Tee(기본 버전 "modern athletic fit" vs 별도 판매되는 "Relaxed Fit" 버전이 상충하지 않고 별도 SKU로 공존 — fitRaw에 명시). 여성 Energy Tee(Oversized), Maven Oversized Tee(Oversized), Everyday Cotton Stretch Relaxed Tee(Relaxed) |
| On Running | WebSearch 대체 | 4 (남2/여2) | 0 | 4 | 0 | 공식 `on.com` 상품 URL 확인. Run-T 남/여 모두 Fit: Regular. Performance-T 남성은 공식 페이지 다수가 "Fit: Close"로 표기하나 Galaxus(2026년 리스팅)는 "Regular fit"으로 상충 표기 — fitRaw에 상충 사실 명시. Performance-T 여성은 "Fit: Close"로 일관 |
| Aritzia (참고용) | WebSearch 대체 | 5 (전부 여성) | 0 | 5 | 0 | 경쟁사 아님, 별도 파일(`reference_brand_aritzia_draft.json`). Key Cotton Thessa Tee(Boxy, relaxed)·Aro Tee(Oversized, dropped shoulders)·InterLock Cotton Caveat Tee(Boatneck, oversized)·Brightside Tee(Oversized, raw-cut hem)·SoftBound Position Tee(Oversized, scoopneck) |

**실측(cm) 스펙이 있는 항목: 0건 / 전체 28건(경쟁사 23건 + Aritzia 5건).**
이번 주도 사이즈 차트 테이블을 한 페이지도 직접 열람하지 못했으므로
(`WebFetch` 전면 차단), draft에는 숫자 스펙(`spec`)을 전혀 채우지
않았다 — 하드 룰 준수. WebSearch 결과에 "29인치/28.5인치 바디 렝스",
"220 GSM" 같은 수치가 간헐적으로 등장했지만(Vuori 제품 페이지), 이는
사이즈 차트 테이블이 아니라 단일 치수 표기·소재 중량이라 `spec`에
넣지 않고 제외했다. "모델 185cm, 사이즈 M 착용" 같은 캘아웃(On Running
Run-T)도 전혀 수치로 환산하지 않았다.
`fitRaw`는 브랜드 공식 페이지 또는 리테일러 상세페이지가 명시적으로
인용한 fit 용어가 있을 때만 채웠고, 동일 제품에 대해 소스 간 fit
표기가 상충하는 경우(Uniqlo AIRism Cotton Tee E465755, On Running
Performance-T 남성)는 상충 내용을 `fitRaw` 문자열에 그대로 남겨 추후
검토자가 판단하도록 했다.

## Task 1 메모

이번 주 Vogue 대체 트렌드 조사(`vogue_trend_summary.md`)에서는
NET-A-PORTER가 슬림/테일러드 복귀("오버사이즈는 끝났다")를 보도했지만,
Who What Wear는 볼륨이 예상 밖의 부위(허벅지·허리)에서 여전히 나타난다고
짚어 양극화 양상을 보였다. Task 2에서 확인한 실제 경쟁사 판매
티셔츠는 여전히 Relaxed/Oversized 비중이 높아(Lululemon Going Steady,
Uniqlo AIRism Cotton Oversized Crew Neck, Vuori Energy/Maven Tee,
Aritzia Aro/Brightside/SoftBound Position), 런웨이의 슬림 복귀 보도와
리테일 매대(라이프스타일 캐주얼 카테고리) 사이의 시차가 이번 주도
유지된다. 반면 퍼포먼스 카테고리(On Running)는 Regular/Close 핏을
유지해 카테고리별 분기가 뚜렷하다.

## 중요 — 데이터 반영 전 필수 검토

`src/data/marketEntries.json`은 수작업으로 큐레이션된 프로덕션 데이터다.
이 draft(`brand_products_draft.json`, `reference_brand_aritzia_draft.json`)의
숫자/문구를 그 어떤 것도 리뷰 없이 머지해서는 안 된다. 과거 한 번,
검토되지 않은 수작업 입력에서 경쟁사 숄더 치수가 `3832cm`로 오타가 나
대시보드에 눈에 띄는 버그가 발생한 사례가 있었다 — 이번 draft도 동일한
위험을 피하기 위해 사람 검토를 거쳐야 한다.
