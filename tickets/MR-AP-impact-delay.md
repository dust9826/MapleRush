---
id: MR-AP
title: 공격 예고 개편 — 이펙트 선행 + 판정 유예 (ImpactDelay) + 패링창 주황구간 전용화
status: review
owner: dust9826
area: mixed
touches: [RootDesk/MyDesk/Core/GameConstants.mlua, RootDesk/MyDesk/Enemy/EnemyMelee.mlua, RootDesk/MyDesk/Enemy/EnemyRanged.mlua, RootDesk/MyDesk/Enemy/Boss/BossController.mlua, RootDesk/MyDesk/Telegraph/TelegraphService.mlua, RootDesk/MyDesk/Telegraph/TelegraphRenderer.mlua, RootDesk/MyDesk/Effect/EffectTable.csv, RootDesk/MyDesk/Sound/SoundTable.csv]
depends_on: [MR-T]
branch: "feat/MR-AP-impact-delay"
created: 2026-08-07
updated: 2026-08-09
---

# 공격 예고 개편 — 이펙트 선행 + 판정 유예 (ImpactDelay)

## Goal
이펙트와 데미지가 같은 순간에 터지는 현행 구조를, **이펙트를 hitAt에 먼저 출력하고 판정을 ImpactDelay(0.20/0.25s)만큼 유예**하는 구조로 개편한다. 예고를 놓쳐도 보고 반응할 수 있는 2차 창이 생기고, 패링창은 주황 구간(`[hitAt, hitAt+ImpactDelay]`) 전용으로 재정의된다("보이는 대로 정확히").

**설계 문서(구현 스펙 원본): `docs/attack-impact-delay-design.md`** — 착수 시 전문 Read 필수. 수치·색 규칙·이펙트/사운드 RUID 배정표·파일별 변경 매핑이 전부 여기 있다.

## Acceptance criteria
- [ ] 잡몹(근접·원거리) + 보스 9패턴 전부: 이펙트가 hitAt에 출력되고 판정은 `ImpactDelay` 후 해소된다 (패링가능 0.20s / 불가 0.25s)
- [ ] 패링 유효 구간 = `[hitAt, hitAt+ImpactDelay]` (주황 구간과 정확히 일치). `ParryWindowLead` 선행창 제거 — 노랑 구간 패링 불가
- [ ] 게이지 3색: `parryable=true` 노랑→(hitAt)주황 전환 유지, `parryable=false` 빨강 고정 + 마지막 구간 알파 상승. `BuildPatterns`의 `parryable` 배정(노랑 5 / 빨강 4)은 변경 없음
- [ ] 투사체 발사(`SpawnProj`)는 hitAt 그대로 (비행 시간이 회피 창) — 근접·광역 박스 판정만 유예
- [ ] 잡몹 4종 공격 후 이펙트 등록(예고 게이지와 같은 크기, 라이오너는 0.5s 선형 페이드아웃 — `fadeout` 컬럼 신설) + 무음 3건 사운드 배선(`sfx_atk_pepe` / `sfx_atk_jrbulldog` / `sfx_boss_snowman_atk3`, enabled=TRUE)
- [ ] 회귀: 예고 좌표=판정 좌표 일치 / 사망·그로기·그레이스·스테이지 리셋에 게이지 잔류 없음 / 보스 사망 시 유예 중 판정이 사후 피격 유발 안 함 / 3테마 배경에서 3색 판별 가능
- [ ] `ResolvePattern` 분리 시 자기파괴 가드(`isvalid(self.Entity)`)를 이펙트 단계·판정 단계 양쪽에 유지 (LEA-2011 회귀 방지)

