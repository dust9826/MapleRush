---
id: MR-AL
title: 이벤트 효과 실제 적용 (로그 전용 게이트웨이 → 적용 어댑터)
status: review
owner: dust9826
area: script
touches: [RootDesk/MyDesk/Event/EventEffectGateway.mlua, RootDesk/MyDesk/Event/EventCatalog.mlua, RootDesk/MyDesk/Event/Data/EventEffects.csv, RootDesk/MyDesk/Stage/GameStateManager.mlua]
depends_on: []
branch: "feat/MR-AL-event-effects"
created: 2026-08-02
updated: 2026-08-23
---

# 이벤트 효과 실제 적용 (로그 전용 게이트웨이 → 적용 어댑터)

## Goal

이벤트 선택 결과의 `EffectIntent`를 실제 게임 상태에 적용한다. 현재는
`EventEffectGateway`가 `[EventEffect][DEFERRED]` 로그만 남기는 v1 상태라,
결과 문구("능력 보상 획득" 등)는 뜨지만 메소·체력·능력치에 변화가 없다.

## 배경

- MR-AJ 수직 슬라이스에서 효과 적용은 의도적으로 범위 제외 (Gateway 포트만 확보).
- `EffectIntent`는 이미 데이터에서 흘러옴: `effectId / effectType / period /
  value / stackRule / uiSummary` (EventEffects.csv → EventCatalog →
  EventManager.BuildEffectIntents → Gateway.SubmitBatch).
- 남은 일 = effectType별로 실제 시스템(GameStateManager 메소·목숨,
  PlayerAbility, 상점 가격 등)에 매핑하는 어댑터 작성.

## Acceptance criteria

- [x] EventEffects.csv에 존재하는 모든 `effect_type`이 적용 매핑을 갖거나,
      미지원 타입은 명시적 경고 로그로 드러난다 (조용한 무시 금지). — 7종 매핑 + UNSUPPORTED 경고 실측
- [x] `period`(immediate/next_shop/next_battle/run) 규칙대로 지속·만료가 동작한다.
- [x] `stack_rule`(add 누적 / multiply 곱연산 / replace 미소진 유지)이 규칙대로 동작한다.
- [x] 중복 요청(멱등 재전송)에도 효과가 1회만 적용된다 (resolve 1회 보장 + instanceId 셋 이중 방어).
- [x] 효과 적용 결과가 HUD/결과 패널 문구와 일치한다 (@Sync 값 직접 변경 → HUD 자동 반영).
- [x] 사망·재시작·층 이동 시 period 규칙에 맞게 초기화/유지된다 (StartRun 전량 리셋 실측 / 사망 재시작은 전투 지속=효과 유지 설계).
- [x] Maker build/runtime 오류 0, 기존 이벤트 플로우 회귀 없음 (E2E: 이벤트 2회+전투 2회+보상/노드 진행 정상).

## Subtasks

- [x] EventEffects.csv의 effect_type 인벤토리 정리 + 시스템 매핑표 설계 (7종 → 아래 매핑)
- [x] EventEffectApplier 어댑터 작성 — Gateway 뒤에 연결, Gateway 포트 시그니처 유지
- [x] period/stack 상태 추적 (경계 훅: StartRun→ResetRun / StageClear→OnBattleEnded / 상점 진입→OnShopEntered)
- [x] 적용 로그 + HUD 반영 확인용 log() 계측
- [x] Maker 라이브 검증 — 합성 배치(7종+클램프+멱등+복원) PASS + 실제 이벤트 E2E(메소 500→350) PASS
      + 적 HP 스폰 반영(30→45/20→30) → StageClear 만료 → 기저 복귀(30/20) PASS

## Notes / decisions

- Gateway 포트 유지, EventManager 무수정 — 어댑터(`EventEffectApplier` @Logic)만 추가.
- 효과 매핑: lose_meso_ratio→Meso×(1-v) | next_shop_free_purchase→ShopManager.ReserveNextShopFree(엘리트 예약 시스템 재사용)
  | next_battle_max_life_down→MaxLives 델타(하한 1, 실제 적용분만 복원) | next_battle_max_dash_down→RunDashMaxBonus 델타(실효 1 미만 금지)
  | next_battle_enemy_hp_up→EnemyHpMult 합연산(엘리트는 CombinedHpMult 경유, 비엘리트/보스는 EnemyHealth 단독 적용)
  | run_attack_speed_down/run_dash_recovery_down→GameStateManager Run* 배율 곱연산.
- ★next_battle 효과는 결과 확정 시 즉시 반영(HUD 피드백 + @Sync가 전투 시작 RPC를 앞지르는 스테일 문제 회피) → 다음 전투 종료(StageClear)에 복원.
- 강제 전투 이벤트(forced_combat)는 여전히 범위 밖 (별도 티켓).
