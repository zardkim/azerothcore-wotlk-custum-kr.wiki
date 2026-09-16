# 모듈 상세 — D. 외부(커뮤니티) 모듈

[사용 모듈 목록](사용-모듈-목록)의 D 카테고리(19개) 상세 설명입니다. 다른 카테고리는
[A·B. 플레이어봇](모듈-상세-A-B-플레이어봇) / [C. 공식 모듈](모듈-상세-C-공식모듈-1) 페이지 참고.

---

### mod-individual-progression

- **저장소**: https://github.com/ZhengPeiRu21/mod-individual-progression
- **설명**: 확장팩별 콘텐츠를 "그 시절 그대로" 단계적으로 열어주는 진행형 서버 모듈
  (Vanilla → TBC → WotLK). 캐치업 메커니즘을 없애고, 각 확장팩의 초반 경험을
  그대로 재현하는 데 초점을 둡니다. Playerbots/NPCbots와 함께 쓰는 걸 권장.
- **기본 적용 방법**: `auth`/`characters`/`world` 3개 DB에 걸쳐 155개 SQL 파일 —
  자동 반영. 진행 단계(tier)는 설정 파일로 조절.

### mod-ollama-chat

- **저장소**: https://github.com/DustinHendrickson/mod-ollama-chat
- **설명**: 로컬 Ollama LLM을 이용해 봇이 실제 대화처럼 채팅하게 만드는 모듈.
  README에 "LLM은 실제로 사고하지 않고 패턴 기반으로 다음 단어를 예측할 뿐"이라는
  주의 문구가 명시돼 있고, 로컬 LLM을 돌리는 특성상 서버 부하가 커질 수 있습니다.
- **기본 적용 방법**: **수동 조치 필요** — ① 외부 Ollama 서버를 별도로 띄워야
  하고, ② 이 모듈과 플레이어봇 기본 채팅이 충돌하지 않도록 `playerbots.conf`에
  `AiPlayerbot.EnableBroadcasts/RandomBotTalk/RandomBotEmote/
  RandomBotSuggestDungeons/EnableGreet/GuildFeedback/RandomBotSayWithoutMaster`를
  전부 `0`으로 꺼야 합니다.

### mod-arac (All Races All Classes)

- **저장소**: https://github.com/heyitsbench/mod-arac
- **설명**: 종족-직업 조합 제한을 없애서 모든 종족으로 모든 직업을 만들 수 있게
  합니다.
- **기본 적용 방법**: **수동 조치 필요** — world DB에 `arac.sql` 적용 확인 +
  클라이언트에 `Patch-A.MPQ` 배포 + 서버/클라이언트 DBC 갱신이 전부 필요합니다.
  적용 전 DB 백업 권장(모듈 자체 안내).

### BGQueueChecker

- **저장소**: https://github.com/AnchyDev/BGQueueChecker
- **설명**: 전장(배틀그라운드) 대기열 상태를 점검/보정하는 모듈 (README 없음,
  `data/sql/db-auth` 기준 SQL 6개 포함).
