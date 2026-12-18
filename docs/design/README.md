# 모름지기 디자인 핸드오프

개발에 바로 쓸 수 있게 디자인 캔버스에서 뽑아 낸 묶음이에요. 저장소의 `docs/design/` 같은 곳에 그대로 넣으면 돼요.

- **기준 문서:** `moreumjigi-design-spec.md` (기획·화면 설계서 v1.0, 2026-12-17 확정). 동작·문구·상태 규칙은 설계서가 정답이고, 이 문서는 **보이는 모습(값·크기·배치)** 을 정해요.
- **디자인 캔버스:** https://claude.ai/code/artifact/696d4f70-4914-4b9d-ab17-555990d78721 (2026-12-18 기준 23프레임)
- **범위:** 각 화면의 기본 상태. 로딩·빈 상태·오류 같은 상태별 프레임은 아직 안 그렸어요. 아래 [6. 아직 안 그린 것](#6-아직-안-그린-것)을 보세요.

## 이 폴더

| 경로 | 내용 |
|---|---|
| `README.md` | 이 문서. 규칙, 컴포넌트 값, 화면별 노트, 정한 것과 남은 것 |
| `tokens.css` | CSS 변수(`:root`) + 기본 규칙 + 글자 유틸리티(`.t-body` 등). 그대로 import해서 써요 |
| `tokens.json` | 같은 값의 W3C Design Tokens 형식. Tailwind·Style Dictionary 등으로 바꿀 때 써요 |
| `icons/*.svg` | 화면에 쓴 아이콘 34개. 20×20 격자, 선 1.5px, `currentColor` |
| `screens/*.png` | 프레임 전체 이미지. 데스크톱 1440 너비 1배, 모바일 390과 2단계 창은 2배 |
| `source/*.dc.html` | 각 프레임의 원본 마크업. 모든 값이 인라인 스타일로 들어 있어 정확한 수치를 찾을 때 봐요 ([8. 원본 파일 읽는 법](#8-원본-파일-읽는-법)) |

---

## 0. 먼저 지킬 규칙 10가지

1. **라이트 테마 하나, 한국어만.** 다크 모드 없음.
2. **강조색은 잉크 블루 `#2A55D4` 하나.** 나머지는 차가운 중립 회색이에요.
3. **미해결은 빨강·주황이 아니에요.** 미해결 = 강조색 빈 고리 + `?`, 해결 = 회색 채운 원 + 체크. 빨강(`#B42318`)은 오류와 삭제에만 써요.
4. **상태를 색만으로 보이지 않아요.** 배지에는 늘 아이콘과 글자가 같이 있고, 흑백에서도 갈려요.
5. **바탕은 2층까지만.** 본문 `#FFFFFF`, 2층 `#F6F7F9`(SideNav, 상세 패널, 로그인 바탕). 카드는 그림자 대신 선과 간격으로 나눠요. 그림자는 위에 뜨는 것(메뉴, 토스트, 대화상자, 시트)에만 써요.
6. **포커스는 항상 보여요.** 버튼·링크는 `outline: 2px solid #2A55D4; outline-offset: 2px`, 입력 칸은 테두리 1px + `box-shadow: 0 0 0 1px` 로 2px가 돼요.
7. **글꼴은 Pretendard 하나 + 코드용 JetBrains Mono.** 굵기는 400·500·600(워드마크만 700). 크기는 고정 단계예요(화면 폭에 따라 늘이지 않음).
8. **한글은 어절 단위로 줄바꿈**(`word-break: keep-all`). 긴 식별자·URL은 `overflow-wrap: anywhere`로 칸 안에서 끊겨요.
9. **날짜·개수·표 숫자는 `font-variant-numeric: tabular-nums`.**
10. **꾸밈은 워드마크 오른쪽 위 작은 사각형 하나뿐.** 그라데이션, 왼쪽 색 막대, 게임 요소(연속 기록, 점수) 없음.

---

## 1. 토큰

전체 값과 쓰는 곳은 `tokens.css`에 주석으로 있어요. 자주 쓰는 것만 추렸어요.

### 색

| 역할 | 변수 | 값 | 대비 (흰 바탕) |
|---|---|---|---|
| 본문 글자 | `--color-text-primary` | `#16181D` | 17.8:1 |
| 메뉴·ghost 버튼·칸 라벨 | `--color-text-control` | `#3D4452` | 9.8:1 |
| 보조 글자 | `--color-text-secondary` | `#4B5262` | 7.8:1 |
| 날짜·개수·자리표시 | `--color-text-tertiary` | `#646B7A` | 5.4:1 (2층 위 5.0:1) |
| 링크 / hover | `--color-text-link` / `-hover` | `#2348C4` / `#1B3A9F` | 7.5:1 / 9.8:1 |
| 강조 (주 버튼·선택) | `--color-accent-default` | `#2A55D4` | 흰 글자 6.3:1 |
| 강조 hover / 누름 | `--color-accent-hover` / `-active` | `#2148BB` / `#1B3DA0` | 7.8:1 / 9.5:1 |
| 현재 메뉴 바탕 / 글자 | `--color-accent-subtle` / `-subtle-text` | `#E6ECFB` / `#2246B8` | 6.7:1 |
| 미해결 배지 | `--color-status-unresolved-fg` on `-bg` | `#2246B8` on `#ECF1FE` | 7.1:1 |
| 해결 배지 글자 / 아이콘 | `--color-status-resolved-fg` / `-icon` | `#5B6372` / `#7A8291` | 6.1:1 / 3.9:1 |
| 입력 칸 테두리 | `--color-border-strong` | `#8A919E` | 3.2:1 |
| 구분선 | `--color-border-default` | `#E3E6EB` | 장식 |
| 오류 | `--color-feedback-error` | `#B42318` | 6.6:1 |
| 경고 글자 / 바탕 | `--color-feedback-warning-fg` / `-bg` | `#7A4A00` / `#FFF8EB` | 7.1:1 |
| 성공 | `--color-feedback-success` | `#18794E` | 5.4:1 |
| 차트 막대 / hover | `--color-chart-bar` / `-bar-hover` | `#5B7FE3` / `#2A55D4` | 3.8:1 |

> 대비 예외 두 가지를 알고 쓰세요. secondary 버튼 테두리(`#C9CED6`, 1.6:1)와 Kbd 테두리(`#D3D8E0`, 1.4:1)는 3:1이 안 돼요. 둘 다 안의 글자로 무엇인지 알 수 있어서 이렇게 뒀어요. 입력 칸은 반드시 `--color-border-strong`(3.2:1)을 써요.

### 글자

| 토큰 | 크기 / 줄 높이 · 굵기 | 쓰는 곳 |
|---|---|---|
| `display` | 28 / 36 · 700 | S00 워드마크 |
| `title-lg` | 22 / 30 · 600, 자간 -0.01em | 화면 제목 h1 |
| `title-md` | 17 / 26 · 600 | 섹션 h2, 패널 제목. 빠른 입력 "상황" 칸은 17/26 · 400 |
| `title-sm` | 15 / 22 · 600 | 소제목 h3, 대화상자 제목 |
| `body` | 15 / 24 · 400 (모바일 16 / 24) | 목록 상황 1줄(행에서는 15/22), 입력 칸, 긴 글 |
| `label` | 14 / 20 · 500 | 버튼, 탭, 메뉴, 링크 |
| `body-sm` | 13 / 20 · 400 | 도움말, 보조 설명. 칸 라벨은 13/18 · 600 |
| `caption` | 12 / 16 · 500 | 날짜(목록은 13), 개수, 배지, Kbd |
| `code` | 13 / 20 · 400, 고정폭 | InlineCode, 원문 |
| `wordmark-nav` | 18 / 26 · 700, 자간 -0.02em | SideNav 워드마크 |

> 12·13·14·15px 단계는 설계서가 권한 비율(1.125~1.2)보다 촘촘해요. 화면에서 본 밀도를 따른 결정이고, 바꾸려면 12/14/16/18/21/24로 맞추는 안이 있어요.

### 간격 · 둥글기 · 그림자

- **간격:** 4px 단위 `--space-1`(4) ~ `--space-16`(64). 화면에서 자주 쓴 간격: 칸 라벨과 칸 6, 칸과 칸 22~24, 섹션 사이 24~40.
- **둥글기:** `sm` 4 (칩, Kbd, 코드) · `md` 6 (버튼, 데스크톱 입력 칸) · `md-touch` 8 (모바일 칸·버튼, Banner) · `lg` 10 (카드, 인라인 빠른 입력, Toast) · `xl` 12 (대화상자) · `sheet` 16 (바텀시트 위 모서리) · `full` (배지, Fab)
- **그림자:** `--shadow-1` 메뉴·자동완성 / `--shadow-2` Toast·Fab·겹친 패널 / `--shadow-3` 대화상자 / `--shadow-sheet` 바텀시트

### 글꼴 설치

```bash
npm i pretendard@1.3.9 @fontsource-variable/jetbrains-mono
```

```css
@import "pretendard/dist/web/variable/pretendardvariable-dynamic-subset.css"; /* family: 'Pretendard Variable' */
@import "@fontsource-variable/jetbrains-mono";                                /* family: 'JetBrains Mono Variable' */
@import "./tokens.css";
```

`tokens.css`의 글꼴 목록은 npm 패키지가 선언하는 이름(`'Pretendard Variable'`, `'JetBrains Mono Variable'`)을 맨 앞에 두었어요. 그래서 위처럼 import만 하면 바로 맞아요. 두 글꼴 모두 SIL Open Font License 1.1이에요.

---

## 2. 레이아웃

### 중단점 (설계서 4장)

| 폭 | 틀 | 빠른 입력 | 상세(S02) |
|---|---|---|---|
| 1280px 이상 | SideNav 240 + 본문 | S01 맨 위 인라인, 다른 화면은 `N` → 오버레이 | 목록 옆에 나란히 440 |
| 1024~1279px | SideNav 240 + 본문 | 같음 | 목록 위 오른쪽에 겹침 440 (`--shadow-2`, 뒤를 흐리지 않음) |
| 768~1023px | 아이콘 레일 64 + 본문 *(안 그림)* | 같음 | 겹침 440 |
| 768px 미만 (기준 390) | TopBar + 본문 + BottomTabBar | Fab → 바텀시트 | 전체 화면 |

### AppShell (데스크톱)

- 바깥: `display:flex; flex-wrap:wrap; min-height:100vh`
- **SideNav:** `flex: 1 0 240px`, 바탕 `#F6F7F9`, 안쪽 여백 `20px 12px 16px`. 위 묶음(워드마크 → "새 모름 로그" 버튼 → 주 메뉴 4개)과 아래 묶음(가져오기 · 내보내기 · 설정 · 구분선 · 단축키 · 로그아웃)을 `space-between`으로 벌려요.
  - 메뉴 항목: 높이 36, 둥글기 6, 안쪽 `0 10px`, 아이콘 20 + 간격 10, 14px · 500 · `#3D4452`
  - 현재 항목: 바탕 `#E6ECFB`, 글자 `#2246B8` · 600, `aria-current="page"`
  - "새 모름 로그": 흰 바탕 버튼, 테두리 `#D3D8E0`, 높이 36, 오른쪽에 Kbd `N`
- **본문:** `flex: 999 1 560px; min-width:0`, 안쪽 여백 `28px 48px 56px`. 안에 `max-width` 컨테이너를 두고 왼쪽 정렬해요(가운데 정렬 아님).

| 본문 최대 폭 | 화면 |
|---|---|
| 960 | S01, S02 목록, S04, S05, S07 미리보기, S08 |
| 1080 | S06, S07 입력 |
| 1200 | S03 (두 단 55 : 45, 오른쪽 단은 `position: sticky`) |
| 720 | S09, S09 연동 |
| 560 | S10 오류·404 |
| 400 | S00 로그인 카드 (가운데, 위에서 22vh) |

- 화면 위 공통 바는 없어요. 각 화면은 본문 맨 위에 h1을 두고, 그 화면의 동작 버튼은 제목 줄 오른쪽에 둬요.

### 모바일 (390 × 844)

- **TopBar:** 위 안전 영역 47 + 높이 52, 3칸 격자(`52px 1fr 52px`). 가운데 제목 17 · 600. 아래 선 `#EEF0F3`
- **BottomTabBar:** 높이 56 + 아래 안전 영역 34, 5칸 고정(모름 로그 / 주간 점검 / 성과 로그 / 키워드 통계 / 더보기), 아이콘 24 + 글자 12. 현재 탭은 `#2246B8` · 600
- **Fab:** 56 원형, 오른쪽 16, 탭 바 위 16(아래에서 106), `--shadow-fab`. S01에만 있어요.
- **터치 영역:** 최소 44. 입력 칸·주 버튼은 48, 입력 글자 16px(iOS 확대 방지).
- **바텀시트:** 위 모서리 16, 손잡이 36×5 `#C9CED6`, 안쪽 `8px 16px 12px`, 뒤 `rgba(22,24,29,0.40)`. 화면 키보드 바로 위에 붙어요(그림의 빗금 영역은 키보드 자리 표시일 뿐이에요).

---

## 3. 컴포넌트

이름은 설계서 10장 컴포넌트 목록을 따랐어요. 값은 캔버스에 그린 그대로예요.

### 그린 것

| 컴포넌트 | 값 | 메모 |
|---|---|---|
| **Button** primary | 높이 32, 안쪽 `0 16px`, 둥글기 6, `#2A55D4` / 흰 글자 14 · 600 | 화면당 1개. hover `#2148BB`, 누름 `#1B3DA0` |
| Button secondary | 높이 32, 안쪽 `0 12px`, 흰 바탕, 테두리 `#C9CED6`, 글자 `#16181D` · 500 | 큰 것 36(S06 등), 모바일 44·48 |
| Button ghost | 바탕 없음, 글자 `#3D4452` · 500 | "취소", "변경 취소" |
| Button destructive | 바탕 없음, 글자 `#B42318` | 2단계 S08만 테두리 `#E4B4AE` |
| Button icon | 32×32 (모바일 44×44), 아이콘 20, `aria-label` 필수 | 닫기, 비밀번호 보기 |
| Button disabled | 바탕 `#E3E6EB`, 글자 `#7A8291` | 안의 Kbd는 바탕 `rgba(255,255,255,.6)` |
| **StatusBadge** sm | 높이 22, 안쪽 `0 8px 0 5px`, 아이콘 14 + 간격 4, 12px | 미해결: `#ECF1FE` 알약 + `#2246B8` · 600 / 해결: 바탕 없음, `#5B6372` · 500 |
| StatusBadge md | 높이 26, 아이콘 16 + 간격 5, 13px | 상세 패널. 미해결 바탕 `#E2E9FC` |
| **KeywordChip** static | 높이 22, 안쪽 `0 7px`, 둥글기 4, `#F1F3F6` / `#4B5262` 12 · 500 | 앞 `#`는 `#8A919E`, `aria-hidden` |
| KeywordChip removable | 높이 26, 13px, × 버튼 20×20 | × 버튼 `aria-label="○○ 키워드 빼기"` |
| KeywordChip count | 높이 32, 14 · 500 + "3회" 400 | S05 "이번엔 안 나온 키워드" |
| **Kbd** | 높이 20(표는 24), 최소 너비 20, 안쪽 `0 5px`, 테두리 `#D3D8E0` + 아래 2px, 둥글기 4, 12 · 500 | 주 버튼 안에서는 바탕 `rgba(255,255,255,.18)`, 흰 글자 |
| **InlineCode** | 안쪽 `1px 5px`, 둥글기 4, `#F1F3F6`, 고정폭 13px | 2층 바탕 위는 `#E9ECF1`. 상황 문자열의 백틱 구간을 나눠 그려요 |
| **CountBadge** | 높이 20, 안쪽 `0 6px`, 알약, 12px, tabular | neutral `#EEF0F3`/`#4B5262` · 500, accent `#E6ECFB`/`#2246B8` · 600 |
| **TextField / TextArea** | 높이 36(모바일 48), 테두리 `#8A919E`, 둥글기 6(모바일 8), 14px(모바일 16) | 포커스: 테두리 `#2A55D4` + `box-shadow: 0 0 0 1px #2A55D4`. 오류: 같은 방식 `#B42318` + 아래 오류 문구(아이콘 + 13px) |
| **SearchField** | 너비 260, 높이 36, 돋보기 16 + 오른쪽 Kbd `/` | |
| **FilterTabs** | 탭 높이 36, 안쪽 `0 10px`, 탭 사이 4, 선택은 `inset 0 -2px 0 #2A55D4` + 600 | 탭 옆 CountBadge (선택 탭만 accent) |
| **LogRow** default (S01) | 높이 44, 안쪽 `0 12px`, 아래 선 `#EEF0F3`, 열: 상태 72 · 날짜 136 · 상황 1fr(1줄 말줄임) · 키워드 240 | 미해결 상황은 `#16181D` · 500, 해결은 `#4B5262` · 400 |
| LogRow selected (S02) | 바탕 `#ECF1FE` + `inset 3px 0 0 #2A55D4` | 상세가 열린 행 |
| LogRow compact (S03, 모바일) | 2줄: 위 배지·날짜, 아래 상황 + 칩 | 모바일 S03의 미해결 행 오른쪽에 "해결" 버튼(44) |
| **WeekGroupHeader** | 높이 40, 아래 선 `#D9DDE3`, 14 · 600 + 범위 500 `#4B5262`, 오른쪽 개수 13px + "주간 점검 열기" 링크 | |
| **QuickEntry** inline | 둥글기 10, 안쪽 `14px 10px 10px 16px`, 상황 17/26, 아래 줄: `#` 키워드 칸 · Kbd Enter "저장" · 주 버튼 | 화면에서는 포커스 상태로 그렸어요 |
| QuickEntry overlay (P01) | 위에서 15vh, 너비 `min(560px, 100% - 32px)`, 둥글기 12, 안쪽 `14px 16px 16px`, `--shadow-3` + 뒤 scrim | 아래 줄: Esc 닫기 · Ctrl+Enter 저장 · 주 버튼 |
| QuickEntry sheet (모바일) | 위 바텀시트 값 | 키보드 Enter 라벨 "완료"(`enterkeyhint="done"`) |
| **KeywordInput** + 자동완성 | 목록 너비 240, 안쪽 4, 테두리 `#E3E6EB`, 둥글기 8, `--shadow-1`. 줄 높이 34, 선택 줄 `#ECF1FE`. 입력한 부분은 굵게, 오른쪽에 쓴 횟수 | `role="listbox"`, 줄 `role="option"` |
| **DetailPanel** | `flex: 1 1 440px`, 바탕 `#F6F7F9`, 왼쪽 선 `#E3E6EB`, 안쪽 `12px 24px 32px`, 필드 사이 22 | 아래 고정 저장 줄: 삭제(destructive) · 저장(비활성일 때 회색) + Kbd Ctrl+Enter |
| **DateField** | 높이 36, 날짜 + chevron-down, tabular | |
| **WeekSwitcher** | 이전/다음 secondary 버튼 32(아이콘 18) + 가운데 범위 16/24 · 600, tabular | 다음 주가 미래면 비활성(글자 `#9AA0AC`, 테두리 `#E3E6EB`) |
| **PeriodPicker** 트리거 | secondary 버튼 + 기간 이름 · 날짜 범위 | 목록은 안 그림 |
| **AchievementForm** | 칸 3개(무엇을 · 왜 · 결과·수치), 각 칸 오른쪽 아래 "26/300" 카운터 12px | "왜" 비면 정보 아이콘 + 도움말 |
| **AchievementCard** | 둥글기 10, 테두리 `#E3E6EB`, 안쪽 `16px 20px 12px`, 라벨 64 + 내용 격자 | 편집 중: 테두리 강조색, 안쪽 `18px 20px 16px` |
| **KeywordBarChart** | `<table>`, 막대 높이 16, 둥글기 `0 4px 4px 0`, 너비 `(100% - 56px) × 비율` | 증감은 삼각형 아이콘 + `role="img"` aria-label(늘어남/줄어듦) |
| **Checkbox** | 16×16, 둥글기 4, 체크·indeterminate 바탕 `#2A55D4` | 라벨 전체가 눌려요 |
| **MarkdownPreview** | 미리보기/원문 토글(segmented), 본문 `#1F2328` | 버튼: .md 다운로드(secondary) · 복사(primary) |
| **FileDrop** | 높이 220, 점선 1.5px `#A3AAB6`, 바탕 `#FAFBFC`, 둥글기 10 | |
| **Banner** info / warning | 안쪽 `12px 14px`, 둥글기 8, 14/22 | info: `#F3F5F8` + 아이콘 `#5B6475`. warning: `#FFF8EB` + 점 `#B26B00` + 글자 `#7A4A00` |
| **Toast** | 높이 44, 안쪽 `0 8px 0 14px`, 둥글기 10, 바탕 `#16181D`, `--shadow-2`. 체크 원 `#3DA474`, 되돌리기 `#A9BEFF` | 화면 아래 가운데(모바일은 탭 바 위). hover·포커스 중엔 시간이 멈춰요 |
| **Sheet** overlay (P02) | 대화상자 560, 안쪽 `18px 20px 22px 24px`, 표 격자 `136px 1fr` | |
| **Wordmark** | "모름지기" 18/26 · 700 + 오른쪽 위 5×5 사각형 `#2A55D4`(둥글기 1, 위 5px) | `mark`: "모" + 같은 사각형 |

### 접근성 메모 (그림에 들어간 것)

- 대화상자: `role="dialog" aria-modal="true" aria-labelledby`. 뒤 화면은 `aria-hidden`.
- 탭: `role="tablist"` / `role="tab" aria-selected`.
- 아이콘만 있는 버튼은 모두 `aria-label`. 장식 아이콘·`#` 기호는 `aria-hidden="true"`.
- 미해결/해결은 글자로도 적혀 있어요(아이콘만으로 구분하지 않음).
- 차트 증감 삼각형은 `role="img" aria-label="늘어남"` 같은 이름이 있어요.

---

## 4. 화면별 노트

| 화면 | 경로 | 이미지 | 노트 |
|---|---|---|---|
| S00 로그인 | `/login` | `S00-login.png`, `m-S00-login.png` | 카드 400 가운데, 바탕 `#F6F7F9`. 숨은 사용자 이름 칸(값 "모름지기")은 비밀번호 관리자용. 모바일은 카드 없이 좌우 24, 칸·버튼 52 |
| S01 모름 로그 | `/` | `Main.png`, `m-S01-logs.png` | 인라인 빠른 입력 → FilterTabs + 검색 → 주 묶음 목록. 이번 주 5개, 지난주 7개 예시. 올해가 아닌 날짜는 연도까지 적어요 |
| S02 상세 | `/logs/:id` | `S02-detail.png`, `m-S02-detail.png` | 1440에서는 나란히 열린 패널. 목록은 좁아지고 키워드 열이 숨어요. 모바일은 전체 화면, 아래 저장 줄, 탭 바 없음 |
| S03 주간 점검 | `/review` | `S03-review.png`, `m-S03-review.png` | 왼쪽: 이번 주 목록, 1/6 행을 펼쳐 "해결 내용" 입력 중. 오른쪽: 글감(해결한 모름 로그) + 성과 입력 폼. 모바일은 한 단으로 쌓아요 |
| S04 성과 로그 | `/achievements` | `S04-achievements.png` | 맨 위 카드가 편집 중. 빈 칸은 "(비어 있음 · 이력서에서 '문제' 줄이 빠져요)"로 보여요 |
| S05 키워드 통계 | `/stats` | `S05-stats.png` | 기간 "이번 달". 표 열 너비 5 / 26 / 47 / 10 / 12 %. "키워드 21개 모두 보기", "이번엔 안 나온 키워드" 칩 |
| S06 내보내기 | `/export` | `S06-export.png` | 왼쪽 체크리스트(40) · 오른쪽 md 미리보기(60), 둘 다 높이 480 안에서 스크롤. 아래 "전체 백업" 섹션 |
| S07 가져오기 1단계 | `/import` | `S07-import.png` | 줄 번호가 붙은 붙여넣기 칸(`wrap="off"`) + FileDrop + "어떤 형식을 읽을 수 있나요?" 접힘 |
| S07 가져오기 2단계 | `/import` | `S07-preview.png` | 단계 표시(1 완료 · ② 현재). 오류 줄 표 → 접힌 목록 3개 → "오류 3줄은 빼고 48개 가져오기" |
| S09 설정 | `/settings` | `S09-settings.png` | 계정 / 데이터 / 단축키 표 + Win+1 안내 / 앱 설치(Chrome PC 펼침). 2단계 연동 섹션은 MVP 화면에서 뺐어요 |
| S10 404 | 그 밖의 경로 | `S10-notfound.png` | AppShell 안, 현재 메뉴 없음. "요청한 주소: /reviews" |
| S10 오류 | — | `S10-error.png` | AppShell 없이 가운데 560. 새로고침(primary) · 모름 로그로 가기 · 자세한 정보(접힘) |
| P01 빠른 입력 overlay | `N` | `P01-overlay.png` | S03 위에 열린 모습, 키워드 자동완성 열림("dock" → Docker 7회, docker compose 2회) |
| P01 sheet | 모바일 Fab | `m-P01-sheet.png` | 상황 입력 중. 아래 336px은 화면 키보드 자리 |
| P02 단축키 | `?` | `P02-shortcuts.png` | S01 위 가운데 대화상자. 묶음: 어디서나 / 빠른 입력 / 목록·상세 / 앱 열기 |
| 기초 · 토큰 | — | `f-foundations.png` | 이 문서 1·3장의 그림 버전 |
| [2단계] S08 초안함 | `/inbox` | `p2-S08-inbox.png` | SideNav에 "초안함" + accent CountBadge. 초안 카드 3장(Claude Code · PR 리뷰 · 편집 중) |
| [2단계] P01 window | Ctrl+Alt+M | `p2-P01-window.png` | 독립 작은 창 기본 · 저장 확인 두 상태. 회색 바탕은 바탕화면 자리 표시 |
| [2단계] S09 연동 | `/settings` | `p2-S09-integrations.png` | API 토큰(막 만든 직후 전체 표시 + 경고), /stuck 3단계, GitHub PR 리뷰 연결 |

**캔버스 데이터 예시 기준일:** "오늘" = 2027-01-08 (금) 기준으로 그렸어요(이번 주 1월 3일 일 ~ 9일 토). S05는 3월, S06은 2027년 1분기를 보는 화면이에요.

---

## 5. 설계서와 다르게(또는 골라서) 정한 것

| 항목 | 설계서 | 디자인 | 이유 |
|---|---|---|---|
| S06 개수 | 와이어프레임 "12개 중 11개" | "7개 중 6개 포함" | 부록 B 내보내기 예시 결과(7개)와 맞췄어요 |
| S03 날짜 표기 | 와이어프레임 "1월 7일 (목)" | "어제" | 10장 날짜 규칙(어제·오늘은 말로)을 따랐어요 |
| 오늘 로그 키워드 | S01엔 `#CI/CD 설정`, S03엔 없음 | 각 와이어프레임대로 | 두 와이어프레임이 달라 그대로 뒀어요. 데이터 한 건이면 하나로 맞춰야 해요 |
| 2단계 요소 | 섞여 있음 | 2단계 페이지에만 | 검토 체크리스트대로 MVP 프레임에서 초안함·연동을 뺐어요 |
| 글자 크기 비율 | 1.125~1.2 | 12/13/14/15 촘촘 | 1장 글자 표 아래 메모 참고 |
| 둥글기 | 토큰 sm·md·lg | `md-touch` 8, `xl` 12, `sheet` 16 추가 | 모바일 칸, 대화상자, 시트에서 실제로 쓴 값을 토큰으로 올렸어요 |
| 시트 뒤 scrim | — | 데스크톱 0.36 / 모바일 0.40 | 모바일은 바탕 목록이 더 커 보여서 조금 더 어둡게. 하나로 맞춰도 돼요 |

---

## 6. 아직 안 그린 것

구현할 때는 설계서 기준으로 만들고, 필요하면 디자인을 이어서 그려요.

- **상태별 프레임:** 로딩(Skeleton), 빈 상태(EmptyState `first-use` · `filtered` · `period`), 오류, 오프라인, 저장 실패, 떠나기 확인(D1~D9 공통 상태 전부)
- **컴포넌트:** Skeleton, EmptyState, ConfirmDialog, Tooltip, Menu(행 메뉴·더보기), PeriodPicker 목록, SideNav 아이콘 레일(768~1023), 모바일 "더보기" 화면, SearchField 모바일 펼침
- **hover·active 상태 그림:** 값은 토큰에 있어요(행 hover `#EFF1F4`, 표 행 hover `#F5F6F8`, 버튼 hover·누름). 그림은 없어요
- **태블릿 프레임** (768~1279에서 상세 패널이 겹치는 모습)
- **앱 아이콘 최종 세트** (PNG·SVG, manifest용 192·512·maskable). 지금은 방향만: 강조색 꽉 찬 바탕 + 흰 "모" + 오른쪽 위 `#BFD0FF` 작은 불빛
- **모션:** 값만 정했어요(`--motion-*`, 150/200/250ms, 감속). 곡선 값은 제안이에요

---

## 7. 구현 순서 제안

1. `tokens.css` + 글꼴 연결, 기본 규칙(포커스 고리, `keep-all`, tabular) 확인
2. 작은 컴포넌트: Button, Kbd, InlineCode, StatusBadge, KeywordChip, CountBadge, TextField/TextArea, Banner, Toast
3. AppShell: SideNav(데스크톱) → TopBar · BottomTabBar · Fab(모바일), 중단점 768/1024/1280
4. S01: QuickEntry inline → FilterTabs · SearchField → WeekGroupHeader · LogRow (상황 백틱 → InlineCode 나누기 포함)
5. P01 overlay · sheet + KeywordInput 자동완성 → S02 DetailPanel(나란히 / 겹침 / 전체 화면)
6. S03 → S04 → S05 → S06 → S07 → S09 → S00 · S10 → P02
7. 상태 화면(설계서 D1~D9)과 접근성 점검

각 단계에서 `screens/*.png`와 나란히 놓고 비교하면 돼요.

---

## 8. 원본 파일 읽는 법

`source/*.dc.html`은 디자인 캔버스의 프레임 파일이에요. 브라우저에서 바로 열리지는 않지만(캔버스 런타임이 필요해요), 값을 찾기에는 가장 정확해요.

- 모든 스타일은 인라인 `style="…"`에 있어요. 검색하면 바로 찾을 수 있어요(예: `height: 44px`).
- `<sc-for list="{{ weeks }}" as="w">` 는 반복, `<sc-if value="{{ r.open }}">` 는 조건, `{{ r.d }}` 는 값 자리예요. 값은 파일 아래 `<script type="text/x-dc">` 안 `renderVals()`에 있어요.
- `<dc-import name="S03-review">` 는 다른 프레임을 그대로 가져와 그린 거예요(오버레이 뒤 화면).
- `canvas.json`은 프레임 배치와 이름표예요.

---

## 9. 라이선스

- Pretendard 1.3.9 — SIL Open Font License 1.1 (github.com/orioncactus/pretendard)
- JetBrains Mono — SIL Open Font License 1.1
- 아이콘(`icons/`) — 이 프로젝트를 위해 직접 그린 선 아이콘. 외부 아이콘 라이브러리를 쓰지 않았어요
