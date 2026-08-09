---
id: MR-AR
title: 메타 신규 강화 10종 효과 배선 (메소/보상확률/이속/대시공격력 + 유틸 5종)
status: todo
owner: unassigned
area: mixed
depends_on: [MR-AQ]
touches: [RootDesk/MyDesk/GameStateManager.mlua, RootDesk/MyDesk/Stage, RootDesk/MyDesk/Shop, RootDesk/MyDesk/Player, ui/NodeSelectGroup.ui]
branch: ""
created: 2026-08-09
updated: 2026-08-09
---

# 메타 신규 강화 10종 효과 배선

`docs/meta_upgrade_doc_ver2.md` §3.1-7~10 / §3.3 / §6.2. MR-AQ가 만든 getter를 실제 게임플레이 지점에 적용.

## Goal

| # | 강화 | 적용 지점 |
|---|---|---|
| 7 | 메소 획득량 +2%/Lv (가산) | 클리어 메소 지급 (StageManager) |
| 8 | 보상 획득 확률 +0.5%p/Lv (합연산) | RewardManager 등장 판정 (합연산 +10%p 상한 → 100% 미도달, 클램프 불필요) |
| 9 | 이동 속도 +2%/Lv (곱연산) | 플레이어 `MovementComponent.InputSpeed` (런 시작 시) |
| 10 | 대시 공격력 +2%p/Lv (가산) | 일반·강화 대시 양쪽 동일 적용 |
| 16 | 상인 인맥 −10%/Lv | ShopManager 초기 가격 |
| 17 | 준비된 자 +1개/Lv | 런 시작 랜덤 아이템 (`PlayerItems:GrantItem`) |
| 18 | 스타일리스트 +0.5초/Lv | ComboManager 콤보 유지 시간 |
| 19 | 선택지 재설정 +1회/Lv | `FloorManager:PrepareNodeSpawns` 재실행 + 노드 UI 재설정 버튼 (런 단위 충전) |
| 20 | 상점 할인 −0.1/Lv | 구매 후 가격 상승 배율 ×2.0 → ×1.5 |

## Acceptance criteria

- [ ] 10종 각각 레벨 0(무효과) / MAX 레벨에서 문서 수치대로 동작
- [ ] 선택지 재설정: 노드 화면 버튼 + 잔여 횟수 표기, 재추첨(같은 선택지 재등장 허용), 런 시작 시 최대 충전
- [ ] 대시 공격력: 일반(50%→최대 100%)·강화(150%→200%) 동시 반영
- [ ] 상인 인맥(16)·상점 할인(20) 이중 적용 확인 (스탯강화 4회 누적 750 → 둘 다 MAX 시 285)
- [ ] 런 시작 합산은 `GameStateManager:StartRun()` 경유 (§6.2)

## Subtasks

<작업 시작 시 작성>
- [ ] ...

## Notes / decisions

- 노드 UI는 MR-AJ/MR-AK/MR-AN으로 3슬롯 동작 — 문서 §3.3-19의 선행 조건은 해소됨. 재설정 버튼 배치만 신규.
- 이속 +34.6%는 MapleTile 조작감 직결 — 수치는 넣되 밸런스 판단은 MR-E (§7-3).

## Verify

Maker play → 치트로 해당 강화 MAX → 각 적용 지점 로그/실측 (메소 지급량, 보상 확률 로그, InputSpeed, 대시 데미지, 상점 가격표, 시작 아이템 수, 콤보 유지, 노드 재설정 버튼 동작).
