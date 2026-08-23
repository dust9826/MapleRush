---
id: MR-AW
title: 아트 드랍 적용 — 스토리 컷씬 7장 리메이크 교체 + 테마 일러 6장 로딩 풀 + 타이틀 배너 리메이크
status: review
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

- [x] 14장 리소스 업로드 — ★그룹(euc1F) 스토리지로 재업로드 (cut_v3_1~7 / illust_*_g / banner_title_v2_g). 계정 스토리지 업로드분(cut_v2_* 등)은 월드 런타임 로드 불가(흰 화면)로 폐기.
- [x] CutsceneController.scenes RUID 교체 (16:9 동비율이라 w/h 유지)
- [x] SelectBackdrop 풀 {ruid,w,h} 확장 + 테마 6장 추가 + LobbyIllust(배너)
- [x] LoadingOverlay cover RectSize 계산 + 로비 배경 배너 분기
- [x] ~~LobbyGroup Root/Title 숨김~~ → 원복(enable=true). 로비 배경은 유튜브 영상이 덮고 있어 배너가 안 보임 → 로고 스트립을 다시 켜고 배너는 영상 폴백으로 유지.
- [x] Verify — Maker 라이브 검증: 그룹 리소스 렌더 PASS(엘나스 세로형 cover 크롭 실측), 컷씬/로비/로딩 재생 확인. 최종 RUID로 refresh→play 재확인 완료.

## Notes / decisions

- ★근본 원인 확정: **그룹 월드는 그룹 소유(ownerType=1) 리소스만 런타임 로드 가능**. MCP 계정 스토리지 업로드(ownerType=0)는 썸네일/메타는 정상이지만 월드 런타임에서 텍스처 로드 실패(흰 화면, 로그 무). 06-29 'unavailable 함정'의 정체. → `asset_create_group_resource_storage_item(groupCode=euc1F)` 2단계 플로우로 해결(정상 렌더 실측).
- 구 컷씬 RUID 중 1·2번("1"/"2", 7월 Maker 업로드)은 이번 드랍 cut1/cut2와 동일 파일(크기 +79B mod 헤더 일치), 3~7번은 구버전 → 전체를 cut_v3_*로 통일 교체.
- 로비 배경의 실체는 LobbyGroup 풀스크린 유튜브 영상(LobbyController가 로비 표시 때마다 Play()). 이전의 '랜덤 일러 로비 배경'도 사실 영상 뒤에 가려져 있었음. 배너는 ShowLoading(false) 경로로 영상 뒤 폴백.
- **인트로는 WebView HTML 컷씬(gh-pages)이 메인으로 확정**(유저 결정). gh-pages `cutscene/assets/1~7.jpg`에 리메이크 7장 반영 + TEMP 6/7 교대 매핑 제거(ea2c75c), 게임 URL 캐시버스트 v=5. 장면 매칭 라이브 검증 PASS(균열 발견=cut3, 낙하=cut6). 네이티브 컷씬은 웹 미로드 시 폴백으로 잔존(신규 아트 적용 상태).
- 테마별 로딩화면(엘나스 진입 시 엘나스 일러) 배선은 후속 — 현재 로딩 시점엔 테마 미확정 케이스가 있어 이번엔 랜덤 풀 편입까지만.
- 계정 스토리지에 남은 사장 리소스 14건(cut_v2_1~7, illust_* 무접미, banner_title_v2)은 미사용 — 혼동 방지를 위해 추후 삭제 후보.
