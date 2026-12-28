# HOLDLINE V9.9.0 (versionCode 40 / 9.9.0) — 유료 에셋 대이식: SEAMPROOF VFX · Ancient Battle Sounds · MONKA24 Oriental UI (AI 크레딧 0장)

이미 구매해 둔 유료 에셋 3종을 실제 게임에 이식해 타격·스킬·보스·HUD·레벨업 UI의 퀄리티를 끌어올린 버전입니다. (사용자 지시: "좋아 유료로 구매한걸로 퀄리티 확올려")

## 이식한 유료 에셋 3종

| 에셋 | 가격 | 이식 내용 |
|---|---|---|
| **SEAMPROOF 28 VFX Sprite Sheets** (No AI) | $7.00 | 15종 · 8×8=64프레임 시트(1024×1024 WebP · 128px/프레임) → 가산(Additive Bloom) + 월드(알파) 이중 레이어 `V99FxLayer` / `V99WorldLayer` |
| **ArtsyPeople Ancient Battle Sounds** | $1.79 | 41종 44.1kHz mono OGG(피크 −1.5 dBFS 정규화 · 클리핑 0) — 기존 슬롯 42개 교체 + 4영웅 전용 기본공격·명중 8키 교체 + 신규 슬롯 5개 |
| **MONKA24 Oriental Fantasy UI Kit Vol.01** | $9.99 | 25컴포넌트(WebP) — HP/XP 게이지 프레임·채움, 타이머 명패, COMBO 판, 미니맵 창틀, 보스 경고 배지, LEVEL UP! 명패, 카드·모달 모서리 금장식 |

## 눈에 보이는 변화

- **김유신 360° 황금 회전참**: `fire_slash` ×4방향 아크 + `shockwave_fire` 링 + `ember_sparks` 불티 (0.84초마다 반복 · 회전참 전용 사운드 `spin_slash`)
- **주몽 화살비**: 황금 낙하 궤적 + 착탄 `impact_fire` 7점 + 중심 `explosion_fire` + `ember_sparks`
- **주몽 뇌전탄 8줄기**: `lightning_bolt`(줄기별) + `impact_plasma` + `electric_sparks` + `shockwave_plasma`
- **필살기 「999!」**: `explosion_fire` + `energy_burst` + `shockwave_fire` + `ember_sparks` + `smoke_plume` (전 챕터 공통, 쇼케이스에서는 절차 링 생략)
- **보스 붉은 빛기둥**: `flame_column` + `arcane_portal`(지면 마법진) + `shockwave_fire` + 전투북 `war_drum_roll`
- **전 챕터 기본공격·조선 스킬·타격 VFX 12키**: 절차 VFX 위에 SEAMPROOF 시트 동시 재생
- **사운드**: 검격·창·활·화포·공성기·기병 돌격·함성·승리/패배 스팅·레벨업·문 열림·코인 등 42슬롯을 실제 고대 전장 소리로 교체 (4영웅 전용 8키 포함)
- **HUD/UI**: 다크 네이비 + 금테 MONKA24 프레임 — 타이머 명패 · COMBO 판 · 미니맵 창틀 · HP/XP 게이지(고스트 포함) · 보스 경고 배지 · LEVEL UP! 명패 + 카드 4모서리 금장식 · 결과 모달 모서리 장식
- **V9.9.0 1단계 유지**: 황토/설원 성문 16:9 전장 · 대군 52~76마리 · 큰 세리프 데미지 숫자 · 초슬림 HUD · 갤럽/질주 바운스 + 흙먼지 + 잔상
- **V9.8.2 수리 전부 유지**: 조선 4영웅 공격 4f · 해리엇 터브먼 시안 B · 지연 텍스처 로드/해제 · 13챕터 성벽 궁수 · 보스 경고 대비 · 홈 지갑 겹침 0

## APK · 규격

- `HOLDLINE-v9.9.0-debug.apk` — **63,767,256 B (60.81 MiB)** ≤ 61 MiB · `versionCode 40 / versionName 9.9.0` · v1+v2+v3 서명 Verifies
- sha256 `4635e91f50f452b448a8e0387a1240e902c1eb9db5e336792f0f9d00de51289b`
- 다이어트: 인트로 OGV 4편 850k libtheora 재인코딩(−2.2MB) · seam/UI/bg 임포트 lossy 전환(ctex 9.7→3.4 MiB)

## 검증 (실 Godot 4.3)

- `tools/validate_project.py --godot` → **3268 passed / 0 failed / 0 warnings**
- `--headless -- --autotest` → **PASS** — `_autotest_v990` (SEAMPROOF 15시트 1024×1024 · 김유신 회전참·필살기 시트 8종 · 주몽 화살비·뇌전탄 시트 7종 · 일반챕터 v97→SEAMPROOF 3종 · v99 텍스처 해제 · Ancient Battle Sounds 41종 · 슬롯 42 · 4영웅 8키 교체 · MONKA24 25/25 · HUD 드로우 20 · 카드 모서리 12 · 제목명패 1)
- 실 Godot 4.3 캡처: BEFORE(V9.8.2) ↔ AFTER(V9.9.0) 비교 시트 · 60fps 7.5초 플레이 클립(새 전장 사운드 포함 실제 게임 믹스 녹음)
- 회귀 금지: 주몽 비-화살 스킬 0 · 해상전 배 위 영웅 0 · 전화번호/본명/피클/무무 0건 · AI 크레딧 0장

## 설치

- APK: https://github.com/sge3552-maker/huefit/releases/download/v9.9.0/HOLDLINE-v9.9.0-debug.apk
- 앱 내 업데이트 확인(`version.json`) → versionCode 40 / 9.9.0 자동 안내
