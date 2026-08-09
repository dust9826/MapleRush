---
id: MR-AT
title: 적 체력 누진 합연산 스케일링 + 층당 스테이지 상한 8 (엔드리스 대비 난이도 곡선)
status: in-progress
owner: dust9826
area: script
depends_on: []
touches: [RootDesk/MyDesk/Core/GameConstants.mlua]
branch: feat/endless-mode
created: 2026-08-09
updated: 2026-08-09
---

# 적 체력 누진 스케일링

`docs/endless_mode_design_doc.md` §1. MR-AB의 고정 합연산(+20%/층)은 층이 오를수록 체감 난이도가
낮아져(10층에서 잡몹 1타) 무한 진행이 무의미 → **누진 합연산**으로 교체.

## Goal

- `배율(f) = 1 + HpAddBase×(f−1) + HpAddStep×(f−1)(f−2)/2` (`HpAddBase=0.30`, `HpAddStep=0.10`) — 닫힌 형태, 루프 없음.
- `NormalStagesForFloor` = `4 + (층−1)`에 **상한 8** (5층부터 고정) — §1.4 난이도 곡선이 이 상한에 의존.
- 적용 지점(`EnemyHealth.OnBeginPlay`)·floor/최소1·튜토리얼 무배율은 현행 유지. 보스 그로기(×0.2) 자동 전파.

## Acceptance criteria

- [ ] 배율: 1층 ×1.00 / 2층 ×1.30 / 3층 ×1.70 / 5층 ×2.80 / 10층 ×7.30 (§1.5 표)
- [ ] 층당 일반 스테이지: 1층 4 / 4층 7 / 5층 이상 8 고정
- [ ] `HpAddPerFloor` 잔존 참조 0건

## Subtasks

- [ ] GameConstants: `HpAddPerFloor` → `HpAddBase`+`HpAddStep`, `EnemyHpMultForFloor` 누진식, `NormalStagesForFloor` 상한
- [ ] Verify: 스크립트로 배율/스테이지 수 표 대조

## Notes / decisions

- ⚠ 이 밸런스는 보상 이코노미(`RewardStatChance=0.5`, `+2 ATK`, 층당 스테이지 수)에 직접 결합 — 셋 중 하나라도 바꾸면 §1.3~1.4 재계산 (MR-F 시 주석 명시).
- 이벤트 HP 수정자(MR-AL)와 중첩 시 "층 배율 → 이벤트 배율" 순서 고정.
