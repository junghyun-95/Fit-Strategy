# 주간 리서치 노트 — 2026-12-14

## 네트워크 상황 (13주 연속 동일 패턴 재확인)

이번 주도 세션 egress 정책이 외부 도메인 전체를 차단했다. 이번 주는
범위를 넓혀 아래 도메인을 전부 한 번씩 `WebFetch`로 테스트했고, 전부
동일하게 `getaddrinfo ENOTFOUND`로 실패했다:

- `www.aloyoga.com`, `www.lululemon.co.kr`, `www.uniqlo.com`,
  `vuoriclothing.com`, `www.on.com`, `www.aritzia.com` (경쟁사/참고
  브랜드 5+1곳 전부)
- `www.vogue.com`
- `www.whowhatwear.com`, `www.marieclaire.com` (Task 1 기사 원문
  확인용으로 시도한 비-Vogue 매체 2곳도 동일하게 차단)

전부 DNS 단계(`ENOTFOUND`)에서 실패했고, 애플리케이션 레벨 봇 차단
(Cloudflare/Akamai 챌린지)이 아니라 이 세션의 네트워크 egress 정책
차단으로 재확인된다. DNS가 막히면 헤드리스 브라우저(Playwright)로도
우회되지 않으므로 이번 주도 Playwright 설치는 시도하지 않았다.
`git status`로 `package.json`/`package-lock.json`에 변경이 없음을
확인했다(변경 없음 — 애초에 설치 시도 자체를 하지 않았음).

이 세션은 무인(스케줄) 실행이라 네트워크 허용 목록 확장을 사람에게
즉시 승인받을 수 없어, 환경 설정 변경 제안은 하지 않고 과거 12주와
동일하게 전체 `WebSearch` 결과(검색 스니펫)만으로 Task 1·2를
진행했다. `WebFetch`/직접 접속은 이번 주도 테스트한 모든 외부
도메인에서 전혀 성공하지 않았다.

## 브랜드별 결과

| 브랜드 | 상태 | 캡처 수 | 실측(cm) 있음 | fit 설명만 | 설명 없음 | 비고 |
|---|---|---|---|---|---|---|
| Alo Yoga | WebSearch 대체 | 5 (남3/여2) | 0 | 5 | 0 | 남성: Energy Crew Shirt(Slim, raglan), Conquer Reform T-Shirt(Regular, sueded jersey — 모델 188cm/M 착용 캘아웃은 치수 아님), Idol Performance Tee(Slim, true to size). 여성: Lithe Tee(Oversized, drop-back hem), Echo Tee(Cropped, relaxed, curved hem) |
| Lululemon | WebSearch 대체 | 5 (남3/여2) | 0 | 5 | 0 | 상품 상세 페이지는 여전히 봇 체크 가능성이 있어(과거 노트) 카테고리/상품 메타 스니펫으로 확인. 남성 Classic Jersey Tee(Classic Fit, Hip Length), Heavyweight Cotton Oversized Tee(Oversized, Bum-Covering Length), Organic Cotton Classic-Fit Tee(Classic Fit). 여성 Going Steady Tee(Oversized, Bum-Covering Length), All Yours Cotton Tee(Relaxed, Hip Length) |
| Uniqlo | WebSearch 대체, 캡처 수 적음 | 3 (남2/여1) | 0 | 3 | 0 | 과거 노트대로 직접 접근은 1회만 시도 후 WebSearch로 전환. 남성 AIRism Cotton Oversized Crew Neck Tee(E465185, Oversized, 글로벌 베스트셀러 — 산정기간은 리전 페이지마다 다르게 표기됨)·U Crew Neck Tee(E422992, Fit: Regular). 여성 AIRism Cotton Tee(E465755)는 미국 페이지 자체가 "Fit: Relaxed" 라벨과 "classic regular shape" 설명문이 상충하고, 캐나다/필리핀 리스팅은 같은 라인을 wide/boxy+side slits로 다르게 설명 — 동일 제품인지 확정 못해 상충 사실만 fitRaw에 기록. 여성 아이템을 1건만 확보해 캡처 수가 예년보다 적음 |
| Vuori | WebSearch 대체 | 4 (남2/여2) | 0 | 4 | 0 | 공식 `vuoriclothing.com` 상품 상세 URL 다수 확인. 남성 Heavyweight Tee(Relaxed Fit, 220GSM organic cotton), Strato Tech Tee(신규 Relaxed Fit SKU). 여성 Maven Oversized Tee(Oversized, Modal Tencel), Energy Long T-Shirt(REI "oversize tee" / Simons "loose t-shirt" — 리테일러 표기만 확인, 공식 페이지 직접 열람은 못함) |
| On Running | WebSearch 대체, 캡처 수 적음 | 2 (남1/여1) | 0 | 2 | 0 | 공식 `on.com`/리테일러 Performance-T 페이지만 신뢰도 있게 확인(Fit: Close/tight, 남/여 모두). Run-T는 이번 주 검색에서 남/여 제품 상세 페이지를 명확히 특정하지 못해(핏 용어도 확인 안 됨) 하드 룰에 따라 draft에서 제외 — 다음 주 재시도 필요 |
| Aritzia (참고용) | WebSearch 대체 | 4 (전부 여성) | 0 | 4 | 0 | 경쟁사 아님, 별도 파일(`reference_brand_aritzia_draft.json`). Brightside Tee(Oversized, raw-cut hem)·Aro Tee(Oversized, dropped shoulders)·Key Cotton Thessa Tee(Boxy, relaxed)·SoftBound Position Tee(Oversized, scoopneck) |

