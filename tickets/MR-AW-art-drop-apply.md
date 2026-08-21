---
id: MR-AW
title: 아트 드랍 적용 — 스토리 컷씬 7장 리메이크 교체 + 테마 일러 6장 로딩 풀 + 타이틀 배너 리메이크
status: in-progress
owner: dust9826
area: mixed
depends_on: []
touches: [RootDesk/MyDesk/Cutscene/CutsceneController.mlua, RootDesk/MyDesk/UI/SelectBackdrop.mlua, RootDesk/MyDesk/UI/LoadingOverlay.mlua, ui/LobbyGroup]
branch: feat/MR-AW-art-drop
created: 2026-08-22
updated: 2026-08-22
---

# 아트 드랍 적용 (2026-08-22 수령분)

수령 아트 2벌 적용:
- `스토리컷씬/` 1~7.jpg (4000×2250, 16:9) — 기존 인트로 컷씬 7장면 리메이크
- `배너 리메이크, 신규 일러/` — 테마별 세로 일러 6장(오르비스/엘나스/폐광 ×2, 2000×2613) + 타이틀 배너 1장(1920×1080 키아트)

## Goal

- 컷씬 7장면 RUID 교체 (`CutsceneController.scenes`) — 업로드는 기존과 동일하게 계정 리소스 저장소(sprite/object).
- 로딩/배경 일러 풀에 테마 일러 6장 추가. 세로형이 1920×1080 스프라이트에 찌그러지지 않도록 풀을 `{ruid,w,h}`로 확장하고 LoadingOverlay가 cover(비율 유지 + 크롭) RectSize를 계산.
- 타이틀 배너: 로비 배경을 랜덤 스토리 일러 대신 배너 키아트 고정으로. 기존 `Root/Title` 로고 스트립은 배너에 로고가 박혀 있어 숨김.

## Acceptance criteria

- [ ] 인트로 컷씬 7장면이 새 일러로 재생 (블링크 전환/타자기 기존 동작 유지)
- [ ] 로딩화면에서 세로형 일러가 왜곡 없이 cover 크롭으로 표시, 기존 16:9 일러 회귀 없음
- [ ] 로비 배경 = 새 배너 키아트, 로고 이중 표시 없음
- [ ] 빌드 클린 + 런타임 로그 확인 (Maker 재연결 후)

## Subtasks

- [x] 14장 계정 리소스 업로드 (cut_v2_1~7 / illust_{theme}_{n} / banner_title_v2) — RUID는 코드 참조
- [x] CutsceneController.scenes RUID 교체 (16:9 동비율이라 w/h 유지)
- [x] SelectBackdrop 풀 {ruid,w,h} 확장 + 테마 6장 추가 + LobbyIllust(배너)
- [x] LoadingOverlay cover RectSize 계산 + 로비 배경 배너 분기
- [x] LobbyGroup Root/Title 숨김 (enable=false)
- [ ] Verify (Maker MCP 이번 세션 미연결 — refresh→play 런타임 확인 이월)

## Notes / decisions

- 계정 업로드 스프라이트 런타임 unavailable 함정(06-29 메모)은 컷씬 일러에는 해당 없음 — 기존 컷씬 8장이 전부 계정 리소스(sprite/object)로 확인됨.
- 테마별 로딩화면(엘나스 진입 시 엘나스 일러) 배선은 후속 — 현재 로딩 시점엔 테마 미확정 케이스가 있어 이번엔 랜덤 풀 편입까지만.
