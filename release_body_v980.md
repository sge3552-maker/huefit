**HOLDLINE V9.8.0 (versionCode 37 / 9.8.0) — 3단 합체: Jotunnslayer 비주얼 · 확대 사냥↔디펜스 줌아웃 · 주몽 20초 V2 (AI 크레딧 0장)**

- **Jotunnslayer 전장 비주얼 (전부 코드 · 기존 텍스처 재사용 = APK 용량 0 추가)**
  - **바닥 색감 보정**: 수채화 배경은 그대로(비파괴) 두고 좌상단 햇볕 황토 → 우하단 깊은 황토 대각선 그라디언트 + 따뜻한 베일 (`_v980_draw_ground_grade`)
  - **통일된 긴 대각선 그림자**: 영웅·적·보스·프롭 발밑 동일 각도(좌하단 2.62rad) 긴 타원 그림자 (`_v980_draw_diagonal_shadow`)
  - **초슬림 다크골드 HUD** (`BattleHud._v980_build_hud` / `_v980_apply_slim`): 가로 상단 HUD 62k → 행 끝 76k = 720의 **10.6% (≤11%)** · 흑갈 옻칠 + 앤틱 금테 · 좌측 다이아 스킬 슬롯 4개(대시·주 스킬·필살기·진화) · 하단 얇은 HP/XP 바 + 레벨 배지. 세로(720×1280)는 상단 13.8% (3줄 HUD 유지)
  - **보스 붉은 빛기둥 예고**: 보스 스폰/광폭화/강공격 패턴마다 하늘→지면 붉은 경고 기둥 + 2중 원형 예고 링 (`_v980_boss_pillar` / `_v980_draw_boss_pillars`)
  - **흰/금 세리프 데미지 숫자**: 일반=흰색, 크리티컬=금색 + `!` + 팝 스케일 1.24× (`UiKit.font_sageuk()`)
- **확대 사냥 ↔ 디펜스 줌아웃 동적 카메라 + 미니맵 + 경고 핑**
  - `V91_ZOOM_NORMAL 1.45×`(1.28~1.50) ↔ `V91_ZOOM_WIDE 0.94×`(0.88~0.98) · lerp 3.2/s 부드러운 전환 · 줌아웃 배경 여백 0 위해 같은 텍스처 1.16× 여유 스프라이트(비파괴) · 방어선(`_is_defense`)·성문·보스·웨이브 클라이맥스·피버에서 자동 전술 줌아웃
  - **우상단 초소형 미니맵**: 맵 윤곽 · 내 위치(주황) · 적 점 · 보스 핀(빨강 깜빡) · 출구 핀(초록) · **현재 카메라 뷰포트 사각형** 실시간 동기화 (`V980Minimap`)
  - **화면 밖 정예/보스 경고 화살표/핑** (붉은 펄스 화살표 + 링, `V980EdgePing`)
  - **🔍 줌 수동 토글 버튼** 1개: 자동 → 사냥 확대 고정 → 전술 줌아웃 고정 (`V980ZoomButton` · `v980_toggle_zoom()`) · TouchControls 가 이 영역·미니맵을 조이스틱으로 가로채지 않음
- **주몽 20초 V2 — 부드러운 60fps 쾌감 + 방어선 전제 12챕터 연결**
  - `_hitstop()`: 크리티컬·필살기(0.05+ 요청)만 **0.03~0.035초**로 단축, 정예 피격·처치 히트스톱 0 · 셰이크 `V980_SHAKE_SOFT 0.82` · 필살기 줌 펀치 1.14 → 1.08 smoothstep
  - `_v971_init`: 방어선 전제 엔진(`double_line_defense`·`wall_defense_ladders_ram`·`wall_defense_fire_arrows`·`embankment_salvo`·`bronze_cannons_auto`) **12챕터**에 `_is_defense / _has_line` 연결 → 나가시노(오다 6)·알레시아(카이사르 4)·먼머스(워싱턴 7)·황하 야영(화목란 3)·가와나카지마(치요메 1)·알렉산드리아(카이사르 9)·로마의 반격(제노비아 6)·신겐의 최후(치요메 6)·성문 방어(조승훈 2)·포트로열(터브먼 6)·변경 초소(조승훈 1)·요크타운(워싱턴 9) 엔진 활성
- **검증**: `validate_project.py --godot` **2953 passed / 0 failed / 0 warnings** · headless autotest **RESULT PASS** (신규 `_autotest_v980` 포함, SCRIPT ERROR 0) · 실 Godot 4.3 QA 시트 `downloads/v980_real_godot_sheet.jpg` (20컷) · 전/후 비교 `downloads/v980_before_after_cmp.jpg` · 인게임 MP4 3편 `v980_01_hunt_zoom_yi.mp4` · `v980_02_jumong_horde.mp4` · `v980_03_defense_zoomout_boss.mp4`
- **유지**: 로고 v2 #2 · CH.10 겹침 0px · 거상 3등신 · 6개국 14영웅 140챕터 · 1:1 레이드 · 해상전 배 위 영웅 0명 · 주몽 순수 활 · UI 클릭음 0% · 오프닝 BGM · 아기자기함 0%
- APK **63.56 MiB (66,643,481 B ≤ 64 MiB)** · **versionCode 37 / 9.8.0** · debug 서명(v1+v2+v3 · 기존 V9.7.1~9.7.3과 동일 인증서 `91a5b5fc…`) · SHA-256 `327ecb8109d8405f9c233c8cc69e3653b5d95c693fc7b2cdd32fdf0a126d2cf5` · AI 크레딧 0장