## Subtasks
- [x] `docs/attack-impact-delay-design.md` 전문 Read + MR-T done 정리 (2026-08-07)
- [x] GameConstants: `ImpactDelayParryable`(0.20) / `ImpactDelayUnparryable`(0.25) / `TelegraphColorOrange` 신설, `ParryWindowLead/Trail` 제거
- [x] CombatPrimitives: 레코드에 `impactDelay` 저장(+expireAt 연장), `TryParry`/`TryParryOBB` 창 = `[hitAt, hitAt+impactDelay]`
- [x] EnemyMelee: windup→**impact 상태 신설**→판정. hitAt에 종족 이펙트+atk sfx(윈드업 시작→hitAt 이동), hit관통 가드에 impact 포함
- [x] EnemyRanged: 발사=hitAt 유지(§7.1), 발사 후 레인 `telegraphLinger`(ImpactDelay) 동안 주황 유지 후 Hide
- [x] BossController: `ResolvePattern` → `FirePattern`(hitAt: fx/발사/발동음) + `ResolvePattern`(판정) 분리. `CancelWindup`이 impact도 커버. 자기파괴 가드 양쪽 유지
- [x] TelegraphRenderer 3색: elapsed>=windup 시간 유도 전환(노랑→주황 / 빨강 알파상승 FillAlpha→0.95), 만료 windup+delay+1s
- [x] EffectTable: `fadeout` 컬럼+파싱+`Fade()`/`PlayEffectFaded()`(스텝 교체 페이드), 잡몹 4종 행 추가 / SoundTable 3건 RUID+enabled=TRUE
- [x] EnemyChaser: 접촉 시(=hitAt) 종족 이펙트+atk sfx 배선 (0.5s 게이트)
- [x] **런타임 검증 PASS** (2026-08-07, 라이브 로그 증거 — 아래 "검증 결과"):
  - 패링창 결정적 테스트: 노랑(dt=-0.2 / **dt=-0.1 구선행창 구간**)=불성립, 주황(dt=+0.12, 구 trail 0.05 초과)=**성립**, 늦음(dt=+0.30)=불성립, rec.impactDelay=0.2
  - 근접 실전: `E1 windup start → impact fx at hitAt (delay=0.2s) → PLAYER HIT` 체인 정상
  - 원거리: aim LOCKED → 발사(hitAt) → 레인 linger maxLinger=0.2 → 만료 후 telegraphId=0 정리
  - 보스: P-E1(parryable, delay=0.2) / P-E3(광역, delay=0.25) 각각 windup→FirePattern(hitAt fx)→판정 분리 동작
  - 회귀: 사망·리셋 후 클라 게이지 잔류 0 / **보스를 impact 중 처치 → 레코드 1건 취소 + 사후 피격 없음**(dead/pending 전부 false) / 이펙트 트래킹 리셋 정리(`cleared 1 tracked combat fx`) / 런타임 Error 0
  - 데이터: EffectTable 24/24, SoundTable 51/55(+3), delayP=0.2/delayU=0.25/주황색 로드 확인
- [x] PR #113 (base=master) — 2026-08-09
- [ ] (이월) 이펙트 크기·연출 눈 튜닝 — CSV `scalex`/`scaley`만 조정. **피드백: 원본 라이오너 얼룩은 흙 느낌으로 더 넓게 흩뿌려져 있고 크며, 먼지가 더 많아야 함**(먼지에 가려지는 것은 의도된 연출). 현재값 라이오너/화이트팽 2/1.5.
- [ ] (이월) 3테마 배경에서 노랑/주황/빨강 판별 최종 확인 → MR-E

## Notes / decisions
- 쿨타임 보정 없음 — 템포 조정은 `ImpactDelay` 단일 노브로만 (MR-T 실측 9패턴 쿨타임 보존, 재검증 범위 최소화)
- 노랑 구간에 평타 치면 딜은 들어가지만 패링 불성립 + 평타쿨 0.5s > 주황 0.20s → 그 공격은 패링 불가 (의도된 페널티, 추가 구현 없음)
- MR-E 플레이테스트에서 패링 성공률 너무 낮으면 0.20 → 0.25로 상향 (광역과 통일되는 이점)
- 빨강은 보스 광역 4패턴뿐 (엘리쟈 2 / 스노우맨 1 / 자쿰 1). 점멸 금지 원칙 계승
- 변종 모델(_WhiteFang/_Pepe/_JuniorBulldog) SpriteRUID는 공개 인덱스 404 — 부록 A 배정표는 추정이므로 착수 시 Maker 실물 확인

### 구현 시 확정한 설계 편차 (2026-08-07)
- **`SetCommitted(id)` RPC 대신 시간 유도 전환**: 클라 렌더러가 `elapsed >= windup`(=게이지 가득=hitAt)에 색을 바꿈. 필 완성과 정확히 동기 + RPC 불필요. impactDelay는 parryable에서 유도(서버 레코드와 동일 규칙)라 Show 시그니처 불변.
- **원거리(잡몹·보스) 발사는 hitAt 그대로** (§7.1 우선): 발사 지연 대신 레인이 발사 후 ImpactDelay 동안 주황으로 남아 위험 레인 고지. §3.1의 "잡몹 원거리 주황 0.20s"는 이 linger로 해석.
- **보스는 ranged도 impact 단계를 거침** → 다음 패턴 선택이 ImpactDelay만큼 늦어짐(전 패턴 균일, 쿨 보정 없음 원칙 부합).
- **페페/주니어불독(접촉형 체이서) 배선**: 접촉 순간 = hitAt로 보고 EnemyChaser가 이펙트+atk sfx 재생(0.5s 스팸 게이트). 이게 §5.1/§6 등록분의 실제 재생처.
- **fadeout 구현**: 엔진에 재생 중 알파 갱신 API 없음 → `isLoop=true` 재생을 5스텝으로 교체(선형 근사, EffectTable.PlayEffectFaded). 전 시리얼 Track → 스테이지 리셋 일괄 제거 유지.
- PlayerAbility의 원형 패링(TryParry 비-OBB 경로)도 같은 주황 창을 공유(의도된 통일).

## Verify
- 스크립트 구동 테스트: StartStage로 잡몹/보스 직행 → 노랑→주황 전환·이펙트 선행·판정 유예를 logs + screenshot으로 확인
- 패링: 노랑 구간 입력 → 불성립 + 쿨 소모 / 주황 구간 입력 → 성공
- §8.2 회귀 체크리스트 전 항목 통과
