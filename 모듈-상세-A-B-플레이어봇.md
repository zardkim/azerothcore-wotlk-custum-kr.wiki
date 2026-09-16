# 모듈 상세 — A. Playerbot 코어 / B. Playerbot 확장

[사용 모듈 목록](사용-모듈-목록)의 A·B 카테고리(4개) 상세 설명입니다. 나머지는
[C. 공식 모듈](모듈-상세-C-공식모듈-1) / [D. 외부 모듈](모듈-상세-D-외부모듈) 페이지 참고.

---

## A. Playerbot 코어

### mod-playerbots

- **저장소**: https://github.com/mod-playerbots/mod-playerbots
- **설명**: 서버에 "사람처럼 행동하는 봇"을 추가하는 핵심 모듈. 부캐릭터를 봇으로
  로그인시켜 파티/성장을 같이 진행할 수도 있고, 월드를 돌아다니며 퀘스트를 하는
  "랜덤 봇"도 지원합니다. 대부분의 레이드/전장을 봇이 직접 수행할 수 있고, 봇 수천
  마리를 돌려도 성능이 준수한 게 특징입니다. 이 저장소 자체가 `mod-playerbots`
  전용 코어 fork(`mod-playerbots/azerothcore-wotlk`, `Playerbot` 브랜치) 위에서
  동작합니다 — 표준 AzerothCore 코어로는 동작하지 않습니다.
- **기본 적용 방법**: 코어와 함께 컴파일되면 자동 적용. 설정은
  `conf/playerbots.conf.dist` → 배포 시 `deploy/configs/modules/playerbots.conf`.
  SQL은 `characters`/`playerbots`/`world` 3개 DB에 걸쳐 76개 파일이 있으며
  `ac-db-import`(또는 최초 DB 시딩)가 자동으로 반영합니다. 봇 숫자는
  `AiPlayerbot.MinRandomBots`/`MaxRandomBots`로 조절(`deploy/README.md` 참고).

## B. Playerbot 확장

### mod-multibot-bridge

- **저장소**: https://github.com/Wishmaster117/mod-multibot-bridge
- **설명**: 클라이언트 애드온 [MultiBot-Chatless](https://github.com/Wishmaster117/MultiBot-Chatless)와
  서버를 연결하는 다리 역할. 기존처럼 채팅 로그를 파싱하는 방식이 아니라, 구조화된
  addon-message 프로토콜(MBOT)로 봇 데이터를 갱신합니다.
- **기본 적용 방법**: 서버 모듈 설치만으로는 부족합니다 — **클라이언트에
  `MultiBot-Chatless` 애드온을 반드시 같이 배포**해야 합니다(`World of
  Warcraft/Interface/AddOns/MultiBot`). 애드온이 없으면 기능이 아예 안 보입니다.
  설정 파일: `conf/MultiBotBridge.conf.dist`.

### mod-player-bot-guildhouse

- **저장소**: https://github.com/DustinHendrickson/mod-player-bot-guildhouse
- **설명**: `mod-playerbots` + [mod-guildhouse](모듈-상세-C-공식모듈-1#mod-guildhouse) 둘
  다 필요한 통합 모듈. 주기적으로 길드 소속 봇들을 길드하우스(GM Island, zone
  876)로 들어갔다 나왔다 하게 만듭니다 — 실제 플레이어가 온라인일 때만 입장
  단계가 실행되도록 설정할 수 있고(`RequireRealPlayer`), 입/퇴장 확률·배치 크기·
  딜레이 등을 세밀하게 조절 가능합니다.
- **기본 적용 방법**: SQL 없음, 컴파일만으로 적용. 설정은
  `conf/mod_player_bot_guildhouse.conf.dist`. `mod-playerbots`와
  `mod-guildhouse`가 먼저 켜져 있어야 정상 동작합니다.

### mod-player-bot-level-brackets

> ⚠️ **이 모듈은 `mod-playerbots` 본체에 이미 병합됐습니다.** 모듈 자체 README에도
> "더 이상 필요 없음 — 원본 코드 보존 목적으로만 저장소에 남겨둠"이라고 명시돼
> 있습니다. `mod-playerbots.conf`(또는 `playerbots.conf`)에 이미
> `BotLevelBrackets.*` 설정이 있다면 **이 모듈은 꺼두세요** — 중복 실행 시
> 봇 레벨 조정 로직이 두 번 돌 수 있습니다.

- **저장소**: https://github.com/DustinHendrickson/mod-player-bot-level-brackets
- **설명**(참고용): 봇 레벨을 구간(bracket)별로 균등하게 분포시키는 기능. 특정
  구간에 봇이 몰리면 다른 구간으로 재배치합니다.
- **기본 적용 방법**: 위 경고 참고 — `mod-playerbots`에 같은 기능이 있는지 먼저
  확인하고, 있다면 비활성화하세요.