**실측(cm) 스펙이 있는 항목: 0건 / 전체 23건(경쟁사 19건 + Aritzia 4건).**
이번 주도 사이즈 차트 테이블을 한 페이지도 직접 열람하지 못했으므로
(`WebFetch` 전면 차단), draft에는 숫자 스펙(`spec`)을 전혀 채우지
않았다 — 하드 룰 준수. WebSearch 결과에 "220 GSM", "24인치 바디
렝스" 같은 단일 치수/소재 중량 표기가 Vuori 제품 페이지에서 간헐적으로
등장했지만, 이는 사이즈 차트 테이블이 아니라 단일 스펙 한 줄이라
`spec`에 넣지 않고 fitRaw/비고에만 남겼다. "모델 188cm, 사이즈 M
착용"(Alo Conquer Reform), "모델 180cm, 사이즈 S 착용"(On Running
Performance-T 여성) 같은 캘아웃도 전혀 수치로 환산하지 않았다.
`fitRaw`는 브랜드 공식 페이지 또는 리테일러 상세페이지가 명시적으로
인용한 fit 용어가 있을 때만 채웠고, 소스 간 표기가 상충하는 경우
(Uniqlo AIRism Cotton Tee E465755)는 상충 내용을 그대로 `fitRaw`
문자열에 남겨 추후 검토자가 판단하도록 했다. On Running Run-T는 이번
주 핏 용어를 전혀 확인하지 못해 draft에서 제외했다(허위 기입 방지).

## Task 1 메모

이번 주 Vogue 대체 트렌드 조사(`vogue_trend_summary.md`)에서는
NET-A-PORTER와 Nylon이 "슬림 복귀"(오버사이즈는 끝났다) 서사로
수렴했고, Wallpaper의 파리 AW26 리뷰(생로랑)도 같은 결을 뒷받침했다.
Hypebeast만 "과시 지향"과 보일러수트·점프수트라는 구조화된 볼륨
실루엣을 별도 축으로 짚었다. Task 2에서 확인한 실제 경쟁사 판매
티셔츠는 여전히 Relaxed/Oversized 비중이 높아(Lululemon Going
Steady·Heavyweight, Uniqlo AIRism Cotton Oversized Crew Neck, Vuori
Maven Oversized Tee, Aritzia Brightside/Aro/SoftBound Position),
런웨이의 슬림 복귀 보도와 리테일 매대(라이프스타일 캐주얼 카테고리)
사이의 시차가 이번 주도 유지된다. 반면 퍼포먼스 카테고리(On Running
Performance-T)는 Close/Slim 핏을 유지해 카테고리별 분기가 뚜렷하다.

## 중요 — 데이터 반영 전 필수 검토

`src/data/marketEntries.json`은 수작업으로 큐레이션된 프로덕션 데이터다.
이 draft(`brand_products_draft.json`, `reference_brand_aritzia_draft.json`)의
숫자/문구를 그 어떤 것도 리뷰 없이 머지해서는 안 된다. 과거 한 번,
검토되지 않은 수작업 입력에서 경쟁사 숄더 치수가 `3832cm`로 오타가 나
대시보드에 눈에 띄는 버그가 발생한 사례가 있었다 — 이번 draft도 동일한
위험을 피하기 위해 사람 검토를 거쳐야 한다.
