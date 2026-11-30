# 주간 리서치 노트 — 2026-11-30

## 네트워크 상황 (11주 연속 동일 패턴 재확인)

이번 주도 세션 egress 정책이 브랜드 공식 도메인과 vogue.com을 포함한
외부 일반 도메인을 전반적으로 차단했다. 확인한 내용:

- `WebFetch https://www.aloyoga.com/ko-kr` → `getaddrinfo ENOTFOUND`
  (지시사항대로 "한 번만 확인" 후 나머지 4개 브랜드는 추가 WebFetch
  재시도 없이 바로 WebSearch로 전환).
- 프록시 상태 점검(`curl $HTTPS_PROXY/__agentproxy/status`)은 이번 주
  세션 권한 정책(Unauthorized Access)에 의해 거부되어 직접 확인하지
  못했지만, DNS 단계에서 실패하는 `ENOTFOUND` 패턴은 지난 10주와
  동일하며 애플리케이션 레벨 봇 차단(Cloudflare/Akamai)이 아니라
  세션 네트워크 egress 정책 차단으로 보인다 — 따라서 헤드리스
  브라우저(Playwright)로도 우회되지 않을 것으로 판단해 설치를
  시도하지 않았다. `git status`로 `package.json`/`package-lock.json`
  변경 없음을 확인했다.
- 이 세션은 무인(스케줄) 실행이라 네트워크 허용 목록 확장을 사람에게
  즉시 승인받을 수 없어, 환경 설정 변경 제안은 하지 않고 과거 10주와
  동일하게 WebSearch 대체 조사로 진행했다.

Task 1·2 전부 `WebSearch` 결과만으로 조사했다. `WebFetch`/직접 접속은
이번 주도 브랜드 도메인·vogue.com에서 전혀 성공하지 않았다.

## 브랜드별 결과

| 브랜드 | 상태 | 캡처 수 | 실측(cm) 있음 | fit 설명만 | 설명 없음 | 비고 |
|---|---|---|---|---|---|---|
| Alo Yoga | WebSearch 대체 | 5 (남3/여2) | 0 | 5 | 0 | 남성: Energy Crew Shirt(Slim, raglan), Tranquility LS Tee(Regular-fit crew), Triumph Crew-Neck Tee(Regular, tri-blend, 신규 확인). 여성: Lithe Tee(Oversized, high-low), Echo Tee(Cropped, relaxed muscle-tee) |
| Lululemon | WebSearch 대체 | 5 (남2/여3) | 0 | 5 | 0 | 상품 상세는 Cloudflare 봇 체크로 여전히 열람 불가, 카테고리/상품 메타 스니펫으로 확인. 남성 Everyday Cotton-Blend Classic Tee(Classic Fit), Heavyweight Cotton Oversized Tee(Oversized, 신규 확인). 여성 Going Steady Tee(Oversized), All Yours Cotton Tee(Relaxed, Hip Length, 신규 확인), Classic Jersey Tee(Classic Fit) |
| Uniqlo | WebSearch 대체 | 4 (남2/여2) | 0 | 4 | 0 | 직접 접근 재시도는 하지 않고(지난주까지 Access Denied/DNS 차단 반복 확인됨) WebSearch로만 진행. 남성 AIRism Cotton Oversized Crew Neck Tee(E465185, Oversized)·U Crew Neck Tee(E422992, 페이지별로 "Regular"와 "Relaxed Fit Heavyweight"가 상충 — fitRaw에 상충 사실 명시). 여성 AIRism Cotton Tee(E465755, Relaxed, 신규 확인)·AIRism Cotton Striped Tee(E480054, Relaxed+사이드슬릿, 신규 확인) |
| Vuori | WebSearch 대체 | 5 (남2/여3) | 0 | 5 | 0 | 공식 `vuoriclothing.com` 상품 상세 URL 다수 확인. 남성 Heavyweight Cotton Tee·Strato Tech Tee(모두 Relaxed Fit). 여성 Energy Classic Tee(Relaxed, high hip — 일부 리테일러는 "Oversized"로 상충 표기, fitRaw에 명시), Everyday Cotton Stretch Relaxed Tee, Short Sleeve Heavyweight Cotton Relaxed Tee |
| On Running | WebSearch 대체 | 3 (남2/여1) | 0 | 3 | 0 | 공식 `on.com` 상품 URL 확인. Run-T 남/여 모두 Fit Regular. Performance-T(남)는 공식 페이지 "Fit: Close" vs 리테일러 리뷰의 "슬림+밑단 플로이니스" 서술이 상충 — fitRaw에 상충 사실 명시 |
| Aritzia (참고용) | WebSearch 대체 | 4 (전부 여성) | 0 | 4 | 0 | 경쟁사 아님, 별도 파일(`reference_brand_aritzia_draft.json`). Key Cotton Thessa T-Shirt(Boxy, relaxed)·Aro T-Shirt(Oversized, dropped shoulders)·InterLock Cotton Caveat T-Shirt(Boatneck, oversized)·Brightside T-Shirt(Oversized, raw-cut hem) |

