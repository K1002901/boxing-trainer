# 디자인 시스템 · 앱 구조

웹 프로토타입(`index.html`)과 이후 정식 앱(Flutter 예정)이 같은 규칙을 쓰도록 정리한 문서입니다.

## 1. 앱 구조 (정보 구조)

하단 탭 5개 + 하위 화면.

| 탭 | 화면 ID | 내용 | 하위 화면 |
|---|---|---|---|
| 홈 | `home` | 레벨·XP, 오늘의 훈련(준비 운동 → 다음 레슨 → 쉐도우), 바로 가기 4개, 최근 기록 | — |
| 배우기 | `learn` | 내 레벨 선택, 레벨별 로드맵, 용품 가이드, 교육 과정 10레슨 | `roadmap`, `gear`, `lesson` |
| 훈련 | `trainTab` | 준비 운동·쉐도우(음성 루틴), 콤보 훈련 모드(카메라) | `routine` → `guide`, `train` → `result` |
| 스파링 | `spar` | 선수 이름, 촬영/불러오기, Claude 코칭 설정 | `sparLive` → `sparWork` → `sparRes` |
| 설정 | `me` | 스탠스, 카메라, 인식 민감도, 옵션, 소리 테스트, 상태 점검 | — |

규칙
- 탭 화면: 큰 제목(appbar) + 하단 탭 바 표시.
- 하위 화면: 상단 뒤로 버튼 + 작은 제목(topbar), 탭 바 숨김.
- 전체 화면(카메라·가이드 진행): 탭 바와 상단 바 없음, 종료 버튼만.

## 2. 색상 토큰 (다크 테마 기본)

| 토큰 | 값 | 용도 |
|---|---|---|
| `bg` | `#0D0E12` | 앱 배경 |
| `s1` | `#16181E` | 카드·리스트 배경 |
| `s2` | `#1F222A` | 입력창, 세그먼트 바탕, 보조 버튼 |
| `s3` / `line` | `#2A2E38` | 선택된 세그먼트, 구분선, 진행바 바탕 |
| `ink` | `#F5F6F8` | 본문 글자 |
| `dim` | `#9AA1AE` | 보조 글자 |
| `mute` | `#6B7280` | 비활성 아이콘·탭 |
| `red` (Primary) | `#E8383D` | 주 버튼, 활성 탭 아이콘, 홍코너, 뒷손 |
| `red-d` | `#B3242A` | 주 버튼 눌림 |
| `gold` (Accent) | `#FFB21A` | 앞손, XP·보상, 콤보 콜 강조 |
| `green` (Success) | `#2FBF71` | 통과, 가드 OK, 스위치 켜짐, 휴식 |
| `blue` | `#3A86FF` | 청코너, 포커스 링 |

의미 규칙
- 앞손 = 금색, 뒷손 = 빨강 (시연 애니메이션, 뼈대 표시 모두 동일).
- 홍코너 = 빨강, 청코너 = 파랑.
- 판정: PERFECT 금색 / GOOD 초록 / OK 하늘색(`#8EC5FF`) / MISS 빨강.

## 3. 글꼴

- 한 가지 글꼴: **Pretendard** (Variable). 대체 글꼴: Apple SD Gothic Neo, Noto Sans KR.
- 숫자(타이머·점수)는 `tabular-nums`(고정폭 숫자).

| 용도 | 크기 / 굵기 |
|---|---|
| 탭 제목 | 26 / 800 |
| 하위 화면 제목 | 18 / 700 |
| 카드 제목 | 18 / 700 |
| 리스트 항목 | 16 / 600 + 보조 13 / 400 |
| 본문 | 16 / 400 |
| 섹션 라벨 | 13 / 700, 보조색 |
| 타이머 | 92 / 800 |

## 4. 간격 · 모서리

- 화면 좌우 여백 16, 카드 안 여백 16, 요소 간격 8의 배수.
- 모서리: 카드 16, 버튼·입력 12, 작은 요소 8, 칩 999(완전 둥글게).
- 터치 영역 최소 44×44. 주 버튼 높이 54.

## 5. 컴포넌트

| 이름 | 웹 클래스 | 설명 |
|---|---|---|
| 주 버튼 | `.btn` | 빨강, 아이콘 + 글자 |
| 보조 버튼 | `.btn.sub` | `s2` 배경 |
| 세그먼트 | `.seg` | 레벨·스탠스·시간 등 하나 고르기 |
| 리스트 | `.list` + `.item` | 아이콘 상자 + 제목/설명 + 화살표 |
| 아이콘 상자 | `.ibox.red/gold/green/blue` | 색 10~16% 바탕 + 같은 색 아이콘 |
| 카드 | `.card` | 내용 묶음 |
| 타일 | `.tile` | 홈 바로 가기(2열) |
| 칩 | `.chips` | 콤보 목록, 준비 운동 항목 |
| 스위치 | `.switch` | 켜기/끄기 옵션 |
| 진행 링 | `.ring` | 레벨 XP 진행률 |
| 탭 바 | `#nav` | 하단 5탭 |

## 6. 아이콘

- 24×24, 선 두께 2, 둥근 끝(line icon). 이모지는 쓰지 않음.
- 목록: home, book, timer, vs, set, chev, back, play, sound, cam, up, check, lock, route, flame, glove(채움), bag, target, trophy, rec, key, info, history.
- 앱 아이콘: 빨강 바탕 + 흰색 글러브 (`icons/`).

## 7. Flutter로 옮길 때

- 색상 → `ColorScheme.dark(primary: red, secondary: gold, surface: s1, background: bg, error: red)` + 확장 색(`green`, `blue`, `dim`)은 `ThemeExtension`.
- 글꼴 → `pretendard` 패키지 또는 폰트 파일 등록, `TextTheme`에 위 크기표 반영.
- 탭 → `NavigationBar` 5개, 각 탭에 독립 `Navigator`(하위 화면 스택).
- 컴포넌트 매핑: `.btn` → `FilledButton`, `.btn.sub` → `FilledButton.tonal`, `.seg` → `SegmentedButton`, `.list/.item` → `ListTile` 묶음 `Card`, `.switch` → `Switch`.
- 아이콘 → 같은 SVG를 `flutter_svg`로 사용하거나 Material Symbols(Rounded)로 대체.
- 자세 인식 → `google_mlkit_pose_detection`, 음성 → `flutter_tts`, 녹화 → `camera`.
