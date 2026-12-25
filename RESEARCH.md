# 스트라이크 플러시 — 사전 리서치 노트 (RESEARCH)

B축 신작 「스트라이크 플러시 (STRIKE FLUSH)」 — **2D 탑다운 볼링 레인 물리 × 홀덤 족보 폭발**. 만들기 전에 조사하고 설계에 반영한 내용을 남긴다.

## 1. 왜 볼링 × 홀덤인가 (직전 B축과의 골격 차이)

| 날짜 | B축 작 | 코어 루프 | 조작 | 아트 톤 |
| --- | --- | --- | --- | --- |
| 12-24 | 칩 뱅거 (`chip-banger`) | 슬링샷 스트라이커를 당겨 칩을 쳐내 포켓 트레이 5칸 채우기 | 드래그-릴리스 슬링샷 | 팝아트 형광 네온 |
| 12-25 | 큐 & 플러시 (`cue-and-flush`) | 탑다운 당구대, 공을 당겨 쏘아 6포켓으로 카드 공 넣기 | 드래그-릴리스 슬링샷 | 미드센추리 에메랄드 살롱(당구) |
| **12-26** | **스트라이크 플러시 (`strike-flush`)** | **세로 볼링 레인에서 공을 굴려 훅 스핀으로 10핀 도미노 → 5장 트레이 족보** | **좌우 드래그로 위치 + 위로 쓱 스와이프로 투구 + 훅 3버튼 1탭** | **1960s 미드센추리 아메리칸 볼링 앨리(메이플 레인·터콰이즈/크림/코랄 네온)** |

- 앞의 두 작은 "공을 당겼다 놓는(pull-back)" 조작이었지만 이번 작은 **레인 위에서 위치를 잡고 위로 스와이프해 굴리는** 조작 + **훅(커브) 방향 3버튼**.
- 결과물이 "포켓/칩 트레이"가 아니라 **1프레임=2투(스트라이크 시 즉시 종료)** 라는 볼링 스코어링 룰 위에서 돈다.

## 2. 볼링 물리에서 가져온 것

- **스키드 → 훅 → 롤 3단계** (USBC CATS / BowlVersity "Understanding Bowling Ball Motion", "The Three Phases of Bowling Ball Motion", 2024):
  - 볼은 출발 뒤 처음에는 오일 위를 미끄러지며 거의 직선(스키드) → 마찰을 만나면 포물선으로 꺾이고(훅) → 핀 덱 근처에서 다시 직선으로 말려 들어간다(롤).
  - 오일이 길고 두꺼울수록 스키드가 길어지고 훅이 늦어지며, 짧고 마른 패턴일수록 훅이 일찍 온다.
  - 볼 표면(플라스틱·우레탄·리액티브)에 따라 훅의 **시점과 세기**가 달라진다(USBC Ball Motion Study: 표면 거칠기·마찰·오일 흡수가 최상위 예측 변수).
- 게임 모델(`src/physics.js`):
  - 볼의 진행 방향 회전각 φ를 **진행 거리 y에 대해** 누적한다: `dφ = K · hook · hookMul · 오일 · g(u) · dy/L`. 파워(속도)와 무관하게 **같은 곡선 모양**이 나와서 "훅 방향"이 예측 가능하고, 조준 가이드(preview)와 실제 궤적이 정확히 일치한다.
  - 프로파일 `g(u)`(적분=1): `smooth`(우레탄, 초반부터 완만) · `snap`(리액티브, 후반에 확) · `stick`(플라스틱/크롬, 중반).
  - 오일 패턴: 마찰(감속)과 훅 배율이 다르다 — medium(11, ×1.0) · dry(15.5, ×1.42) · heavy(8, ×0.60) · mirror(9, ×0.88) · croc(10, 비대칭: 중앙 ×0.55 → 가장자리 ×1.60).
  - **비대칭(크로커다일)** 패턴은 PBA 동물 패턴(Scorpion 42ft, Shark 45ft, Dragon 45ft 등 — PBA Oil Patterns / bowlingball.com "2018 PBA Animal Patterns Part II")처럼 "중앙은 오일이 두껍고 가장자리는 마른" 구조에서 착안. 실제 PBA 공식 'Crocodile' 패턴을 베낀 것이 아니라 게임용 오리지널 비대칭 패턴이다.
  - 거터(도랑): 볼 중심이 레인 경계 ±50을 넘으면 거터로 떨어져 핀을 못 맞힌다. 범퍼 레인은 경계에서 반발 0.86~0.96으로 튕긴다.
  - 핀 도미노: 볼(질량 5.2×무게 배율)↔핀(질량 1, 킹핀 1.8) 원형 탄성 충돌(반발 0.5) + 핀↔핀 충돌(반발 0.45, 연쇄 반응 +30%). 핀 속도 13 초과 또는 홈에서 3 이상 벗어나면 쓰러짐.
  - 서브스텝(최대 8분할)으로 터널링을 막고, 핀 경계 클램프를 매 서브스텝 적용해 정지 핀이 밖으로 밀려나지 않게 했다.

## 3. 핀 배치·용어