- **기본 적용 방법**: SQL 자동 반영, 컴파일 후 별도 설정 없이 동작.
- **빌드 이력**: `CanJoinInBattlegroundQueue` 훅이 코어에서 `OnPlayerCanJoinInBattlegroundQueue`로
  이름이 바뀌면서 컴파일 에러가 났던 이력이 있음 — 이미 수정 반영됨
  ([트러블슈팅](트러블슈팅#컴파일-에러-65개-모듈-빌드-시) 참고).

### mod-challenge-modes

- **저장소**: https://github.com/ZhengPeiRu21/mod-challenge-modes
- **설명**: 하드코어/세미하드코어/자체제작 장비만 착용/저품질 장비만 착용/저속
  경험치/퀘스트 경험치만 등 다양한 "챌린지 모드"를 캐릭터별로 선택할 수 있게
  합니다. 레벨 1(또는 죽음의 기사는 55)에서 시작 구역 근처 "도전의 신단"과
  상호작용해 활성화합니다.
- **기본 적용 방법**: SQL 자동 반영. 보상(아이템/칭호/특성점수/경험치 배율)은
  설정 파일에서 조절.
- **빌드 이력**: `OnPlayerResurrect` 훅의 세 번째 인자가 코어에서 `bool`이 아니라 `bool&`로
  바뀌면서 컴파일 에러가 났던 이력이 있음 — 이미 수정 반영됨
  ([트러블슈팅](트러블슈팅#컴파일-에러-65개-모듈-빌드-시) 참고).

### mod-changeablespawnrates

- **저장소**: https://github.com/justin-kaufmann/mod-changeablespawnrates
- **설명**: 접속자 수에 따라 몬스터 리스폰 속도를 동적으로(또는 고정 배율로)
  조절합니다.
- **기본 적용 방법**: **수동 조치 필요** — `custom_creature` 테이블 생성 SQL
  (`data/sql/db-world/base/custom_creature.sql`)이 실제로 적용됐는지 반드시
  확인하세요.

### mod-TimeIsTime

- **저장소**: https://github.com/dunjeon/mod-TimeIsTime
- **설명**: 낮/밤 주기 속도를 조절합니다(기본 1.0 = 블리자드 그대로, 60.0 = 24분에
  하루).
- **기본 적용 방법**: SQL 없음. 설정 파일(`mod-time_is_time.conf.dist`)의 배율
  값만 조절하면 됩니다.

### mod-dead-means-dead

- **저장소**: https://github.com/kjack9/mod-dead-means-dead
- **설명**: 던전/레이드/월드의 크리처 리스폰을 커스터마이징(기본값: 던전/레이드
  리스폰 비활성화)합니다.
- **참고**: 인스턴스가 메모리에서 언로드되면(`worldserver.conf`의
  `Instance.UnloadDelay`) 리스폰 타이머가 원래대로 리셋됩니다 — 이 저장소에서
  `Instance.UnloadDelay = 0`으로 튜닝해둔 이유 중 하나가 이 모듈 때문입니다.
- **기본 적용 방법**: `db-auth` 기준 SQL 7개 자동 반영. 세부 리스폰 정책은
  `mod_dead_means_dead.conf`에서 조절.
- **빌드 이력**: `OnLogin` 훅이 코어에서 `OnPlayerLogin`으로 이름이 바뀌면서 컴파일 에러가
  났던 이력이 있음 — 이미 수정 반영됨
  ([트러블슈팅](트러블슈팅#컴파일-에러-65개-모듈-빌드-시) 참고).

### mod-dynamic-loot-rates

- **저장소**: https://github.com/hallgaeuer/mod-dynamic-loot-rates
- **설명**: 던전과 레이드에 서로 다른 루트 배율을 적용할 수 있게 합니다.
  AzerothCore 코어의 특정 PR([#17456](https://github.com/azerothcore/azerothcore-wotlk/pull/17456))에
  의존합니다.
- **기본 적용 방법**: SQL 자동 반영, 배율은 설정 파일에서 조절.
- **빌드 이력**: [mod-pvp-zones](모듈-상세-C-공식모듈-2#mod-pvp-zones)와 전역 변수 `config`를
  둘 다 `static` 없이 선언해서 링커 심볼 충돌이 났던 이력이 있음 — 양쪽에 `static`을 추가해
  수정됨 ([트러블슈팅](트러블슈팅#컴파일-에러-65개-모듈-빌드-시) 참고).

### mod-improved-bank

- **저장소**: https://github.com/silviu20092/mod-improved-bank
- **설명**: 은행 기능을 확장하는 모듈(README 없음, `db-auth` 기준 SQL 9개 포함).
- **기본 적용 방법**: SQL 자동 반영.

### mod-junk-to-gold

- **저장소**: https://github.com/noisiver/mod-junk-to-gold
- **설명**: 회색(쓰레기) 아이템을 루팅하는 즉시 자동으로 팔아 골드로 바꿔줍니다.
- **기본 적용 방법**: SQL/설정 없음 — 컴파일만으로 바로 동작.

### mod-reagent-bank

- **저장소**: https://github.com/ZhengPeiRu21/mod-reagent-bank
- **설명**: 시약(reagent) 전용 은행 탭을 추가합니다(README 없음, `db-auth` 기준
  SQL 5개).
- **기본 적용 방법**: SQL 자동 반영.

### mod-npc-spectator

- **저장소**: https://github.com/Gozzim/mod-npc-spectator
- **설명**: 명령어 대신 NPC와 상호작용으로 투기장 관전(spectate) 기능을 쓸 수
  있게 해주는 NPC를 추가합니다.
- **기본 적용 방법**: `db-world` SQL(`ArenaSpectator.sql`) 자동 반영, 컴파일만
  하면 동작.

### mod_weather_vibe

- **저장소**: https://github.com/hermensbas/mod_weather_vibe
- **설명**: 지역별로 날씨에 "분위기"를 부여합니다 — 엘윈숲의 안개 낀 아침,
  덕우드의 음산한 날씨, 윈터그라스프의 매서운 눈보라 등. 날씨가 갑자기 바뀌지
  않고 계절/지역에 맞게 서서히 전환됩니다.
- **⚠️ 필수 설정**: 모듈 자체 README에 명시된 대로, `worldserver.conf`에서
  **`ActivateWeather = 0`**으로 꺼야 기본 `WeatherMgr`와 충돌하지 않습니다 — 이
  저장소의 `worldserver.conf.dist` 튜닝이 바로 이 요구사항을 반영한 것입니다.
- **기본 적용 방법**: SQL 없음. 위 `ActivateWeather=0` 설정 + 모듈 자체 설정
  파일(`mod_weather_vibe.conf.dist`)의 지역별 프로필 조절.

### mod-fly-anywhere

- **저장소**: https://github.com/abracadaniel22/mod-fly-anywhere
- **설명**: 아웃랜드에서 비행이 가능해지는 시점(전문 기승술, 60레벨)부터 구
  대륙(동부 왕국/칼림도어)과 BC 시작 지역에서도 바로 비행할 수 있게 합니다.
- **기본 적용 방법**: **수동 조치 필요** — 설치 스크립트가 서버의
  `AreaTable.dbc`를 교체합니다(자동 백업 `AreaTable.dbc.backup` 생성). **클라이언트에도
  `Patch-O.mpq` 배포 + 캐시 클리어 안내가 필요**하고, 서버 DBC 교체 여부를 반드시
  확인하세요.

### mod-dungeon-clear

- **저장소**: https://github.com/jrad7/mod-dungeon-clear
- **설명**: 플레이어봇 탱커가 보스에서 보스로 던전을 자동으로 돌게 만드는
  모듈(길찾기는 실시간 네비메시 기반, 하드코딩된 경로 없음). 전용 클라이언트
  애드온([mod-dungeon-clear-addon](https://github.com/jrad7/mod-dungeon-clear-addon))으로
  On/Off/Skip/Pause 조작 가능.
- **⚠️ 기본 비활성화**: 이 저장소에서는 기본적으로 꺼둔 상태로 배포합니다
  (`install-logs/manual-steps.txt` 기준).
- **기본 적용 방법**: SQL 없음. 켜려면 설정 파일(`mod_dungeon_clear.conf.dist`)에서
  활성화.

### mod-leech

- **저장소**: https://github.com/ZhengPeiRu21/mod-leech
- **설명**: 데미지를 줄 때 그만큼 체력을 회복시켜주는(흡혈) 모듈.
- **기본 적용 방법**: SQL 없음, 설정 파일(`leech.conf.dist`)로 흡혈 비율 조절.

### mod-no-hearthstone-cooldown

- **저장소**: https://github.com/BytesGalore/mod-no-hearthstone-cooldown
- **설명**: 귀환석(Hearthstone) 재사용 대기시간을 없앱니다. `PlayerScript::OnLogin`
  훅만 사용하는 가벼운 모듈.
- **기본 적용 방법**: SQL 없음. 설정 파일 CMake가 자동 복사, 별도 조치 불필요.

### mod-aoe-loot

- **저장소**: https://github.com/TerraByte-tbwps/mod-aoe-loot
- **설명**: 반경 내 여러 시체를 한 번에 루팅할 수 있게 해주는 모듈(원래는 편의
  기능이 목적).
- **⚠️ 알려진 문제 + 기본 비활성화**: 모듈 자체 README에 "최근 패킷 변경으로
  인해 현재 정상 동작하지 않음(작업 중)"이라고 명시돼 있습니다. 이 저장소의
  Docker 이미지 빌드 과정에서도 실제로 `Item* pItem`이 전역 `::Item`과
  `WorldPackets::Item` 사이에서 모호하다는 컴파일 에러를 일으켰고(`::Item*`으로
  명시해서 수정 — [트러블슈팅](트러블슈팅#컴파일-에러-65개-모듈-빌드-시) 참고),
  컴파일은 되지만 기능 자체가 정상 동작하지 않아서 **기본적으로 비활성화 상태로
  배포**합니다.
- **기본 적용 방법**: 위 문제로 인해 현재는 권장하지 않음. 필요하면 모듈
  저장소의 최신 상태를 먼저 확인하세요.

## 관련 문서

- [사용 모듈 목록](사용-모듈-목록)
- [모듈 상세 — A·B. 플레이어봇](모듈-상세-A-B-플레이어봇)
- [모듈 상세 — C. 공식 모듈](모듈-상세-C-공식모듈-1)
