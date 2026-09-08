---
id: MR-AX
title: 이벤트 마무리 — 보상 지급(reward_ref) + 강제 전투(forced_combat) 배선
status: review
owner: dust9826
area: script
touches: [RootDesk/MyDesk/Event/EventCatalog.mlua, RootDesk/MyDesk/Stage/FloorManager.mlua, RootDesk/MyDesk/Stage/StageManager.mlua]
depends_on: [MR-AL]
branch: "feat/MR-AL-event-effects"
created: 2026-08-23
updated: 2026-08-23
---

# 이벤트 마무리 — 보상 지급 + 강제 전투

MR-AJ 설계(§9)에서 후속으로 미룬 마지막 두 조각.

## 배경 / 잠복 버그

- `EventCatalog`가 `forced_combat` 셀을 `BoolCell`로 파싱 — CSV 값은 불리언이 아니라 전투 유형
  문자열("normal"/"elite")이라 **항상 false**. 그 결과 강제 전투 이벤트가 풀 제외되지 않고
  라이브에 섞여 나왔고, "결투가 진짜 전투로 번졌다" 문구 뒤에 전투 없이 진행되는 상태였다
  (MR-AL 검증 중 common_stray_map→map_combat으로 실측).
- `reward_ref`(meso_s/m/l, normal_*_choice)는 카탈로그 로드만 되고 지급 코드가 없었다.

## Goal

- forced_combat 파싱을 유형 문자열로 교체 + 검증. 강제 전투가 실제로 발동하므로 풀 제외 해제.
- 결과 확인(RequestComplete) 후:
  - **강제 전투**: 진행도 지급 없이 현재 노드 1번 후보 스테이지에서 normal/elite 전투 개시.
    클리어 → 표준 보상/진행(OnStageRewardDone)이 진행도+덱 처리. policy=event_defined면
    reward_ref 보상을 클리어 보상 롤에 보장(OR).
  - **비전투 보상**: meso_* = (NormalClears+1)×MesoPerNormalClear × 배율 즉시 지급 + 보상 팝업 표시 /
    normal_*_choice = 표준 보상 팝업에 해당 슬롯 1개 제시. 확인 → OnStageRewardDone("event") →
    NextNode만 (진행도는 완료 시점에 이미 +1).

## Acceptance criteria

- [x] forced_combat="normal"/"elite" 파싱·검증, 알 수 없는 값은 카탈로그 오류.
- [x] 강제 전투 결과 확인 시 실제 전투 개시(normal/elite), 클리어 시 진행도 정확히 1회 증가.
- [x] policy=event_defined 강제 전투 클리어 보상에 reward_ref 슬롯이 보장된다.
- [x] 비전투 meso_* / normal_*_choice 보상이 지급/제시된다 (팝업 경유, 기존 수령 UI 재사용).
- [x] 사망 재시작(전투 유지)·게임오버·런 재시작 시 pending 보상 예약이 새지 않는다.
- [x] 빌드/런타임 오류 0, 기존 이벤트·전투·보상 플로우 회귀 없음.

## Subtasks

- [x] EventCatalog: forcedCombatType 파싱 + policy 검증 + 풀 제외 해제
- [x] FloorManager: OnEventStageCompleted 분기(강제 전투/보상) + OnStageRewardDone "event" 경로 + pending 예약
- [x] StageManager: StageClear 보상 롤에 이벤트 확정 보상 OR
- [x] Maker 라이브 검증 — meso_s 지급(0→5)+팝업 / item_choice 팝업 제시·수령 / 강제 normal 전투 발동(EVT-4 stray_map)→클리어 시 ability 슬롯 보장(OR)+진행도 정확 1회+덱 제거 / 이벤트 무료 구매 상점 소진 / 회귀 없음