- 표준 10핀 삼각 배치(1번 헤드핀 → 2·3 → 4·5·6 → 7·8·9·10), 행 간격 9.8·좌우 간격 14.2(월드 단위).
- 레인 마킹: 7개 화살표(보울러용 조준점, 팁이 핀 방향)와 어프로치 도트 5개.
- 스트라이크 포켓(1·3번 핀 사이)을 노리는 훅이 게임에서도 가장 높은 10핀 확률을 보였다(시뮬레이션 표: 우측 훅 + 왼쪽 출발이 좌우 대칭으로 10핀).
- 스플릿(constant `SPLIT_POS`): 중앙이 빈 좌우 두 덩어리(각 5핀) — 직구는 가운데로 빠지고, 정확히 스치거나 훅을 걸어야 덩어리가 무너진다.
- 황금 킹핀: 헤드핀이 반지름 6.0·질량 1.8·★ 와일드. 정통으로 맞히지 못하면 잘 안 쓰러진다.

## 4. 홀덤 족보 (5장)

- 5장 족보 판정기(`src/eval.js`)는 표준 텍사스 홀덤 랭킹: 하이카드 < 원페어 < 투페어 < 트리플 < 스트레이트 < 플러시 < 풀하우스 < 포카드 < 스트레이트 플러시 < 로열 플러시. A-2-3-4-5 휠 스트레이트 포함.
- **★ 와일드 핀**(id 52): 5장 안에 들어오면 52장 전수 치환으로 최적의 자연 족보를 찾는다(1장 52, 2장 1,326, 3장 22,100 조합).
- **최강 5장 자동 선정** `Eval.bestOf(cards)`: 한 프레임에 5~10장이 모이면 C(n,5)(최대 252) 조합을 모두 평가해 최고를 고른다.
- 5장 미만(오픈 프레임)은 페어·투페어·트립·포카드만 인정하고 기본 점수의 절반 + 핀당 40점.
- 기본 점수: 150 / 400 / 800 / 1,200 / 1,800 / 2,200 / 3,000 / 4,800 / 8,500 / 12,000.
- 교차검증: Python 독립 레퍼런스(`tools/ref_eval.py`)와 JS(`Eval.eval5`·`Eval.bestOf`)로 총 9,812건(5장 자연 5,000·와일드1 1,500·와일드2 600·와일드3 40·특수 64 + 6~10장 최강 5장/1~4장 오픈 2,608) 불일치 0.

## 5. 밸런스 조사

- 봇(`tools/bot.js`): 1투 후보 14 위치 × 3 훅 × 3 파워 = 126샷을 실제 `Phys.simulateShot`으로 돌려 상위 3개에 대해 2투 후보 126샷을 다시 탐색(2-ply). 프레임 점수는 게임과 같은 `Eng.computeFrame` 사용.
- `tools/survey.py`로 각 레인 5프레임 총점을 측정 → 목표 점수를 낮춤·조정:
  - L1 8,500 · L2 9,500 · L3 10,500 · L4 11,500 · L5 28,000 · L6 32,000 · L7 40,000 · L8 42,000 · L9 36,000 · L10 55,000.
  - L9(스플릿)는 스트라이크가 어려워 스페어 중심 점수라 목표를 약간 낮게 잡았다.
- 모디파이어 배수는 초기안(스트라이크 ×2.5·족보 +20%)이 후반 점수를 너무 크게 벌려, 스트라이크 +0.3(×2.3)·스페어 +0.3(×1.8)·족보 +15%·페이스 +100·문양 +75·잭팟 +500으로 낮췄다.
- 레인 배수: 1.00 / 1.10 / 1.20 / 1.30 / 1.45 / 1.55 / 1.65 / 1.78 / 2.15 / 2.10.

## 6. 아트·연출

- 1960s 미드추리 아메리칸 볼링 앨리: 메이플 우드 레인, 터콰이즈·크림·코랄 레드·머스터드 골드, 에나멜 볼링공, 스타버스트·부메랑 벽지.
- `images` CLI 42장 생성 → WebP 인라인(419KB): 타이틀 키아트 1, 텍스처 2(우드·앨리 벽지), 모드 아이콘 3, 볼 아이콘 6, 모디파이어 20, 레인 엠블럼 10.
- 레인·핀·볼·조준 가이드·파티클은 캔버스 벡터(어떤 해상도에서도 선명). 레인·거터·마킹·기둥·범퍼 정적 레이어는 오프스크린 캐시로 60fps 유지.

## 출처

- BowlVersity, "Understanding Bowling Ball Motion" — https://www.bowlingball.com/BowlVersity/understanding-bowling-ball-motion
- BowlVersity, "The Three Phases of Bowling Ball Motion" (2024-11-06) — https://www.bowlingball.com/BowlVersity/the-three-phases-of-bowling-ball-motion
- USBC, "In the past, bowling ball motion was defined through visual analysis" / Bowling Ball Motion Study (PDF) — https://images.bowl.com/bowl/media/legacy/internap/bowl/equipandspecs/pdfs/articles/skid_hook_roll_v3_final.pdf
- Sterbenz, "Identifying the Critical Factors That Contribute to Bowling Ball Motion on a Bowling Lane" (PDF) — https://images.bowl.com/bowl/media/legacy/internap/bowl/equipandspecs/pdfs/BallMotionASQ.pdf
- PBA, "Oil Patterns" — https://www.pba.com/player-resources/oil-patterns
- BowlVersity, "2018 PBA Animal Patterns Part II" — https://www.bowlingball.com/BowlVersity/2018-pba-animal-patterns-part-ii
- KEGEL, "2019 PBA SCORPION 42" 패턴 시트 (PDF) — https://images.bowl.com/bowl/media/legacy/internap/bowl/sportbowling/pdfs/Patterns18/KEGEL_Scorpion42.pdf
