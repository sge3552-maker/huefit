# HOLDLINE V10.1.0 (versionCode 42 / 10.1.0) — V4.9.1 「선명판」 진짜 에셋 통째 이식 (0원 · AI 크레딧 0장)

V10.0.0 피드백 **"엥 하나도 안같은대"** 그대로 반영했습니다.
V10.0.0 은 구 V9.9.0 배경 위에 벡터 소나무·바위·꼬리·벡터 화살만 덧칠했지만, **V10.1.0 은 V4.9.1 「선명판」 파이썬 파이프라인이 실제로 쓰는 래스터 에셋과 합성 로직을 그대로 Godot 4 로 이식**했습니다.

- QA 보드: `downloads/holdline_v101_vs_v491_qa.jpg` (좌 = V4.9.1 실제 프레임 · 우 = Godot V10.1.0 실제 캡처)
- 미리보기: `downloads/holdline_v101_ingame_60fps.mp4` (1280×720 60fps · 15.17s · 5.02 MiB)
- APK: `HOLDLINE-v10.1.0-debug.apk` — 62,817,694 B (59.91 MiB ≤ 61 MiB) · v1+v2+v3 서명 · sha256 `1548287bc2da934ff4c2e15a86a54652e86de4a43704145f76ca6439d557703d`

## ① 배경 — V4.9.1 파이프라인이 실제 래스터로 합성한 2560×1440 플레이트
`scratch/v101/make_plates.py` 가 `v49_common.py` 의 `build_far_strip_v4()` · `build_gate_sprite()` · `build_ground_tile()` · `make_banner()` · `make_tuft()` · `make_reed()` · `make_fallen_banner()` · `make_arrow_debris()` 를 그대로 호출:
- **원경**: `bg_jumong_10.webp` 상단(하늘·수묵 설산·숲) 실제 픽셀.
- **성문**: `bg_jumong_10` 실루엣 키잉 `build_gate_sprite()` + V4.9.1 공기 원근/안개. (주몽 설원 `bg_v101_snow_gate.webp` · 김유신 황토 `bg_v101_ochre_gate.webp` — 587 KB WebP · ctex 481 KB lossy)
- **프롭**: V4.7 실제 먹 소나무 `pine_ink_1/2` · `rock_fence_ink` · `rock_ink` · `brazier_ink` · `fence_ink` (전부 `BR.ink_wet_fringe_rgba(0.26)` 먹 번짐) + V4.9.1 팔레트·파버·눈더미·군기·화로 불빛.
- 구 `_v10_draw_bg_props` 벡터 소나무/바위/풀숲은 **그리지 않음**(`_v10_draw_bg` no-op).

## ② 영웅 — V4.9 붓그림 주몽 `hero49` 8방향
- `assets/v101/hero49_{N,NE,E,SE,S}_4f.webp` (384셀 · 4f) · `hero49_atk_*_3f.webp` (3f) — NW/W/SW 는 미러.
- `_v101_place_hero()`: 이동 속도 8섹터 → 시트 선택 + `_v981_walk_phase` 4프레임 갤럽 + V10 물리(2비트 바운드·피치·스쿼치) · 공격/스킬 순간 3프레임(DRAW→RELEASE→FOLLOW).
- 벡터 꼬리(구 `_v10_draw_tail` 호출)·먹 실루엣(`V10HeroInkRim`) 제거 · 눈먼지·발굽 자국 유지.

## ③ 적군 — V4.7 수묵화 보병 8방향 120프레임 팩
- `enemy8_{chase,hit,death}_{N,NE,E,SE,S}.webp` 15시트 (307×213셀) · 5고유 + 미러 = 8방향 120프레임.
- `_v101_draw_enemy8()`: 영웅 방향 8섹터 → 시트/미러 · chase 8f 14fps · 피격 hit 3f · 보스는 1.3× 확대.
- 구 3등신(V9.7 `_v97_draw_enemy_body`)·치비 스프라이트 대체.

## ④ 화살·착탄·필살기 — V4.9.1 `v491_arrows.py` 그대로 프리멀트 RGBA 스프라이트 13종
- `arrow_basic` · `arrow_fire` · `arrow_ice`(뇌전) · `arrow_pierce` · `arrow_rain` · `marker_rain` · `impact_{basic,fire,ice,pierce,rain}_sheet`(4f) · `ult_burst_sheet`(5f, τ 0.03/0.20/0.40/0.62/0.86) · `release_arc` — 244 KB.
- Godot `CanvasItemMaterial.BLEND_MODE_PREMULT_ALPHA` 레이어 2개: `V101UnderLayer`(지면 화살비 예고 마커, z=-1) · `V101FxLayer`(화살·착탄·일제·ultimate_burst, z=4).
- 구 SEAMPROOF 시트는 `_v10_on` 에서 no-op → **주황 덩어리 폭발·가산 백색 블룸 제거**. `_v10_draw_projectile`·`_v10_draw_volley_arrow`·`_v10_draw_ult_world`·`_v10_draw_ult_add` 벡터 폐기(먹 인장 링 예고만 잔류).

## ⑤ 프로젝트 정리 · 검증
- 백업 `scratch/v101/pruned_assets/`: `assets/vfx_v99`(SEAMPROOF 3.4MB) · `assets/v100` · `assets/v99` 리포에서 정리 · v101 미사용(ally49·prop) 제외.
- 새 v101 임포트: 배경 lossy 0.72 · hero49/enemy8 lossy 0.78 · 프리멀트 VFX lossless(exact RGB).
- `python3 tools/validate_project.py --godot Godot_v4.3` → **3405 passed / 0 failed / 0 warnings** · `--autotest` **RESULT: PASS** (v1010 PASS).
- 60fps 실측: 주몽 arrows 1624 · kicks 596 · prints 165 · ult 1 · rings 83 / 김유신 arrows 2647 · kicks 1136 · prints 228 · ult 1 · v99(SEAMPROOF) 0.
- 교체 파일: `scripts/Battle.gd` · `scripts/Main.gd` · `tools/validate_project.py` · `README.md` · `assets/v101/*` · `assets/fonts/*`(새 음절 서브셋) · `project.godot` · `export_presets.cfg` · `scripts/UpdateChecker.gd`
