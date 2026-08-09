---
id: MR-AS
title: 메타 강화 화면 재편 (3탭 + 세로 스크롤 + 반복 강화 게이지/다음 비용 표기)
status: todo
owner: unassigned
area: ui
depends_on: [MR-AQ]
touches: [ui/MetaUpgradeGroup.ui, RootDesk/MyDesk/UI/MetaUpgradeController.mlua]
branch: ""
created: 2026-08-09
updated: 2026-08-09
---

# 메타 강화 화면 재편

`docs/meta_upgrade_doc_ver2.md` §5. 10종 2탭 화면을 **20종 3탭**(능력치 10 / 능력 5 / 유틸리티 5)으로 재편.

## Goal

- 탭 3개: 능력치 / 능력 / 유틸리티.
- 리스트 세로 스크롤 (능력치 탭 10종). 정렬: 얕은 강화 → 반복 강화는 탭 최하단, 사이 구분선/섹션 헤더.
- 반복 강화 표기: `Lv 12 / 25` + **다음 레벨 비용**(`다음: 27`) + 진행 **게이지 바** (얕은 강화는 기존 점 표기 유지).
- 무언어 원칙: 숫자·아이콘 위주, 설명은 호버 툴팁 (MR-AK `ItemTooltip` 일반화 재사용).

## Acceptance criteria

- [ ] 3탭 전환으로 20종 전 항목 열람 가능, 능력치 탭 스크롤 동작
- [ ] 반복 강화 행: 현재 레벨/최대 + 다음 비용이 레벨 오를 때마다 갱신 + 게이지 바 진행 표시
- [ ] 구매/환불 버튼 동작 기존 유지 (MetaScore 갱신 시 RefreshAll 경로)
- [ ] 설명 툴팁 호버 표시

## Subtasks

<작업 시작 시 작성>
- [ ] ...

## Notes / decisions

- 항목 데이터(20종 meta 테이블·레벨별 비용)는 MR-AQ 산출물 — UI는 `GetCost(id, level+1)` 표시만.
- 신규 10종 효과가 아직 미배선(MR-AR 전)이어도 구매/표시는 가능 — 병행 작업 OK.
- ⚠ 기존 경로 위 서브트리 재구성 함정(메모리: 증분 병합 자식 미적재 → 루트 개명 회피, stretch 앵커 스프라이트 미렌더) 주의.

## Verify

Maker play → 로비 → 메타 강화 화면: 탭 전환/스크롤/구매·환불/게이지·비용 갱신/툴팁 스크린샷 + 로그.
