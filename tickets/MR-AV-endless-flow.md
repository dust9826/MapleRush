---
id: MR-AV
title: 무한 층 진행 (완주 후 계속하기 + 테마 3종 사이클 리필 + 엔드리스 층별 메타 점수)
status: in-progress
owner: dust9826
area: mixed
depends_on: [MR-AT, MR-AU]
touches: [RootDesk/MyDesk/Stage/FloorManager.mlua, RootDesk/MyDesk/Stage/StageManager.mlua, RootDesk/MyDesk/UI/GameClearController.mlua, RootDesk/MyDesk/UI/ThemeSelectController.mlua, ui/GameClearGroup.ui, ui/ThemeSelectGroup.ui]
branch: feat/endless-mode
created: 2026-08-09
updated: 2026-08-09
---

# 무한 층 진행 (엔드리스)

`docs/endless_mode_design_doc.md` §2. 3층 완주 후 "계속 진행" 선택 → 무한 층, 테마 3종 사이클 순환.

## Goal

- **계속 진행 팝업**: 3층 보스 클리어 시 완주 UI 위에 1회만 표시 (6·9층 재확인 없음).
  [계속하기] → `EndlessActive=true`, 다음 층, 타이머·콤보 유지 / [그만두기] → 런 종료·기록 제출 → 기존 완주 UI 흐름.
  팝업 표시 중 완주 UI 버튼 입력 차단. 별개 UIGroup.
- **테마 리필**: `ShowThemeSelect()` 진입부에서 `usedThemes` 3종 소진 시 `{}`로 리필 (층 번호가 아니라 크기로 판정).
  리필 층은 항상 3택, 연속 동일 테마 허용, 맵 재사용(시각 차별화 없음).
- `MaxFloors` → **`FloorsPerCycle`** 개명 (의미: 게임의 끝 → 1사이클 층 수 = 팝업 지점).
- **엔드리스 메타 점수**: 층 클리어 즉시 지급, 상한 없음(`ScoreCap` 자연 상한).
- **테마 선택 층 표시**: 이미지 2장(`floor1Img/floor2Img`, 3층 이상 표시 불가) → `"{n}층"` 텍스트
  (`FontType.Default(0)`, `Alignment=MiddleCenter(4)` 명시 — 커스텀 폰트는 MSW 미지원 검증 완료).
- 로비 복귀/재시작 시 `EndlessActive=false` 리셋. 치트 워프 3층 클리어도 동일 흐름.

## Acceptance criteria

- [ ] 3층 클리어 → 팝업 → [계속하기] → 4층 테마 3택(리필) → 진행, 타이머·콤보 유지
- [ ] [그만두기] → 기록 제출 + 기존 완주 UI 정상 동작
- [ ] 엔드리스 층 보스 클리어마다 메타 점수 즉시 지급 (이중 지급 없음 — 런 종료 정산과 합산 시 delta 방식)
- [ ] 4·7층 리필 3택 / 5·8층 2택 / 6·9층 1택, 테마 선택 화면에 "N층" 텍스트 표시
- [ ] 엔드리스 사망/포기 시 기록 제출 + 다음 런 정상 초기화

## Subtasks

<작업하며 갱신>

## Notes / decisions

- **메타 점수 이중 지급 방지**: 기획서(§2.6)는 층별 즉시 지급 + ver1 공식 기준. MR-AQ의 누적 공식(엘리트·층보너스 포함)과
  정합시키기 위해 `awardedScore` 추적 후 **delta 지급** (지급 시점마다 `ComputeRunScore() − 기지급분`)으로 구현한다.
  손실 구간 최대 1개 층(§2.6 취지) + ver2 공식 유지 둘 다 충족.
- 완주 UI·팝업 `.ui` 작업은 UIBuilder 경유 필수. 인게임 HUD·보스 HP 자릿수는 이번 범위 제외(§2.5 #6).
