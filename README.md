# MapleRush

넥슨 메이플스토리 월드(MSW) 위에서 mLua로 만든 4인 팀 로그라이크 액션 게임입니다. 해커톤 프로젝트로 출발해 2026.06 ~ 2026.08 동안 개발했습니다.

![MapleRush 키 아트](docs/readme-cover.jpg)

- 기술 MapleStory Worlds, mLua, Git

## 게임

- **런 진행** — 노드를 골라 스테이지를 이어 가는 구조. 일반·엘리트·이벤트 스테이지와 보스전이 있고, 클리어 후에는 엔드리스 모드로 이어집니다.
- **전투** — 공격 예고(텔레그래프) → 판정 유예 → 패링 구간으로 나뉜 근접 전투. 대시와 슬로우모션, 콤보 HUD, 히트 피드백.
- **적** — 추적·근접·원거리 적과 투사체, 엘리트 수정자, 그로기 게이지가 있는 보스.
- **성장** — 런 안에서는 능력(Ability) 보상과 상점, 런 밖에서는 메타 강화(Meta Progression).
- **기록** — 런 타이머와 랭킹, 이벤트 발견 기록.
- **연출** — WebView 인트로 컷신, 전장 이펙트, 로딩·클리어·게임오버·회귀 오버레이, 튜토리얼.

## 구조

```text
RootDesk/MyDesk/        게임 스크립트 (mLua)
  Core/                 전투 프리미티브, 히트 피드백, 입력 라우터, 시계
  Player/               전투 · 대시 · 아이템 · 능력, 슬로우모션
  Enemy/  Enemy/Boss/   추적 · 근접 · 원거리 적, 엘리트 수정자, 투사체, 보스
  Telegraph/  Combo/    공격 예고 렌더링, 콤보
  Stage/  Event/        스테이지 · 층 · 게임 상태 · 보상, 이벤트 스테이지
  Meta/  Shop/          메타 강화, 상점
  RankingBasic/  Record/  랭킹, 런 기록
  UI/  Cutscene/  Tutorial/  Sound/  Map/
ui/                     MSW UI 그룹 (.ui)
docs/                   설계 문서 — 스테이지 · 보스 · 능력 · 메타 강화 · 이벤트 스테이지 · 히트 피드백 · 랭킹
tickets/                작업 단위 티켓 (MR-xx)
Environment/            MSW 네이티브 타입 정의
```

## 개발 방식

설계 문서를 `docs/`에 먼저 쓰고, 작업은 `tickets/`의 티켓 하나가 파일 하나에 대응하도록 나눠 병렬로 진행했습니다. 2개월 10일 동안 PR 118개가 머지되었습니다.

## 링크

- 프로젝트 상세 (Notion): [MapleRush](https://military-guanaco-a36.notion.site/3cfa22a554398152907ad2967c7ab2c4)
- 포트폴리오: [Notion](https://military-guanaco-a36.notion.site/352a22a5543980f5be50d4660a744e8e) · [PDF](https://drive.google.com/file/d/11B7ugR6RwQhI4dSEP5VHTsIx2B1_gTAP/view)