**실측(cm) 스펙이 있는 항목: 0건 / 전체 26건(경쟁사 22건 + Aritzia 4건).**
이번 주도 사이즈 차트 테이블을 한 페이지도 직접 열람하지 못했으므로
(`WebFetch` 전면 차단), draft에는 숫자 스펙(`spec`)을 전혀 채우지
않았다 — 하드 룰 준수. WebSearch 결과에 "220 GSM", "29인치/28.5인치
바디 렝스" 같은 수치가 간헐적으로 등장했지만(Vuori 제품 페이지), 이는
사이즈 차트 테이블이 아니라 단일 치수 표기·소재 중량이라 `spec`에
넣지 않고 제외했다. "모델 착용 사이즈/키" 캘아웃(예: Alo Triumph Tee
모델 188cm/사이즈 M)도 전혀 수치로 환산하지 않았다.
`fitRaw`는 브랜드 공식 페이지 또는 리테일러 상세페이지가 명시적으로
인용한 fit 용어가 있을 때만 채웠고, 동일 제품에 대해 소스 간 fit
표기가 상충하는 경우(Uniqlo U Crew Neck Tee, Vuori Energy Classic
Tee, On Performance-T)는 상충 내용을 `fitRaw` 문자열에 그대로 남겨
추후 검토자가 판단하도록 했다.

## Task 1 메모

이번 주 Vogue 대체 트렌드 조사(`vogue_trend_summary.md`)에서는
NET-A-PORTER·W Magazine이 슬림/테일러드 복귀를 보도했지만, Flannels·
Who What Wear는 오버사이즈 블레이저·과장된 볼륨이 여전히 널리
나타난다고 짚어 양극화 양상을 보였다. Task 2에서 확인한 실제 경쟁사
판매 티셔츠는 여전히 Relaxed/Oversized 비중이 높아(Alo Lithe Tee,
Lululemon Going Steady/Heavyweight Oversized Tee, Vuori Relaxed
라인 전체, Aritzia Aro/Brightside), 런웨이 테일러링 보도와 리테일
매대 사이의 시차가 이번 주도 유지된다.

## 중요 — 데이터 반영 전 필수 검토

`src/data/marketEntries.json`은 수작업으로 큐레이션된 프로덕션 데이터다.
이 draft(`brand_products_draft.json`, `reference_brand_aritzia_draft.json`)의
숫자/문구를 그 어떤 것도 리뷰 없이 머지해서는 안 된다. 과거 한 번,
검토되지 않은 수작업 입력에서 경쟁사 숄더 치수가 `3832cm`로 오타가 나
대시보드에 눈에 띄는 버그가 발생한 사례가 있었다 — 이번 draft도 동일한
위험을 피하기 위해 사람 검토를 거쳐야 한다.
