# ChalkPocket · Daily Quests & Kid Rewards

**미국 초등 K-5(만 6~11세) 자녀를 둔 가정을 위한 학습 퀘스트 & 보상 미니앱 — 공개 의견 수렴용 프로토타입**

- 라이브 데모(미국판, English 기본): https://8141118.github.io/study-hero-us/
- 한글 확인용 테스트 링크: https://8141118.github.io/study-hero-us/?lang=ko
- 배포 방식: GitHub Pages (정적 파일 1개, `index.html` — 외부 스크립트·폰트·이미지·네트워크 요청 0)
- 검색 노출 방지: `<meta name="robots" content="noindex,nofollow">` (링크를 아는 사람만 열람)

> 이 페이지는 **다른 AI·검토자에게 의견을 듣기 위한 공개용 데모**입니다. 아직 출시 전이며, 광고·결제·계정·서버가 없습니다.
> 앱 이름(ChalkPocket · 초크포켓)과 디자인은 정식 출시 전 상표·레퍼런스 점검이 필요한 **가칭/프로토타입**입니다.

---

## 1. 한 줄 소개

아이(Kid Mode)가 매일 10문제 **Today's Quest**를 풀고, 틀린 문제는 **Mistake Monsters**가 되어 다시 맞히면 격파되며, 모은 코인으로 부모가 정해 둔 **Reward**(스크린타임·용돈 등)를 쿠폰으로 바꾸는 구조의 **K-5 학습 습관 앱**입니다.
부모(Parent Mode)는 곱셈 관문 + PIN 뒤에서 **주간 리포트**(출석·푼 문제·정답률·취약 유형·격파 몬스터·코인)를 보고, 아이가 보낸 **찬스 요청**을 승인하고, **보상 목록**을 직접 편집합니다.

