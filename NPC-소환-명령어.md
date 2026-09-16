# 모듈 NPC 소환 명령어

여러 모듈이 제공하는 기능형 NPC는 GM 명령어로 직접 소환해서 사용합니다. 아래는 자주 쓰이는
소환 ID를 한곳에 정리한 표입니다.

| NPC / 기능 | 명령어 | 제공 모듈 |
|---|---|---|
| 야수 조련사 (Beast Master) | `.npc add 601026` | [mod-npc-beastmaster](모듈-상세-C-공식모듈-2#mod-npc-beastmaster) |
| 형상변환 (Transmog) | `.npc add 190010` | [mod-transmog](모듈-상세-C-공식모듈-2#mod-transmog) |
| 인스턴스/레이드 초기화 (Instance/Raid Reset) | `.npc add 300000` | [mod-instance-reset](모듈-상세-C-공식모듈-1#mod-instance-reset) |
| 재료 은행 (Reagent Bank) | `.npc add 290011` | [mod-reagent-bank](모듈-상세-D-외부모듈#mod-reagent-bank) |
| 마법부여사 (Enchanter) | `.npc add 601015` | [mod-npc-enchanter](모듈-상세-C-공식모듈-2#mod-npc-enchanter) |
| 개선된 은행 (Improved Bank) | `.npc add 200001` | [mod-improved-bank](모듈-상세-D-외부모듈#mod-improved-bank) |
| 흑마법사 소환수 이름 변경 (Warlock Pet Rename) | `.npc add 200002` | mod-morphsummon 계열 |
| 관전자 (Spectator) | `.npc add 190000` | [mod-npc-spectator](모듈-상세-D-외부모듈#mod-npc-spectator) |
| 버퍼 (Buffer) | `.npc add 601016` | [mod-npc-buffer](모듈-상세-C-공식모듈-2#mod-npc-buffer) |
| 대기열 목록 캐시 (Queue List Cache) | `.npc add 93080` | [mod-queue-list-cache](모듈-상세-C-공식모듈-2#mod-queue-list-cache-qlc) |
| 무료 전문기술 (Free Professions) | `.npc add 199999` | [mod-npc-free-professions](모듈-상세-C-공식모듈-2#mod-npc-free-professions) |
| 투기장 순위 (Top Arena) | `.npc add 55333` | [mod-top-arena](모듈-상세-C-공식모듈-2#mod-top-arena) |
| 문장 교환 (Emblem Transfer) | `.npc add 100000` | [mod-emblem-transfer](모듈-상세-C-공식모듈-1#mod-emblem-transfer) |
| 길드 하우스 (Guildhouse) | `.npc add 500030` | [mod-guildhouse](모듈-상세-C-공식모듈-1#mod-guildhouse) |
| 길드 하우스 집사 (Guildhouse Butler) | `.guildhouse butler` 또는 `.gh butler` | mod-guildhouse |
| 종족 특성 교체 (Racial Trait Swap) | `.npc add 98888` | [mod-racial-trait-swap](모듈-상세-C-공식모듈-2#mod-racial-trait-swap) |
| NPC 하위 클래스 (NPC Subclass) | `.npc add 600001` | — |

> 길드 하우스 집사는 길드가 길드 하우스를 구매한 상태여야 하며, 명령어를 사용하는 캐릭터가
> 길드 내에서 충분한 등급을 가지고 있어야 합니다.

## NPC 삭제

삭제할 NPC를 게임 내에서 클릭(타겟)으로 선택한 뒤:

```
.npc delete
```

## 참고

- `601026`, `190010`, `300000` 등 일부 NPC ID는 이 저장소의
  `src/server/apps/worldserver/worldserver.conf.dist`의 `Creatures.CustomIDs` 목록에도
  이미 포함돼 있습니다.
- 전체 GM 명령어 목록: [AzerothCore GM Commands](https://www.azerothcore.org/wiki/gm-commands)
- 봇에게 직접 명령을 내리는 채팅 명령어 목록: [mod-playerbots Playerbot Commands](https://github.com/mod-playerbots/mod-playerbots/wiki/Playerbot-Commands)

## 관련 문서

- [사용 모듈 목록](사용-모듈-목록)
- [트러블슈팅](트러블슈팅)
