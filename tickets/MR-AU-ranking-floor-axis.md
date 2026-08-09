---
id: MR-AU
title: 글로벌 랭킹 축 교체 — 완주 시간 → 도달 층 수 (무릉도장 방식, 모든 런 제출)
status: in-progress
owner: dust9826
area: script
depends_on: [MR-AT]
touches: [RootDesk/MyDesk/Record/RecordStorage.mlua, RootDesk/MyDesk/RankingBasic, RootDesk/MyDesk/UI/LobbyController.mlua, RootDesk/MyDesk/Stage/StageManager.mlua]
branch: feat/endless-mode
created: 2026-08-09
updated: 2026-08-09
---

# 랭킹 축 교체 (도달 층 수)

`docs/endless_mode_design_doc.md` §2.3. 완주 시간 단일 축은 무한 진행과 양립 불가(오래 갈수록 기록 악화)
→ **도달 층 > 층 내 진행도 > 소요 시간**으로 교체. `record_and_run_timer_design_doc.md`보다 본 문서가 우선.

## Goal

- `RecordStorage:SubmitRun()`: `fullClear` 조건 제거 — **모든 런**을 `EncodeScore(floor, progress, time)`로 리더보드 제출 (런 종료 시 1회).
- 런 종료 3경로 전부 제출: ①사망 ②일시정지→타이틀로(`RequestAbandonToLobby`에 `SubmitRun` **추가** — 현재 미제출 버그성 공백) ③완주 후 그만두기.
- `EncodeRankScore`/`DecodeRankClearTime`/`BestClearTime`/`fullClear` 판정 폐기.
- 리더보드 board 키 `Ranking3` → **`Ranking4`** (인코딩 자릿수 변경으로 구 점수와 혼합 정렬 불가 — Ranking2→3 전례와 동일).
- 표시: 리더보드 행 `"N층 + 시간"`, 로비 내 기록 `BestFloor`+`HasRecord` 기준, "완주 기록"→"기록".

## Acceptance criteria

- [ ] 미완주 런(1층 사망 포함)도 리더보드에 등재
- [ ] 정렬: 높은 층 > 동층 진행도 > 동진행 빠른 시간
- [ ] 일시정지→타이틀로 이탈 시 기록 제출됨 (튜토리얼 이탈은 미제출)
- [ ] 리더보드 행에 도달 층 표기, 로비 내 기록이 `BestFloor` 기준으로 표시
- [ ] board 키 `Ranking4` (빈 리더보드에서 새 출발, 키 되돌리면 원복 가능)

## Subtasks

<작업하며 갱신>

## Notes / decisions

- 런 타이머는 런 종료까지 계속 (완주 시 정지하지 않음 — MR-AV의 계속 진행 팝업과 결합).
- `stageCache`는 전밀도 유지 + 총 1,000키 상한, 초과 시 최고층 키부터 폐기 (`Persist()` 직전 정리) — §2.7.3.
