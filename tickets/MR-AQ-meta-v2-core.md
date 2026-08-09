---
id: MR-AQ
title: 메타 강화 ver2 코어 (선형 비용식 CostBase/CostStep + 20종 데이터 + 환불 재계산 + 수급 층보너스)
status: review
owner: dust9826
area: script
depends_on: []
touches: [RootDesk/MyDesk/Meta, RootDesk/MyDesk/Core/GameConstants.mlua, RootDesk/MyDesk/Stage, docs/stage_design_doc_ver3.md]
branch: feat/meta-v2
created: 2026-08-09
updated: 2026-08-09
---

# 메타 강화 ver2 코어

`docs/meta_upgrade_doc_ver2.md` 기반. 소비 상한 133 → 2,808점으로 확장하는 **데이터/시스템 층**.
효과 배선(MR-AR)·화면 재편(MR-AS)과 분리 — 이 티켓은 스키마·수치·비용/환불·수급 공식까지.

## Goal

- `MetaConfig`: 항목당 `<Name>Max / CostBase / CostStep / PerLevel` 스키마로 개편(기존 `Cost` → `CostBase` 개명, 얕은 강화는 `Step=0`), 신규 10종(능력치 §3.1-7~10 + 유틸 §3.3-16~20) 수치 추가.
- `MetaProgression`: `meta` 테이블 `{max, costBase, costStep}`, `GetCost(id, level)` = `base + step×(Lv−1)`, 구매/환불 검증을 레벨별 비용으로. 환불액 = `cost(현재Lv)` — 왕복 손실 0 유지. 신규 10종 효과 getter 추가(적용은 MR-AR).
- 수급: 런 점수 = 일반×1 + 엘리트×2 + 보스×3 + **(도달 최고 층−1)×2** — 클리어/게임오버 공통 (`FloorManager:469` / `StageManager:855` 두 지점).
- 문서 정정: `stage_design_doc_ver3 §4.5` "게임 오버 시 미지급" 오류 수정 + `AwardScore` 주석 실동작 일치.

## Acceptance criteria

- [x] 20종 전 항목이 `MetaConfig` 인스펙터 수치로 정의되고 `meta` 테이블에 등재 (MAX 누적 합 = 2,808)
- [x] 반복 강화 구매 시 비용이 `base + step×(Lv−1)`로 레벨마다 증가, 잔액 부족/최대 레벨 검증 유지
- [x] `Lv N → N−1` 환불액 = `cost(N)` (반복 강화 왕복 손실 0, 얕은 강화 기존 동작 회귀 없음)
- [x] 완주/게임오버 모두 층 도달 보너스 포함 동일 공식 (1층=0 / 2층=+2 / 3층=+4)
- [x] 기존 저장 데이터(`metaScore`/`metaLevels` CSV) 그대로 로드 (마이그레이션 없음)

## Subtasks

- [x] MetaConfig: 기존 10종 `Cost`→`CostBase`+`CostStep=0` 개편 + 신규 10종 프로퍼티 (문서 §3 표 수치)
- [x] MetaProgression: EnsureMeta 20종 / `GetCost(id, level)` / RequestBuyLevel·RequestRefundLevel 레벨별 비용
- [x] MetaProgression: 신규 getter — 메소 획득 배율·보상 확률 %p·이속 배율·대시 공격력 %p·상점 초기가/상승률·시작 아이템·콤보 유지·노드 재설정 횟수
- [x] 점수 공식 단일화: `GameStateManager:ComputeRunScore()` + `GameConstants.ScorePer*` 4종 계수화 — GameClear/GameOver 공통 호출
- [x] 문서 정정 (stage_design_doc_ver3 §4.5·§7 표 + AwardScore 주석) + meta_upgrade_doc_ver2 저장소 반입
- [x] Verify: 빌드 클린 + 런타임 로그 PASS — 선형 비용(meso 4→6→8), 환불 역순(+8→+6→+4), 왕복 손실 0(101→101),
      얕은 강화 회귀 없음(life cost=3), 공식 28/12/2 시나리오 일치, 기존 저장 로드 정상

## Notes / decisions

- 엘리트 ×2는 문서(08-02)가 엘리트(MR-AN, 08-06) 이전이라 미기재 — MR-AN 해석(일반1/엘리트2/보스3) 유지하고 층보너스만 추가.
- 패링 숙련(§3.1-6)은 §7-1 미확정(MR-AP ImpactDelay 개편으로 체감 약화 우려) — 일단 문서 수치대로 넣고 재설계/삭제는 MR-E 튜닝에서.
- §7 미확정(보스 배수 ×5, 이속 +34.6%, 상점 이중 완화, base 제안값, 층 계수)은 전부 MR-E 검증 항목 — 수치는 인스펙터 편집 가능해야 함(MR-F 원칙).
- 점수 공식 변경 비소급 (기존 적립분 유지).

## Verify

Maker play → 치트로 점수 지급 → 반복 강화 연속 구매(비용 증가 로그) → 연속 환불(잔액 원복) → 게임오버/완주 각 1회 점수 로그에 층보너스 포함 확인.