- 언어: English 기본 / 한국어 전환 가능(부모 설정) — URL에 `?lang=ko`를 붙이면 **그 화면에서만** 한국어로 열리고, 파라미터 없는 기본 주소는 항상 영문 기본판으로 열립니다(부모 설정에서 직접 언어를 고른 경우에만 그 선택이 유지됩니다)
- 학년 밴드: **Grades 1–2**(6~8세) · **Grades 3–5**(8~11세)
- 분량: 내장 문제 72문항 + **수학 동적 무한 생성기 14종**(Grades 1–2 6종 · Grades 3–5 8종) + 1분 플래시카드 52장 + 몬스터 12종 (전부 단일 파일에 내장)
- **3단계 퀘스트 루프 (미국 K-5 맞춤)**: ① **`Today's Quest · 10 Qs`** (필수 — 스트릭 유지 · 첫 정답 +5 코인 · 완료 시 `Quest Complete! ✓`) → ② **`Bonus Mix · 10 Qs`** (전 과목 랜덤: 새 무한 수학 3 + ELA 3 + Science 2 + Fun Facts 2, 오늘의 퀘스트와 중복 0 — 하루 첫 완료에 **+25 보너스 코인 · +30 XP** + `BONUS MIX CLEAR!` 축하 오버레이, 재도전은 XP만) → ③ **`Pick Your Topic`** (둘 다 `2/2` 완료 시 해금! `Math · Reading · Science · Fun Facts` 중 아이가 골라 **5문제** 바로 시작 — 연습·XP 전용, 수학은 무한 생성 `More Math ∞`)
- **Ask a Grown-Up(어른 찬스) 공유 버튼**: 부탁을 보내면 최근 요청 카드에 **`Share`(`공유`)** 버튼이 생깁니다 — 누르면 `navigator.share`로 카톡·문자 공유창이 열리고(미지원 기기에서는 같은 문구를 `execCommand('copy')`로 복사하는 시트), **사용자가 버튼을 누를 때만** 동작하며 자동 전송·외부 요청은 없습니다(COPPA 안전)
- **1분 플래시카드 `다시 연습` 재시작**: 요약 화면에서 `다시 연습`(Practice Again)으로 넘긴 카드만 모아 새 60초 라운드를 바로 시작 — `다시 연습` 숫자 박스 자체가 버튼(`다시 연습 · N장` / `Practice Missed · N`), 미니 카드 칩을 누르면 그 카드부터 시작. 하단 `한 번 더`(Go Again)는 전체 덱 재시작 그대로
- **K-cute 수집 요소 (100% 독창 2D SVG · 상표 0%)**: 🐾 **Pet Charms(펫 소품 6종)** — `Star Clip`(기본) · `Peach Blossom`(Today's Quest) · `Bungeoppang Charm`(Bonus Mix) · `Rice Cake Buddy`(몬스터 격파) · `Lucky Pouch`(첫 보상 교환) · `Crescent Crown`(3일 스트릭/주제 라운드) → 홈 펫 위에 착용, 펫 옆 **`Charms`** 버튼 피커에서 잠금 조건 확인·즉시 착용 · 🃏 **TCG Trading Cards(`My Cards` 6종 · `#001`~`#006`)** — `Quest Flag`(COMMON ★ · PWR 60) · `Mix Spark`(RARE ★★ · SPD 75) · `Monster Guard`(EPIC ★★★ · DEF 85) · `Golden Ticket`(RARE ★★ · LUCK 80) · `Flame Crown`(HOLO ★★★★ · PWR 99) · `Explorer Map`(EPIC ★★★ · INT 90). 레어리티 색 테두리 · 번호/별 등급/능력치 칩 · 홀로그램 스트립, 미획득은 **딥 네이비 카드 뒷면 + `LOCKED`** 자물쇠 배지와 해금 조건 1줄, 탭하면 **확대 뷰어 + hologram shimmer**. `Rewards` 탭과 `Charms` 모달의 `My Cards` 탭 2열 그리드(기존 `shu:<kid>:cards` 키 100% 호환)
- **📅 Weekly 7-Day Challenge(주간 7일 챌린지)**: 홈의 컴팩트 카드 — 월~일(`M T W T F S S` / `월 화 수 목 금 토 일`) **7칸 스탬프 보드**. 그날 `Today's Quest`를 끝내면 별·민트 스탬프가 자동으로 찍히고(오늘 칸은 앰버 테두리), **주 5일 이상 완주(`5/7`) 시 보너스 자동 해금: `+50 bonus coins` + `+60 XP` + 주간 한정 체크 표시** — ISO 주 1회만 지급(`shu:<kid>:wchal:<YYYY-WW>`). 헤더에 이번 주 테마 배지(`Winter Snow Week ❄️` → `Cosmic Space 🚀` → `Dino Park 🦕` → `Deep Ocean 🌊` → `Spring Sprout 🌱` … 8주 순환 · en/ko 분리)
- **🗣️ Dinner Table Question(저녁 식탁 10초 질문)**: 부모님 `Summary` 탭 최상단 카드 — 아이가 최근 **틀렸다가 다시 풀거나 격파한 문제 1개**(없으면 오늘 맞힌 문제, 둘 다 없으면 응원 문구)를 골라 `Ask at dinner tonight:`(`오늘 저녁 이렇게 물어봐 주세요:`) + 짧은 질문 1줄 + 정답/칭찬 1줄로 보여 주고, **`Copy Question`(`질문 복사`)** 버튼(`execCommand('copy')`)으로 복사
- **🏆 Fridge Trophy(냉장고용 K-Cute 주간 상장)**: 부모님 `Summary` 탭 + 아이 `Rewards` 탭 버튼 — 탭하면 **왕관·별·홀로그램 보더 SVG**의 주간 상장 카드 모달(아이 별명 · 이번 주 스탬프 `N/7` · 획득 코인/XP · 격파 몬스터 수 · 날짜). **`Save Image (PNG)`(`상장 이미지 저장`)** 는 완전 오프라인 `<canvas>`로 **1080×1350 고해상도 PNG**를 그려 `chalkpocket-trophy-<YYYY-WW>.png`로 저장(기기 지원 시 `navigator.share` 파일 공유). 개인정보 0건 — 아이 별명만
- **🛡️ Shield Badges(방패 배지 12종)**: `Rewards` 탭 3열×4행 방패 그리드 — `First Step` · `Quest Clear` · `Mix Hero` · `Free Explorer` · `3-Day Flame` · `7-Day Flame` · `Week Champ` · `Monster Hunter` · `5-in-a-Row` · `Perfect 10` · `Card Runner` · `First Reward`. 기존 `shu:<kid>:*` 진행값에서 자동 계산·동기화(`shu:<kid>:badges` · 백업 코드 호환), 미획득은 다크 네이비 방패+흐린 아이콘, 탭하면 이름·달성 조건·획득 여부 시트
- **🎨 Kid Mode 분위기(부모 화면은 그대로)**: `.kid` 배경에 은은한 파스텔 도트+4각 별 인라인 SVG 데이터 URI 패턴(외부 요청 0, 크림 `#FFF9F0`·잉크 텍스트 가독성 유지), 3단계 카드 아이콘 색 대비를 살짝 올려 "살아 있는 초등 게임 보드" 느낌 — 부모 화면은 차분한 화이트 에디토리얼 유지
- 프로필: 다자녀 **최대 3명**(`Kid 1·Kid 2·Kid 3`, 실명 없이 별명·이모지·색상·학년) — 아이별 진행 데이터 완전 분리(`shu:k1:*` …)

## 2. 화면 구성

| 탭 | 내용 |
|---|---|
| **Home** | 아이 프로필 칩(1명이면 컴팩트, 2~3명이면 원탭 전환), 코인·연속일 HUD, 학년 밴드 선택, 반응하는 펫(터치 시 3종 랜덤 반응 · 소품 착용 · 옆에 `Charms` 버튼), **3단계 루프**: ① `Today's Quest · 10 Qs` CTA → ② `Bonus Mix · 10 Qs` → ③ `Pick Your Topic`(2/2 해금), **`Weekly 7-Day Challenge`** 7칸 스탬프 보드(5/7 보너스), **Ask a Grown-Up**(보낸 요청 카드에 `Share`/`공유` 버튼), 1-Min Flashcards(요약 화면에서 `다시 연습` 누른 카드만 60초 재시작) |
| **Monsters** | Mistake Monsters 도감 12종(미발견 실루엣 → 격파), 2번 맞히면 격파, 도감 카드에 `DEFEATED` 도장 |
| **Rewards** | `Fridge Trophy`(냉장고용 주간 상장) 버튼, 부모가 정한 보상 티켓(주간 한도), 코인으로 교환 → Digital Coupon(코드) → 사용 처리, **Shield Badges** 12종(3×4), **My Cards** TCG 트레이딩 카드 6종(`#001`~`#006`, 탭하면 확대 + shimmer) |
| **Parents** | 곱셈 관문 → PIN → 부모 대시보드 (`Summary · Chances · Rewards · Settings`). **Summary** 최상단에 `Dinner Table Question`(복사 버튼) + `Fridge Trophy` 버튼. **Rewards** 탭에 `Give Bonus Coins`(아이 선택 · 1~500 코인 · 빠른 칩 +10/+25/+50/+100 · 사유 · 최근 5줄 이력 → 아이 Home에 보너스 배너)와 `Add Custom Reward`(이름·코인·주간 한도 1~20 → 아이 Rewards 티켓으로 즉시 교환·쿠폰, 최대 10개·직접 만든 보상만 삭제). Settings에 **Kid Profiles(최대 3명)** 와 **Backup & Restore(Export / Import Backup Code)** |

## 3. 4축 검수 포인트

의견을 주실 때 아래 4축을 기준으로 보시면 좋습니다.

1. **학습 설계 (Learning)**
   - 10문제 세션(과목 순환: Math · ELA · Science · Fun), 문제은행 72문항·플래시카드 52장이 학년 밴드별로 구분
  - **수학은 퀘스트마다 새 문제**: 수학 4칸을 동적 생성기가 채웁니다 — G1–2: 20 이내 덧·뺄셈, 빠진 수, 미국 동전(penny/nickel/dime/quarter), 시계(정시·30분), inch/ft 길이 비교, 수 규칙 / G3–5: 곱셈·나눗셈(2~12), 분수 덧셈·비교·약분, 소수·`$` 돈 계산, 미국 단위(ft/in/yd/oz/lb/°F), 직사각형·정사각형 넓이·둘레. 문제 id(`gen-…`)로 저장되어 새로고침해도 같은 문제가 되살아납니다
  - **미국 단위계 통일**: 미터법(cm·kg·L·°C) 0건 — 전 문제·플래시카드·생성기 전수 스캔
   - **3단계 루프의 학습 설계**: 미·영 저학년이 지치지 않게 **스트릭과 첫 정답 코인(+5)은 1단계 Today's Quest만 해도 유지**됩니다. 2단계 `Bonus Mix`는 같은 날 퀘스트와 겹치지 않는 과목 셔플 10문제(수학은 매번 새 생성 문제)로 놀이처럼 복습하고, 3단계 `Pick Your Topic`은 둘 다(`2/2`) 끝낸 날에만 열려 **아이가 고른 과목을 5문제** 더 풀어요. 2·3단계는 XP만 쌓이고 보너스 코인은 하루 1회(+25)뿐이라 코인 꼼수가 막혀 있습니다
   - 첫 시도 정답에만 퀘스트 코인(+5) 지급, 오답은 즉시 정답·해설 제시 후 **Mistake Monster**로 등록 → 같은 유형을 다시 맞히면 격파(간격 반복의 축소판)
   - Grades 1–2는 **Read Aloud**(브라우저 TTS)와 2초 생각하기 게이지, Grades 3–5는 1.5초 게이지
   - 수학 문제의 "Show work" 사진 증빙(+2 코인): 이미지는 브라우저 안에서 640px JPEG로 축소되어 기기 로컬에만 저장

2. **게임 손맛 · 동기부여 (Game Feel)**
   - **환호 음성 3종 내장**(`Awesome!` / `Woohoo! Great job!` / `Nice!`) — 24kHz·32kbps MP3를 data URI로 파일에 심음. **큰 순간에만 재생**: 퀘스트 클리어 · 몬스터 격파 · 쿠폰 해금(일반 정답은 가벼운 차임만)
   - **미션 축하 오버레이**: 퀘스트 완료(`QUEST CLEAR!`), 보너스 믹스 첫 완료(`BONUS MIX CLEAR!`), 몬스터 격파(`MONSTER DEFEATED!`), 쿠폰 해금(`COUPON UNLOCKED!`) — 잉크 보더 감성 별·컨페티 36개 + 중앙 배너 + 팡파레, 약 2초 뒤 DOM 완전 제거
   - **코인 날아가기 + 숫자 롤업**: `+5` / `+3` 코인 획득 시 누른 위치에서 상단 코인 캡슐로 3~5개 비행 → 캡슐 pop + 상승 차임, 홈 HUD 숫자는 롤업
   - **콤보 음계**: 연속 정답 시 도→레→미→솔→높은 도로 차임 상승, **5연속 FEVER**에서 문제 카드에 은은한 Amber/Mint 글로우(네온 금지)
   - **클릭감**: 버튼·탭마다 짧은 `톡` pop(자체 효과음이 있는 버튼과 겹치지 않게 1회만), 오답 시 카드 미세 흔들림 + 가벼운 `띠용`
   - 🔊 음소거 OFF 시 **모든 소리(내장 음성 포함) 완전 무음**, `prefers-reduced-motion`에서는 컨페티·코인 비행 없이 배너만 표시
   - **K-cute 수집의 재미**: 펫 소품 6종은 학습 마일스톤마다 하나씩 열려(퀘스트·보너스 믹스·몬스터 격파·첫 보상·3일 스트릭/주제 라운드) 홈 펫이 조금씩 꾸며지고, 포토카드 6종은 홀로그램 스트립·반짝이·확대 시 shimmer 애니메이션으로 수집욕을 자극합니다(아이별 `shu:k1:charm` · `shu:k1:cards` 분리 저장)

3. **부모 모드 · 주간 리포트 (Parent Mode)**
   - 진입: 곱셈 관문(아이 우회 방지) → 첫 설정 시 4자리 PIN(기본 1234) → 이후 PIN 재입력
   - 상단 탭 4개가 360px·390px에서도 스크롤/잘림 없이 한 줄: `Summary · Chances · Rewards · Settings`
   - **Summary**: 출석/푼 문제/격파 몬스터/모은 코인 · 요일별 막대그래프(SVG) · 취약 유형 상위 4개 · 주간 리포트 문구 복사
   - **Chances**: 아이가 보낸 부탁(엄마/아빠, 하루 2회)을 OK / Maybe Later로 응답
   - **Rewards**: 보상 이름·코인·주간 한도(1~20) 편집(검증 포함), 설정은 저장 · **Give Bonus Coins**(아이별 보너스 코인 직접 지급 → 코인 즉시 증가, 최근 지급 이력 5줄은 아이 프로필별로 분리 저장, 아이 Home에 "A grown-up gave you +N coins!" 배너) · **Add Custom Reward**(이름 1~24자 · 필요 코인 10~5000 · 주간 한도 1~20 → 새 보상 티켓이 아이 Rewards 탭에 바로 노출되고 교환·Digital Coupon까지 동작, 최대 10개, 직접 만든 보상만 삭제 가능)
   - **Settings**: **Kid Profiles**(최대 3명 · 별명/이모지/색상/학년 편집 · 전환 · 삭제), **Backup & Restore**(`Export Backup Code` → `Import Backup Code`, LZW+base64 코드, 손풀이 사진은 기본 제외), 언어 EN↔KO, PIN 변경, 전체 초기화(곱셈 관문 재확인)

4. **안전 · 프라이버시 · 기술 (Safety & Tech)**
   - **단일 HTML 파일**: 외부 스크립트·스타일·폰트·이미지·`fetch`·`XMLHttpRequest` 0건. 라이브 페이지의 네트워크 요청은 문서 자체 1건뿐
   - **계정·서버 없음**: 모든 진행 상황은 브라우저 `localStorage`(접두사 `shu:`)에만 저장. 이메일·전화번호·이름·위치·카메라·마이크 수집 없음(COPPA 지향 설계)
   - `alert / confirm / prompt` 미사용(모든 확인은 페이지 내 시트/모달), 클립보드 API 미사용
  - **공유는 오직 사용자 탭**: `Ask a Grown-Up`의 `Share` 버튼을 누를 때만 기기 공유창(`navigator.share`) 또는 문구 복사 시트(`execCommand('copy')`)가 열립니다. 페이지 로드·요청 저장 시 자동 전송 없음, 공유해도 네트워크 요청 0건
  - `?lang=ko` 한국어 모드는 탭·버튼·학년 밴드(`1~2학년`·`3~5학년`)·시간 단위(`60초`)·스크린리더용 `aria-label`·취약 유형 이름까지 전 화면 한국어(영문 잔여 0건)
   - 부모 화면은 화이트 에디토리얼(네이비·세이지·tabular-nums), 아이 화면은 크림 배경 + 2px 잉크 보더 + 플랫 오프셋 섀도
   - 접근성: 터치 타깃 48px 이상, 포커스 링, `aria-selected`/`aria-pressed`/`aria-live` 상태 반영

## 4. 기술 메모

- `index.html` 하나로 동작합니다(로컬에서 파일을 그대로 열어도 실행됨). 모바일 390×844 기준 설계, 360px·1280px까지 가로 넘침 0.
- 내장 음성 3종은 파일 안에 base64로 들어 있어(총 약 21KB) 오프라인에서도 재생됩니다. 브라우저 자동재생 정책상 **사용자 탭 직후**에만 재생됩니다.
- 저장값 키: 공용 `shu:settings`, `shu:kids`, `shu:active_kid`, `shu:rewardcfg` + 아이별 `shu:k1:*` / `shu:k2:*` / `shu:k3:*` (`coins`, `xp`, `streak`, `daily:<날짜>`, `quest:<날짜>`, **`mix:<날짜>`**, `monster:<id>`, `chance:<id>`, `redeem:<id>`, `proof:<id>`, `bonus_log`, `bonus_banner`, **`charm`**, **`cards`**). 이전 단일 키(`shu:coins` 등)는 첫 로딩에 `shu:k1:*`로 1회 안전 이전되며, 백업 코드(`Export/Import Backup Code`)에 새 키들도 그대로 실립니다
- `?lang=ko` 한글 모드에서는 UI 라벨과 **수학 생성기 문제·해설도 한국어**로 나오며, 미국 동전·단위·`$`·`°F` 개념은 그대로 유지됩니다. `?lang=ko`/`?lang=en`은 그 페이지 로드에만 적용되고 저장되지 않으며, 영문 기본판에는 한글 문구가 0건입니다(부모 설정의 `한국어` 언어 선택 버튼 1곳만 예외)
- 초기화: Parents → Settings → Reset all data

## 5. 이런 의견을 듣고 싶습니다

- 미국 K-5 가정에서 **아이가 먼저 손이 가는가** — 첫 화면의 우선순위, 문구 난이도, 보상 감각
- **학습 효과**: 10문제 구성·오답 몬스터 반복·플래시카드 1분이 실제 암기·유지에 충분한가
- **부모 경험**: 주간 리포트의 정보량과 우선순위, 찬스/보상 편집의 부담
- **게임 손맛의 강도**: 축하 오버레이·코인 비행·효과음이 과하지 않은가(아이·부모 양쪽 관점)
- **3단계 루프·K-cute 수집**: Bonus Mix 난이도와 +25 코인 보상감, Pick Your Topic 5문제 분량, 주간 7일 챌린지·방패 배지·TCG 트레이딩 카드 수집이 동기부여에 도움이 되는지
- **출시 리스크**: 이름·비주얼의 상표/레퍼런스 유사성, 미국 아동 대상 개인정보 규정(COPPA) 관점의 빈틈

의견은 자유 형식으로 주시면 됩니다. (예: "1번 화면에서 ~가 불편하다", "이 기능은 빼는 게 낫다" 등)

---

*이 저장소는 의견 수렴용 공개 데모이며, 개인정보·연락처·계정 정보는 포함하지 않습니다. 저장소에는 앱 소개(이 문서)와 정적 페이지(`index.html`)만 있습니다.*
