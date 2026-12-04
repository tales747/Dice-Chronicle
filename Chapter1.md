{
  "chapterId": "CH01_ASHEN_CITADEL",
  "version": "4.0.0-CLASSLESS-TO-ADVANCEMENT",
  "title": "제1장: 부러진 맹세와 잿빛 성채",
  "protagonistTitle": "회색 서약단의 귀환자",
  "nextChapterId": "CH02_FROST_SPIRE",
  "characterCreation": {
    "startingClass": null,
    "baseStats": { "STR": 5, "AGI": 5, "WIS": 5, "INT": 5, "CHA": 5 },
    "bonusStatPoints": 7,
    "minStat": 5,
    "maxInitialStat": 9,
    "startingSkillSlots": 1,
    "startingLearnedSkills": ["COMMON_HEAVY_STRIKE"],
    "equipmentSlots": ["WEAPON", "HELMET", "ARMOR", "ACCESSORY"]
  },
  "levelProgression": {
    "globalMaxLevel": 12,
    "totalChapters": 5,
    "chapterLevelRanges": {
      "CH01": { "start": 1, "end": 4 },
      "CH02": { "start": 4, "end": 7 },
      "CH03": { "start": 7, "end": 10 },
      "CH04": { "start": 10, "end": 12 },
      "CH05": { "start": 12, "end": 12, "note": "만렙(Lv.12) 완성 빌드로 최종 결전 진행" }
    },
    "skillSlotByLevel": {
      "1": 1,
      "3": 2,
      "6": 3,
      "sorcererBonusSlots": 2
    },
    "chapter1Milestones": [
      { "afterNodeId": 3, "newLevel": 2, "reward": { "maxHp": 10, "freeStatPoints": 1 } },
      { "atRoomId": "6-0", "newLevel": 3, "reward": { "maxHp": 12, "unlockClassAdvancement": true, "baseSkillSlots": 2 } },
      { "afterNodeId": 10, "newLevel": 4, "reward": { "maxHp": 10, "freeStatPoints": 2 } }
    ]
  },
  "classes": {
    "WARRIOR": {
      "id": "WARRIOR",
      "name": "전사",
      "recommendedStats": ["STR", "WIS"],
      "passive": {
        "id": "PASSIVE_WARRIOR_EXTRA_STRIKE",
        "name": "연격의 기세",
        "effect": "기본 공격 시 크리티컬 또는 다이스 합이 짝수일 때 보조 연격(1d4 + 힘 절반) 자동 추가타 발동 (Lv.5에 전투당 1회 확정 2회 공격 개방)"
      },
      "bonusSkillSlots": 0,
      "advancementGrantSkills": ["WARRIOR_BATTLE_CRY", "WARRIOR_SHATTER_BLOW"]
    },
    "ROGUE": {
      "id": "ROGUE",
      "name": "도적",
      "recommendedStats": ["AGI", "INT"],
      "passive": {
        "id": "PASSIVE_ROGUE_AMBUSH_CLOAK",
        "name": "암습 & 그림자 망토",
        "effect": "① 암습: 굴린 공격 다이스 중 홀수 눈금(1,3,5) 1개당 방어 무시 피해 +3 추가(펌블 제외) / ② 은신: 전투당 첫 피격 1회 100% 회피 + 다음 내 공격 확정 크리티컬!"
      },
      "bonusSkillSlots": 0,
      "advancementGrantSkills": ["ROGUE_SHADOW_STEP", "ROGUE_VENOM_BLADE"]
    },
    "BARD": {
      "id": "BARD",
      "name": "바드",
      "recommendedStats": ["CHA", "AGI"],
      "passive": {
        "id": "PASSIVE_BARD_EPIC_CHORD",
        "name": "전장의 서사시",
        "effect": "① 모든 대화·이벤트 다이스 판정 상시 +1 & 영감(운명 토큰) 최대치 +1(4개) / ② 더블·트리플 발동 시 HP 6% 회복 & 보스전 참전 동료 지원 위력 1.5배 증폭"
      },
      "bonusSkillSlots": 0,
      "advancementGrantSkills": ["BARD_SIREN_CHORD", "BARD_HEROIC_ANTHEM"]
    },
    "SORCERER": {
      "id": "SORCERER",
      "name": "소서러",
      "recommendedStats": ["INT", "WIS"],
      "passive": {
        "id": "PASSIVE_SORCERER_DOUBLE_CAST",
        "name": "더블 캐스팅 & 확장 기억",
        "effect": "① 장착 가능한 스킬 슬롯 +2칸 추가(최대 5칸) / ② 전투에서 공격·제어 스킬 사용 시 마력이 메아리쳐 2회 연속 발동(2타째 위력 60%)"
      },
      "bonusSkillSlots": 2,
      "advancementGrantSkills": ["SORCERER_ARCANE_BARRAGE", "SORCERER_FATE_WARP"]
    }
  },
  "skillCatalog": {
    "commonSkills": [
      {
        "id": "COMMON_HEAVY_STRIKE",
        "name": "강타 돌파",
        "tag": "FORCE",
        "source": "시작 기본 습득",
        "combatEffect": "적 방어력 2턴간 -3 + 즉시 1d4 물리 피해",
        "dialogueUsage": "[파괴] 잠긴 철문·바리케이드·장애물 물리 타격 개방"
      },
      {
        "id": "COMMON_FIRST_AID",
        "name": "응급 지혈",
        "tag": "WARD",
        "source": "노드 2 피난민 구호 습득",
        "combatEffect": "즉시 최대 HP의 20% 회복 + 디버프 1개 해제",
        "dialogueUsage": "[수호] 부상자 치료 및 오염 저항 보조"
      },
      {
        "id": "COMMON_SAND_TOSS",
        "name": "모래 뿌리기",
        "tag": "TRICK",
        "source": "노드 2 도적단 제압 습득",
        "combatEffect": "1턴간 내 회피율 +35% 상승",
        "dialogueUsage": "[기교] 시야 교란·함정 우회·기만 탈취 보조"
      },
      {
        "id": "COMMON_WAR_SHOUT",
        "name": "전장의 기합",
        "tag": "ROAR",
        "source": "노드 3 로렌과 교류 습득",
        "combatEffect": "이번 턴 공격 가중치 +4 증가",
        "dialogueUsage": "[위압] 약졸 제압 도주 (은밀 상황 사용 시 적대 발각)"
      },
      {
        "id": "COMMON_WEAK_SIGHT",
        "name": "약점 통찰",
        "tag": "MIND",
        "source": "노드 6 붉은 비문 해독 습득",
        "combatEffect": "다음 공격 시 적 방어력 50% 무시",
        "dialogueUsage": "[정신] 상대의 속내·장치 구조 파악 (유리 다이스 획득)"
      },
      {
        "id": "COMMON_FIRE_TOSS",
        "name": "화염 투척술",
        "tag": "FORCE",
        "source": "노드 8 벡스 영입 습득",
        "combatEffect": "즉시 1d6 화염 피해 + 2턴간 화상 피해 3",
        "dialogueUsage": "[파괴] 보급고 방화 및 장애물 소각"
      }
    ],
    "classSkills": [
      { "id": "WARRIOR_BATTLE_CRY", "classId": "WARRIOR", "name": "전투의 함성", "tag": "ROAR", "combatEffect": "다음 공격 피해 2배 (이번 턴 받는 피해 +15%)" },
      { "id": "WARRIOR_SHATTER_BLOW", "classId": "WARRIOR", "name": "분쇄 일격", "tag": "FORCE", "combatEffect": "적 방어력 3턴간 50% 파괴 + 1d6 추가 피해" },
      { "id": "WARRIOR_IRON_WILL", "classId": "WARRIOR", "name": "강철의 의지", "tag": "WARD", "source": "노드 7 로렌 유대 습득", "combatEffect": "2턴간 받는 피해 50% 감소 + 펌블 무시" },
      { "id": "ROGUE_SHADOW_STEP", "classId": "ROGUE", "name": "그림자 밟기", "tag": "TRICK", "combatEffect": "이번 턴 확정 회피 + 다음 공격 확정 크리티컬!(필중)" },
      { "id": "ROGUE_VENOM_BLADE", "classId": "ROGUE", "name": "맹독 칼날", "tag": "TRICK", "combatEffect": "즉시 1d4 피해 + 3턴간 매 턴 방어 무시 독 피해 4" },
      { "id": "ROGUE_EXPOSE", "classId": "ROGUE", "name": "급소 해부", "tag": "MIND", "source": "노드 7 리아 유대 습득", "combatEffect": "전투 종료까지 적 회피 0% + 방어력 40% 무시" },
      { "id": "BARD_SIREN_CHORD", "classId": "BARD", "name": "매혹의 선율", "tag": "MIND", "combatEffect": "일반 적 1턴 기절 / 보스 2턴간 가중치 -3" },
      { "id": "BARD_HEROIC_ANTHEM", "classId": "BARD", "name": "영웅의 찬가", "tag": "WARD", "combatEffect": "3턴간 공격력 +3, 방어력 +3, 아군 큰 눈 +3%" },
      { "id": "BARD_DISCORD_NOTE", "classId": "BARD", "name": "불협화음 파열", "tag": "ROAR", "source": "노드 9 밀사 심문 습득", "combatEffect": "적 다음 다이스 최소 눈 강제 + 1d6 음파 피해" },
      { "id": "SORCERER_ARCANE_BARRAGE", "classId": "SORCERER", "name": "비전 연사", "tag": "FORCE", "combatEffect": "2d4 방어 50% 무시 비전 타격 (더블 캐스팅 시 2연속 발동!)" },
      { "id": "SORCERER_FATE_WARP", "classId": "SORCERER", "name": "운명 왜곡", "tag": "MIND", "combatEffect": "다음 다이스 눈금 +2 조작 & 펌블 방지" },
      { "id": "SORCERER_MIRROR_IMAGE", "classId": "SORCERER", "name": "일렁이는 환영", "tag": "TRICK", "source": "노드 7 세라 유대 습득", "combatEffect": "이번 턴 확정 회피 + 환영 폭발 피해 6 (더블 캐스팅 시 2회 폭발)" }
    ]
  },
  "origins": [
    {
      "id": "ORIGIN_EXILED_OATHBEARER",
      "name": "추방된 옛 서약단원",
      "tagLabel": "옛 서약단원",
      "description": "바르가스와 함께 성채를 지켰던 정규 단원 출신. 옛 동료 설득과 성채 규율 파악에 유리하다.",
      "startingItem": "ITEM_HOLY_WATER"
    },
    {
      "id": "ORIGIN_MERCENARY_TACTICIAN",
      "name": "전장의 자유 용병",
      "tagLabel": "자유 용병",
      "description": "계약으로 서약단에 합류했던 실리주의 베테랑. 흥정, 심문, 적 매복 간파에 유리하다.",
      "startingItem": "ITEM_SMOKE_POWDER"
    },
    {
      "id": "ORIGIN_RIFT_SURVIVOR",
      "name": "균열 참사의 생존자",
      "tagLabel": "균열 생존자",
      "description": "기묘한 붉은 파동에서 살아남은 자. 위압, 비전 현상 직감, 물리적 돌파에 유리하다.",
      "startingItem": "ITEM_CRUSHER_WEDGE"
    }
  ],
  "consumables": [
    { "id": "ITEM_RED_HERB", "name": "붉은 약초 탕약", "combatEffect": { "type": "HEAL_PERCENT", "value": 30 }, "storyEffect": "부상자 치료 시 판정 없이 즉시 성공" },
    { "id": "ITEM_HOLY_WATER", "name": "정화의 성수", "combatEffect": { "type": "TRUE_DAMAGE_UNDEAD_BOSS", "value": 12 }, "storyEffect": "세라의 오염 결계 자동 해제 및 바르가스 2페이즈 각성 억제" },
    { "id": "ITEM_CRUSHER_WEDGE", "name": "파쇄 쐐기", "combatEffect": { "type": "DEBUFF_DEF", "value": -4, "turns": 3 }, "storyEffect": "잠긴 철문 및 성채 공성추 걸림쇠 판정 없이 즉시 개방" },
    { "id": "ITEM_SMOKE_POWDER", "name": "연막 분말", "combatEffect": { "type": "BUFF_EVASION", "value": 50, "turns": 1 }, "storyEffect": "무기고 함정 및 순찰대 무피해 우회" },
    { "id": "ITEM_STUN_VIAL", "name": "기절 약병", "combatEffect": { "type": "NON_LETHAL_SUBDUE", "atkDebuff": -2 }, "storyEffect": "NPC 영입 전투(로렌/리아/벡스) 비살상 제압 팝업 즉시 호출" },
    { "id": "ITEM_FIRE_OIL", "name": "화염 기름병", "combatEffect": { "type": "BURN", "damagePerTurn": 5, "turns": 3 }, "storyEffect": "성채 배수로 보급고 방화 즉시 성공" },
    { "id": "ITEM_VILLAGE_TOKEN", "name": "마을의 증표", "isKeyItem": true, "combatEffect": null, "storyEffect": "노드 4 리아 조우전에서 제시 시 즉시 오해 해소 및 영입" }
  ],
  "companions": [
    {
      "id": "NPC_KNIGHT", "name": "방랑 기사 로렌", "bossJoinTiming": "BATTLE_START",
      "supportEffect": "2턴마다 보스 공격 50% 대신 방어 + 피해 8",
      "awakenedSupportEffect": "[유대 각성] 피해 65% 흡수 + 반격 피해 12"
    },
    {
      "id": "NPC_ARCHER", "name": "숲의 사수 리아", "bossJoinTiming": "END_OF_TURN_2",
      "supportEffect": "매 2턴 방어 무시 화살 피해 10 (부하 우선 처치)",
      "awakenedSupportEffect": "[유대 각성] 매 2턴 방어 무시 피해 14 + 보스 회피 0% 고정"
    },
    {
      "id": "NPC_CLERIC", "name": "순례 사제 세라", "bossJoinTiming": "PLAYER_HP_BELOW_60",
      "supportEffect": "즉시 HP 25% 회복 + 2턴간 받는 피해 -20%",
      "awakenedSupportEffect": "[유대 각성] 즉시 HP 35% 회복 + 3턴간 받는 피해 -25%"
    },
    {
      "id": "NPC_ALCHEMIST", "name": "연금술사 벡스", "bossJoinTiming": "END_OF_TURN_1",
      "supportEffect": "보스 방어력 -5 + 3턴간 화상 피해 5",
      "awakenedSupportEffect": "[유대 각성] 보스 방어력 -7 + 4턴간 산성 화상 피해 7"
    }
  ],
  "enemies": [
    { "id": "ENEMY_VALLEY_RAIDER", "name": "골짜기 약탈자", "dice": "1d6", "w": 2, "hp": 22, "def": 1, "evasion": 5 },
    { "id": "ENEMY_BANDIT_ROGUE", "name": "도적단 단검술사", "dice": "1d6", "w": 3, "hp": 20, "def": 1, "evasion": 15 },
    { "id": "ENEMY_RISEN_OATHSWORN", "name": "되살아난 서약병", "dice": "1d6", "w": 3, "hp": 28, "def": 3, "evasion": 0, "weakTo": "ITEM_HOLY_WATER" },
    { "id": "ENEMY_FALLEN_CRYPT_KNIGHT", "name": "타락한 묘지기 기사", "dice": "2d4", "w": 5, "hp": 46, "def": 4, "evasion": 5, "isMiniBoss": true },
    { "id": "ENEMY_ASHEN_LEVY", "name": "잿빛 징발병", "dice": "1d6", "w": 4, "hp": 28, "def": 2, "evasion": 5 },
    { "id": "ENEMY_FALLEN_GUARD", "name": "몰락한 성채 근위병", "dice": "2d4", "w": 6, "hp": 42, "def": 5, "evasion": 5 },
    { "id": "ENEMY_NPC_LOREN", "name": "방랑 기사 로렌", "dice": "2d4", "w": 4, "hp": 40, "def": 4, "evasion": 5, "pauseAtHpPercent": 30 },
    { "id": "ENEMY_NPC_LIA", "name": "숲의 사수 리아", "dice": "2d4", "w": 4, "hp": 34, "def": 2, "evasion": 20, "pauseAtTurn": 2, "pauseAtHpPercent": 40 },
    { "id": "ENEMY_NPC_VEX", "name": "연금술사 벡스", "dice": "2d4", "w": 5, "hp": 38, "def": 2, "evasion": 10, "pauseAtHpPercent": 35 },
    { "id": "BOSS_VARGAS", "name": "철완의 바르가스", "dice": "2d4", "enragedDice": "3d4", "w": 7, "hp": 96, "def": 6, "evasion": 6, "phase2HpPercent": 50 }
  ],
  "nodes": [
    {
      "nodeId": 1,
      "act": "기(起) · Lv.1",
      "title": "불타는 회색 골짜기와 귀환자",
      "type": "INTRO_STAT_ALLOCATION",
      "beats": [
        {
          "beatId": "1-A",
          "speaker": "NARRATOR",
          "text": "국경의 방패였던 '회색 서약단'의 단장 바르가스가 붉은 균열석을 쥔 뒤 성채를 걸어 잠갔다. 옛 인연을 끝내기 위해 당신은 연기 자욱한 골짜기로 돌아왔다.",
          "action": "OPEN_STAT_ALLOCATOR",
          "allocatorConfig": { "baseAll": 5, "points": 7, "maxPerStat": 9 },
          "choices": [
            { "label": "능력치 배분을 마치고 자신의 과거(기원)를 되새긴다.", "nextBeat": "1-B" }
          ]
        },
        {
          "beatId": "1-B",
          "speaker": "NARRATOR",
          "text": "아직 정해진 길(클래스)은 없다. 다만 회색 서약단 시절, 당신은 어떤 위치에 서 있었는가?",
          "choices": [
            {
              "label": "[추방된 옛 서약단원] 단장 곁에서 맹세를 나눴던 정규 단원이었다. (정화의 성수 지급)",
              "selectOrigin": "ORIGIN_EXILED_OATHBEARER",
              "endNode": true
            },
            {
              "label": "[전장의 자유 용병] 금화와 실력으로 고용됐던 전술가였다. (연막 분말 지급)",
              "selectOrigin": "ORIGIN_MERCENARY_TACTICIAN",
              "endNode": true
            },
            {
              "label": "[균열 참사의 생존자] 기묘한 파동 속에서 살아남은 이방인이었다. (파쇄 쐐기 지급)",
              "selectOrigin": "ORIGIN_RIFT_SURVIVOR",
              "endNode": true
            }
          ]
        }
      ],
      "nextNodeId": 2
    },
    {
      "nodeId": 2,
      "act": "기(起) · Lv.1",
      "title": "약탈하는 도적 무리",
      "type": "STORY_COMBAT",
      "beats": [
        {
          "beatId": "2-A",
          "speaker": "도적 두목",
          "text": "\"성채 놈들이 남긴 찌꺼기라도 알뜰히 털어야지! 목숨 아까우면 마차에서 손 떼라!\"",
          "passiveCheck": {
            "stat": "WIS",
            "target": 6,
            "successText": "수풀 그림자 속에 단검술사 하나가 숨어 있다. 먼저 견제하면 1대1로 싸울 수 있다!",
            "grantFlag": "FLAG_SPOTTED_ROGUE"
          },
          "choices": [
            {
              "label": "[자유 용병] \"수풀 뒤의 복병까지 합쳐 고작 둘이냐? 허술하군.\" (유리 다이스 획득)",
              "requireOrigin": "ORIGIN_MERCENARY_TACTICIAN",
              "grantAdvantageNext": true,
              "nextBeat": "2-B"
            },
            {
              "label": "비탈길에 세워진 짐수레의 고임목을 슬쩍 확인한다.",
              "nextBeat": "2-B"
            }
          ]
        },
        {
          "beatId": "2-B",
          "speaker": "도적 두목",
          "text": "\"어쭈, 겁대가리 없이 혼자 끼어들어? 애들아, 저놈 투구랑 갑옷부터 벗겨라!\"",
          "skillTagOverrides": {
            "FORCE": {
              "label": "[파괴 스킬 발동] 짐수레를 강타해 수풀 속 복병 위로 굴려버린다!",
              "replyText": "수레가 박살 나며 단검술사를 깔아뭉갰다! 공용 스킬 [모래 뿌리기]의 요령도 터득했다!",
              "learnSkill": "COMMON_SAND_TOSS",
              "combat": ["ENEMY_VALLEY_RAIDER"],
              "firstStrikeCrit": true,
              "postCombatBeat": "2-C",
              "gold": 30
            }
          },
          "choices": [
            {
              "label": "짐수레를 밀어 복병의 퇴로를 막는다 [힘 · 다이스 6]",
              "check": { "stat": "STR", "target": 6, "advantageIfFlag": "FLAG_SPOTTED_ROGUE" },
              "onSuccess": {
                "replyText": "단검술사가 수레에 치여 나동그라졌다! 남은 약탈자 하나만 상대하면 된다!",
                "learnSkill": "COMMON_SAND_TOSS",
                "combat": ["ENEMY_VALLEY_RAIDER"],
                "firstStrikeCrit": true,
                "postCombatBeat": "2-C",
                "gold": 25
              },
              "onFailure": {
                "replyText": "수레가 바위에 걸렸다! 약탈자와 단검술사가 동시에 덤벼든다!",
                "combat": ["ENEMY_VALLEY_RAIDER", "ENEMY_BANDIT_ROGUE"],
                "postCombatBeat": "2-C",
                "gold": 20
              }
            },
            {
              "label": "냉혹한 언변으로 두목의 기선을 완전히 제압한다 [매력 · 다이스 6]",
              "check": { "stat": "CHA", "target": 6 },
              "onSuccess": {
                "replyText": "\"저 눈빛은 진짜 살인귀다!\" 겁먹은 단검술사가 도망치고 두목만 남았다!",
                "learnSkill": "COMMON_SAND_TOSS",
                "combat": ["ENEMY_VALLEY_RAIDER"],
                "postCombatBeat": "2-C",
                "gold": 30
              },
              "onFailure": {
                "replyText": "\"입만 살았군!\" 도적 둘이 좌우에서 포위해 들어온다!",
                "combat": ["ENEMY_VALLEY_RAIDER", "ENEMY_BANDIT_ROGUE"],
                "postCombatBeat": "2-C"
              }
            }
          ]
        },
        {
          "beatId": "2-C",
          "speaker": "피난민 약초사",
          "text": "\"은인이십니다! 앞쪽 안개 숲엔 자경단 사수 리아가 경계 중이니 이 증표를 보여주십시오. 응급 지혈법도 알려드리죠!\"",
          "choices": [
            {
              "label": "마을의 증표를 받고 공용 스킬 [응급 지혈]을 배운다.",
              "rewardItem": "ITEM_VILLAGE_TOKEN",
              "learnSkill": "COMMON_FIRST_AID",
              "endNode": true
            }
          ]
        }
      ],
      "nextNodeId": 3
    },
    {
      "nodeId": 3,
      "act": "기(起) · Lv.1 → Lv.2",
      "title": "부러진 다리 위의 방랑 기사",
      "type": "NPC_RECRUIT_COMBAT",
      "targetNpc": "NPC_KNIGHT",
      "levelUpOnComplete": 2,
      "beats": [
        {
          "beatId": "3-A",
          "speaker": "방랑 기사 로렌",
          "text": "\"거기 서라! 그 낯익은 얼굴… 네가 왜 다시 이 저주받은 골짜기로 돌아온 거냐?\"",
          "passiveCheck": {
            "stat": "WIS",
            "target": 6,
            "successText": "로렌의 방패 이음새가 갈라져 있다. 널 해치려는 게 아니라 각오를 시험하려는 눈빛이다.",
            "grantFlag": "FLAG_LOREN_CRACK"
          },
          "choices": [
            {
              "label": "[옛 서약단원] \"바르가스 단장님을 우리 손으로 멈추러 왔다, 로렌.\"",
              "requireOrigin": "ORIGIN_EXILED_OATHBEARER",
              "nextBeat": "3-B_ALLY"
            },
            {
              "label": "\"성채 안에서 무슨 일이 벌어지고 있는지 아는 대로 말해라.\"",
              "nextBeat": "3-B"
            }
          ]
        },
        {
          "beatId": "3-B_ALLY",
          "speaker": "방랑 기사 로렌",
          "text": "\"…여전하군. 좋다, 성채의 괴물들을 마주할 실력이 남았는지 내 방패로 직접 확인하겠다!\"",
          "choices": [
            { "label": "무기를 고쳐 쥐고 시험에 응한다! (선제 크리티컬 보너스)", "combat": ["ENEMY_NPC_LOREN"], "firstStrikeCrit": true }
          ]
        },
        {
          "beatId": "3-B",
          "speaker": "방랑 기사 로렌",
          "text": "\"붉은 균열석을 품은 뒤로 단장님은 딴사람이 되셨다. 내 방패도 못 뚫으면 성채 문턱도 못 넘어!\"",
          "choices": [
            { "label": "\"그렇다면 실력으로 증명해 보이지!\" (결투 시작)", "combat": ["ENEMY_NPC_LOREN"] }
          ]
        }
      ],
      "midCombatPopup": {
        "trigger": "HP_BELOW_30_OR_STUN_VIAL",
        "speaker": "방랑 기사 로렌",
        "text": "무릎을 꿇은 로렌이 숨을 고르며 고개를 끄덕였다. \"충분하다… 네 솜씨라면 단장님 앞에서도 꺾이지 않겠군.\"",
        "choices": [
          {
            "label": "손을 내민다 — \"내 곁에서 방패를 들어다오, 로렌.\" (영입 + [전장의 기합] 스킬 습득)",
            "result": "RECRUIT_SUCCESS",
            "replyText": "\"기꺼이! 그리고 옛 서약단의 호흡법도 다시 일깨워주마!\" (Lv.2 달성!)",
            "recruitNpc": "NPC_KNIGHT",
            "learnSkill": "COMMON_WAR_SHOUT",
            "approvalDelta": { "NPC_KNIGHT": 1 },
            "bossTag": "BOSS_DEF_DOWN"
          },
          {
            "label": "\"내 길은 혼자 간다. 비켜라.\" (금화만 회수)",
            "result": "RECRUIT_FAIL",
            "replyText": "로렌은 씁쓸히 물러나며 길을 비켜주었다. (Lv.2 달성!)",
            "gold": 35
          }
        ]
      },
      "onDefeat": {
        "preventGameOver": true,
        "setHp": 1,
        "result": "RECRUIT_FAIL",
        "bossTag": "BOSS_ADD_MINION",
        "replyText": "\"아직 멀었군. 목숨만은 부지해 돌아가라.\" (Lv.2 달성)"
      },
      "nextNodeId": 4
    },
    {
      "nodeId": 4,
      "act": "승(承) · Lv.2",
      "title": "안개 낀 숲길의 화살",
      "type": "NPC_RECRUIT_COMBAT",
      "targetNpc": "NPC_ARCHER",
      "beats": [
        {
          "beatId": "4-A",
          "speaker": "숲의 사수 리아",
          "text": "피잉—! 화살이 발치에 꽂혔다. \"꼼짝 마! 성채 징발대 놈들, 한 발짝만 더 오면 미간을 꿰뚫어 줄게!\"",
          "interjections": [
            { "npcId": "NPC_KNIGHT", "text": "\"자경단 명사수 리아다! 일단 화살을 흘려내며 대화를 시도해라!\"" }
          ],
          "choices": [
            { "label": "엄폐물 사이로 파고들며 거리를 좁힌다! (전투 돌입)", "combat": ["ENEMY_NPC_LIA"] }
          ]
        }
      ],
      "midCombatPopup": {
        "trigger": "TURN_2_OR_HP_BELOW_40_OR_STUN_VIAL",
        "speaker": "숲의 사수 리아",
        "text": "리아가 네 무기 다루는 법을 보더니 활시위를 살짝 늦췄다. \"잠깐… 성채 병사들 움직임이 아닌데. 정체가 뭐야?\"",
        "itemOverrides": {
          "ITEM_VILLAGE_TOKEN": {
            "label": "[마을의 증표 제시] \"피난민 약초사가 전해달라더군.\"",
            "result": "RECRUIT_SUCCESS",
            "endCombatImmediately": true,
            "replyText": "\"약초사 어르신을 구해줬다고?! 오해해서 미안! 성채 공략엔 내 활도 보탤게!\"",
            "recruitNpc": "NPC_ARCHER",
            "approvalDelta": { "NPC_ARCHER": 2 },
            "rewardItem": "ITEM_SMOKE_POWDER"
          }
        },
        "skillTagOverrides": {
          "ROAR": {
            "type": "FAIL_SEQUENCE",
            "replyText": "위협적인 함성에 리아가 적대자로 확신하고 연막 뒤로 철수했다!",
            "hpPercentDelta": -10,
            "result": "RECRUIT_FAIL"
          }
        },
        "choices": [
          {
            "label": "무기를 내리고 성채의 바르가스를 막으러 간다고 설득한다 [매력 · 다이스 7]",
            "check": { "stat": "CHA", "target": 7, "advantageIfCompanion": "NPC_KNIGHT" },
            "onSuccess": {
              "result": "RECRUIT_SUCCESS",
              "endCombatImmediately": true,
              "replyText": "\"좋아, 한 번 믿어볼게. 보스전 성벽 위 저격은 나한테 맡겨!\"",
              "recruitNpc": "NPC_ARCHER",
              "approvalDelta": { "NPC_ARCHER": 1 }
            },
            "onFailure": {
              "result": "RECRUIT_FAIL",
              "endCombatImmediately": true,
              "replyText": "\"증거도 없이 믿긴 어렵지. 내 숲에서 당장 나가!\"",
              "bossTag": "BOSS_ATK_UP"
            }
          },
          {
            "label": "변명 대신 무력으로 활을 떨어뜨린다! (전투 속행 · 영입 불가)",
            "result": "CONTINUE_COMBAT_NO_RECRUIT"
          }
        ]
      },
      "nextNodeId": 5
    },
    {
      "nodeId": 5,
      "act": "승(承) · Lv.2",
      "title": "떠돌이 행상인의 마차",
      "type": "SHOP",
      "shopSlots": ["WEAPON", "HELMET", "ARMOR", "ACCESSORY"],
      "beats": [
        {
          "beatId": "5-A",
          "speaker": "행상인 도란",
          "text": "\"납골당에 들어가실 거면 집중력을 높여주는 투구(큰 눈 확률↑)나 성수 한 병 챙겨 가시지요!\"",
          "choices": [
            {
              "label": "[자유 용병] \"전장 시세 다 아는데 단골 할인은 해주겠지?\" (추가 할인 +10% & 상점 열기)",
              "requireOrigin": "ORIGIN_MERCENARY_TACTICIAN",
              "grantShopExtraDiscount": 10,
              "openShop": true
            },
            { "label": "무기·투구·갑옷·장신구 및 소모품을 거래한다.", "openShop": true },
            { "label": "정비를 마치고 납골당으로 향한다.", "endNode": true }
          ]
        }
      ],
      "nextNodeId": 6
    },

    {
      "nodeId": 6,
      "act": "승(承) · Lv.2 → Lv.3 [전직]",
      "title": "미니 던전: 잊혀진 맹세의 납골당",
      "type": "DUNGEON",
      "rooms": [
        {
          "roomId": "6-0",
          "title": "입구 성소: 초대 서약자의 네 성물 (Lv.3 & 클래스 전직)",
          "levelUpTo": 3,
          "beats": [
            {
              "beatId": "6-0A",
              "speaker": "NARRATOR",
              "text": "납골당 입구 성소에 들어서자, 회색 서약단을 세운 네 선조의 성물이 당신의 기운에 공명하며 빛을 발한다! 잠들어 있던 당신의 진정한 길이 깨어난다.",
              "action": "CLASS_ADVANCEMENT_EVENT",
              "choices": [
                {
                  "label": "[전사 전직] 대검의 성물을 쥔다 — 연격 패시브 & [전투의 함성·분쇄 일격] 습득 (슬롯 2칸)",
                  "advanceClass": "WARRIOR",
                  "bonusIfStatAtLeast": { "stat": "STR", "min": 7, "grant": { "STR": 1 } },
                  "replyText": "묵직한 투기가 전신을 휘감는다! 이제부터 당신은 전선을 가르는 [전사]다!"
                },
                {
                  "label": "[도적 전직] 단검의 성물을 쥔다 — 홀수 암습·1회 은신 & [그림자 밟기·맹독 칼날] 습득 (슬롯 2칸)",
                  "advanceClass": "ROGUE",
                  "bonusIfStatAtLeast": { "stat": "AGI", "min": 7, "grant": { "AGI": 1 } },
                  "replyText": "그림자가 발끝에 감기며 급소가 선명히 보인다! 이제부터 당신은 어둠을 베는 [도적]이다!"
                },
                {
                  "label": "[바드 전직] 은빛 현악기를 쥔다 — 대화+1·동료증폭 & [매혹의 선율·영웅의 찬가] 습득 (슬롯 2칸)",
                  "advanceClass": "BARD",
                  "bonusIfStatAtLeast": { "stat": "CHA", "min": 7, "grant": { "CHA": 1 } },
                  "replyText": "고대의 선율이 손끝에서 울려 퍼진다! 이제부터 당신은 운명을 노래하는 [바드]다!"
                },
                {
                  "label": "[소서러 전직] 비전 보주를 쥔다 — 더블 캐스팅·슬롯+2(총 4칸) & [비전 연사·운명 왜곡] 습득",
                  "advanceClass": "SORCERER",
                  "bonusIfStatAtLeast": { "stat": "INT", "min": 7, "grant": { "INT": 1 } },
                  "replyText": "혈관 속 마력이 두 겹으로 메아리친다! 이제부터 당신은 비전을 지배하는 [소서러]다!"
                }
              ]
            }
          ]
        },
        {
          "roomId": "6-1",
          "title": "제1실: 봉인된 녹슨 철문",
          "beats": [
            {
              "beatId": "6-1A",
              "speaker": "NARRATOR",
              "text": "내부로 향하는 철문이 육중한 사슬로 묶여 있다. 틈새 너머로 사제 세라의 다급한 기도 소리가 새어 나온다.",
              "itemOverrides": {
                "ITEM_CRUSHER_WEDGE": {
                  "label": "[파쇄 쐐기 사용] 경첩 틈에 쐐기를 박아 무소음으로 문을 뜯어낸다.",
                  "autoSuccess": true,
                  "replyText": "사슬이 끊어지며 문틈 성수대에서 정화의 성수를 챙겼다!",
                  "rewardItem": "ITEM_HOLY_WATER"
                }
              },
              "skillTagOverrides": {
                "FORCE": {
                  "label": "[장착 파괴(FORCE) 스킬 발동] 일격으로 철문 사슬을 산산조각 낸다!",
                  "replyText": "강렬한 충격파에 철문이 열리고 성수와 금화를 회수했다!",
                  "rewardItem": "ITEM_HOLY_WATER",
                  "gold": 20
                },
                "TRICK": {
                  "label": "[장착 기교(TRICK) 스킬 발동] 녹슨 자물쇠의 걸림쇠만 정교하게 따낸다!",
                  "replyText": "소리 하나 없이 문이 열리며 입구 성수대의 정화의 성수를 손에 넣었다!",
                  "rewardItem": "ITEM_HOLY_WATER"
                }
              },
              "choices": [
                {
                  "label": "쇠창살을 힘으로 비틀어 연다 [힘 · 다이스 7]",
                  "check": { "stat": "STR", "target": 7 },
                  "onSuccess": { "replyText": "사슬을 뜯어내고 정화의 성수를 챙겼다!", "rewardItem": "ITEM_HOLY_WATER" },
                  "onFailure": { "replyText": "손목에 무리가 갔지만 간신히 문을 열었다.", "goldLossRatio": true }
                }
              ]
            }
          ]
        },
        {
          "roomId": "6-2",
          "title": "제2실: 옛 무기고와 붉은 비문 회랑",
          "beats": [
            {
              "beatId": "6-2A",
              "speaker": "NARRATOR",
              "text": "왼쪽은 함정 인계선이 깔린 옛 무기고, 오른쪽은 붉은 봉인 문자가 맥동하는 비석실이다.",
              "choices": [
                {
                  "label": "좌측 옛 무기고 탐색 [민첩 · 다이스 7] (전직 클래스 맞춤 2d4 레어 무기 확정)",
                  "check": { "stat": "AGI", "target": 7 },
                  "itemBypass": "ITEM_SMOKE_POWDER",
                  "onSuccess": {
                    "replyText": "함정을 가볍게 넘고 내 클래스에 딱 맞는 [2d4 레어 무기]를 획득했다!",
                    "rewardEquip": "CLASS_MATCHED_RARE_WEAPON_2D4",
                    "nextBeat": "6-2B_EXTRA"
                  },
                  "onFailure": {
                    "replyText": "석궁에 스쳤지만 [2d4 레어 무기]는 무사히 손에 넣었다!",
                    "rewardEquip": "CLASS_MATCHED_RARE_WEAPON_2D4",
                    "hpPercentDelta": -10,
                    "nextBeat": "6-2B_EXTRA"
                  }
                },
                {
                  "label": "우측 붉은 비문 해독 [지혜/지능 · 다이스 7] (진실 단서 & [약점 통찰] 스킬 습득)",
                  "check": { "stat": "WIS_OR_INT", "target": 7 },
                  "onSuccess": {
                    "replyText": "바르가스가 홀로 지하 균열을 막다 잠식당했다는 진실을 알아내고 공용 스킬 [약점 통찰]을 깨우쳤다!",
                    "setFlag": "FLAG_KNOWS_VARGAS_TRUTH",
                    "learnSkill": "COMMON_WEAK_SIGHT",
                    "bossTag": "BOSS_ATK_DOWN",
                    "nextBeat": "6-2C_ARMORY"
                  },
                  "onFailure": {
                    "replyText": "비문의 파동에 현기증이 일며 글자가 흐려졌다.",
                    "stageDebuff": { "allyLuck": -2, "label": "비문 잔향(큰 눈 -2%)" },
                    "nextBeat": "6-2C_ARMORY"
                  }
                }
              ]
            },
            {
              "beatId": "6-2B_EXTRA",
              "speaker": "NARRATOR",
              "text": "무기를 챙기자 건너편 비석실의 붉은 문자가 희미하게 빛난다. 망령이 깨어나기 전에 마저 읽어볼까?",
              "choices": [
                {
                  "label": "위험을 감수하고 붉은 비문까지 해독한다 [지혜/지능 · 다이스 7]",
                  "check": { "stat": "WIS_OR_INT", "target": 7 },
                  "onSuccess": {
                    "replyText": "바르가스의 고해 기록을 읽어내고 공용 스킬 [약점 통찰]까지 습득했다!",
                    "setFlag": "FLAG_KNOWS_VARGAS_TRUTH",
                    "learnSkill": "COMMON_WEAK_SIGHT",
                    "bossTag": "BOSS_ATK_DOWN"
                  },
                  "onFailure": {
                    "replyText": "관 뚜껑이 열리며 되살아난 서약병이 덤벼든다!",
                    "combat": ["ENEMY_RISEN_OATHSWORN"]
                  }
                },
                { "label": "곧장 예배당으로 향한다.", "endRoom": true }
              ]
            },
            {
              "beatId": "6-2C_ARMORY",
              "speaker": "NARRATOR",
              "text": "비석실을 나서자 맞은편 무기고 거치대에 빛나는 무기가 보인다. 서약병 망령이 깨어나고 있다.",
              "choices": [
                {
                  "label": "망령을 쓰러뜨리고 [2d4 레어 무기]까지 챙긴다!",
                  "combat": ["ENEMY_RISEN_OATHSWORN"],
                  "rewardEquip": "CLASS_MATCHED_RARE_WEAPON_2D4"
                },
                { "label": "지체 없이 예배당으로 전진한다.", "endRoom": true }
              ]
            }
          ]
        },
        {
          "roomId": "6-3",
          "title": "제3실: 오염된 예배당 (묘지기 기사 & 세라 구출)",
          "preCombatBeats": [
            {
              "beatId": "6-3A",
              "speaker": "순례 사제 세라",
              "text": "\"조심하세요! 저 타락한 묘지기 기사를 쓰러뜨리지 않으면 이 가시 결계가 풀리지 않아요!\"",
              "choices": [
                { "label": "새로 각성한 클래스의 힘으로 묘지기 기사와 맞선다!", "combat": ["ENEMY_FALLEN_CRYPT_KNIGHT"] }
              ]
            }
          ],
          "postCombatEvent": {
            "targetNpc": "NPC_CLERIC",
            "speaker": "순례 사제 세라",
            "text": "기사가 쓰러지자 가시 결계가 폭주하며 좁혀든다! \"제단 밑의 마력 고리를 역으로 끊어주세요!\"",
            "itemOverrides": {
              "ITEM_HOLY_WATER": {
                "label": "[정화의 성수 살포] 결계 핵에 성수를 부어 단숨에 정화한다!",
                "replyText": "검은 가시가 녹아내리며 세라가 구출되었다! 세라가 축복으로 체력을 회복시킨다!",
                "recruitNpc": "NPC_CLERIC",
                "approvalDelta": { "NPC_CLERIC": 2 },
                "hpPercentDelta": 25
              }
            },
            "skillTagOverrides": {
              "MIND": {
                "type": "SPECIAL_SEQUENCE",
                "label": "[장착 정신(MIND) 스킬 발동] 마력 흐름을 꿰뚫어 결계 매듭만 정확히 끊어낸다!",
                "replyText": "결계가 부드럽게 흩어지며 세라가 감탄했다! \"놀라운 통찰이네요… 끝까지 함께할게요!\"",
                "recruitNpc": "NPC_CLERIC",
                "approvalDelta": { "NPC_CLERIC": 2 },
                "hpPercentDelta": 20
              },
              "FORCE": {
                "type": "FAIL_SEQUENCE",
                "label": "[장착 파괴(FORCE) 스킬 발동] 제단을 힘으로 부숴버린다!",
                "replyText": "제단이 폭발하며 바닥이 무너져 세라와 길이 갈라졌다! (합류 실패)",
                "hpPercentDelta": -12,
                "result": "RECRUIT_FAIL"
              }
            },
            "choices": [
              {
                "label": "룬 배열을 역순으로 끊어낸다 [지혜/지능 · 다이스 7]",
                "check": { "stat": "WIS_OR_INT", "target": 7 },
                "onSuccess": { "replyText": "결계가 풀리며 세라가 동료로 합류했다!", "recruitNpc": "NPC_CLERIC", "hpPercentDelta": 20 },
                "onFailure": { "replyText": "결계 반동으로 세라가 수로 아래로 튕겨 나가 합류가 무산됐다.", "stageDebuff": { "def": -2, "label": "결계 침식(방어 -2)" }, "result": "RECRUIT_FAIL" }
              },
              {
                "label": "몸으로 가시를 받아내며 결계를 억지로 찢는다 [현재 HP 15% 소모 · 확정 구출]",
                "cost": { "hpPercent": 15 },
                "onSuccess": { "replyText": "피를 흘리며 구해내자 세라가 즉시 치유 기도를 올리며 합류했다!", "recruitNpc": "NPC_CLERIC", "approvalDelta": { "NPC_CLERIC": 2 }, "hpPercentDelta": 20 }
              }
            ]
          }
        }
      ],
      "nextNodeId": 7
    },
    {
      "nodeId": 7,
      "act": "승(承) · Lv.3 야영지",
      "title": "모닥불 야영지 (스킬 슬롯 정비 & 동료 교감)",
      "type": "CAMP_REST",
      "campEffect": {
        "hpPercentDelta": 30,
        "clearStageDebuffs": 1,
        "rechargeAllSkills": true,
        "allowSkillSlotSwap": true
      },
      "beats": [
        {
          "beatId": "7-A",
          "speaker": "NARRATOR",
          "text": "모닥불 앞에서 숨을 고른다. 보유한 스킬 중 슬롯에 장착할 스킬을 교체하고, 동료와 대화해 비전 기술을 전수받을 수 있다.",
          "campConversations": [
            {
              "npcId": "NPC_KNIGHT",
              "promptLabel": "[로렌과 대련] 방패 호흡과 버티기 비결을 묻는다.",
              "npcLine": "\"어떤 위기에도 무릎 꿇지 않는 서약단의 비기다. 네가 전사의 길을 걷든 아니든 기억해 둬라.\"",
              "replies": [
                {
                  "label": "로렌의 가르침을 새긴다. (전사 시 [강철의 의지] 습득 / 타 클래스 시 방어+2 버프)",
                  "learnClassSkillIfMatch": { "WARRIOR": "WARRIOR_IRON_WILL" },
                  "fallbackBuff": { "def": 2, "label": "로렌의 방패술(방어 +2)" },
                  "approvalDelta": { "NPC_KNIGHT": 2 }
                }
              ]
            },
            {
              "npcId": "NPC_ARCHER",
              "promptLabel": "[리아와 사격담] 적의 빈틈을 노리는 시선 처리를 배운다.",
              "npcLine": "\"갑옷이 아무리 두꺼워도 숨 쉴 때 벌어지는 이음새는 똑같아. 거길 노리는 거야.\"",
              "replies": [
                {
                  "label": "리아의 급소 포착법을 익힌다. (도적 시 [급소 해부] 습득 / 타 클래스 시 붉은 약초 획득)",
                  "learnClassSkillIfMatch": { "ROGUE": "ROGUE_EXPOSE" },
                  "fallbackRewardItem": "ITEM_RED_HERB",
                  "approvalDelta": { "NPC_ARCHER": 2 }
                }
              ]
            },
            {
              "npcId": "NPC_CLERIC",
              "promptLabel": "[세라와 명상] 파동을 굴절시키는 영적 공명을 나눈다.",
              "npcLine": "\"당신 안의 기운이 훨씬 선명해졌군요. 빛을 살짝 비틀면 적의 눈을 속이는 환영이 된답니다.\"",
              "replies": [
                {
                  "label": "세라와 파동을 맞춘다. (소서러 시 [일렁이는 환영] 습득 / 타 클래스 시 영감 토큰 +1)",
                  "learnClassSkillIfMatch": { "SORCERER": "SORCERER_MIRROR_IMAGE" },
                  "fallbackFateToken": 1,
                  "approvalDelta": { "NPC_CLERIC": 2 }
                }
              ]
            }
          ],
          "choices": [
            { "label": "스킬 슬롯 정비를 마치고 폐가 지대로 이동한다.", "endNode": true }
          ]
        }
      ],
      "nextNodeId": 8
    },
    {
      "nodeId": 8,
      "act": "전(轉) · Lv.3",
      "title": "화약 냄새 나는 폐가",
      "type": "NPC_RECRUIT_EVENT",
      "targetNpc": "NPC_ALCHEMIST",
      "beats": [
        {
          "beatId": "8-A",
          "speaker": "연금술사 벡스",
          "text": "\"오지 마! 성채 창고에서 빼돌린 산성 수레 압력이 임계점을 넘겼다고!\"",
          "passiveCheck": {
            "stat": "INT",
            "target": 6,
            "successText": "좌측 냉각 밸브만 잠그면 폭발을 멈출 수 있다! (유리 다이스 획득)",
            "grantFlag": "FLAG_VEX_VALVE"
          },
          "choices": [
            {
              "label": "냉각 밸브를 잠가 수레를 안정시킨다 [지능/민첩 · 다이스 7]",
              "check": { "stat": "INT_OR_AGI", "target": 7, "advantageIfFlag": "FLAG_VEX_VALVE" },
              "onSuccess": {
                "replyText": "증기가 빠지며 수레가 진정됐다! 감탄한 벡스가 합류하며 공용 스킬 [화염 투척술]도 전수했다!",
                "recruitNpc": "NPC_ALCHEMIST",
                "learnSkill": "COMMON_FIRE_TOSS",
                "rewardItem": "ITEM_FIRE_OIL",
                "gold": 25,
                "endNode": true
              },
              "onFailure": {
                "replyText": "소형 폭발에 놀란 벡스가 널 성채 추격대로 오인하고 약병을 던진다!",
                "hpPercentDelta": -10,
                "combat": ["ENEMY_NPC_VEX"]
              }
            },
            {
              "label": "[바드 / 매력 설득] 성채 연금 창고 독점권을 미끼로 동업을 제안한다 [매력 · 다이스 7]",
              "check": { "stat": "CHA", "target": 7, "advantageIfClass": "BARD" },
              "onSuccess": {
                "replyText": "\"연금 창고 독점?! 크하하, 당장 계약하자고!\" 벡스 합류 & 기절 약병·[화염 투척술] 획득!",
                "recruitNpc": "NPC_ALCHEMIST",
                "learnSkill": "COMMON_FIRE_TOSS",
                "rewardItem": "ITEM_STUN_VIAL",
                "endNode": true
              },
              "onFailure": {
                "replyText": "\"사기꾼 냄새가 나는데! 내 수레에서 떨어져!\"",
                "combat": ["ENEMY_NPC_VEX"]
              }
            }
          ]
        }
      ],
      "midCombatPopup": {
        "trigger": "HP_BELOW_35_OR_STUN_VIAL",
        "speaker": "연금술사 벡스",
        "text": "\"항복, 항복! 가방 터지면 다 같이 날아간다고! 살려주면 성채 보스 갑옷을 녹여줄게!\"",
        "choices": [
          {
            "label": "\"좋다, 성채 공략에 산성탄을 보태라.\" (벡스 영입 + [화염 투척술] 습득)",
            "result": "RECRUIT_SUCCESS",
            "endCombatImmediately": true,
            "recruitNpc": "NPC_ALCHEMIST",
            "learnSkill": "COMMON_FIRE_TOSS",
            "rewardItem": "ITEM_FIRE_OIL"
          },
          {
            "label": "화약 자루만 챙기고 쫓아낸다. (골드 +30)",
            "result": "RECRUIT_FAIL",
            "endCombatImmediately": true,
            "gold": 30
          }
        ]
      },
      "nextNodeId": 9
    },
    {
      "nodeId": 9,
      "act": "전(轉) · Lv.3",
      "title": "검은 망토의 밀사",
      "type": "MORAL_DILEMMA",
      "beats": [
        {
          "beatId": "9-A",
          "speaker": "의회의 밀사",
          "text": "\"돌아가시오. '잿빛 의회'의 금화 주머니를 받으면 오늘 밤 피를 볼 일은 없을 거요.\"",
          "interjections": [
            { "npcId": "NPC_KNIGHT", "text": "\"단장님을 타락시킨 원흉들이다! 절대 거래하지 마라!\"" },
            { "npcId": "NPC_ARCHER", "text": "\"받는 척하면서 돈이랑 지령서 둘 다 털어버리자고.\"" }
          ],
          "skillTagOverrides": {
            "WARD": {
              "label": "[장착 수호(WARD) 스킬 발동] 밀사의 저주 살기를 정면으로 튕겨내며 압박한다!",
              "replyText": "기가 질린 밀사가 균열석 약점 문서를 흘리고 도망쳤다! (바드 시 [불협화음 파열] 추가 습득)",
              "bossTag": "BOSS_HP_DOWN",
              "setFlag": "FLAG_KNOWS_COUNCIL",
              "learnClassSkillIfMatch": { "BARD": "BARD_DISCORD_NOTE" },
              "fateTokenDelta": 1,
              "endNode": true
            }
          },
          "choices": [
            {
              "label": "거절 후 멱살을 잡아 균열석의 약점을 심문한다 [매력/지능 · 다이스 7]",
              "check": { "stat": "CHA_OR_INT", "target": 7 },
              "onSuccess": {
                "replyText": "\"가슴 갑주의 공명핵을 깨라…!\" 밀사가 비밀을 불고 달아났다! (바드 시 [불협화음 파열] 습득)",
                "bossTag": "BOSS_HP_DOWN",
                "setFlag": "FLAG_KNOWS_COUNCIL",
                "learnClassSkillIfMatch": { "BARD": "BARD_DISCORD_NOTE" },
                "endNode": true
              },
              "onFailure": {
                "replyText": "밀사가 호위 징발병을 부르고 안개 속으로 사라졌다!",
                "bossTag": "BOSS_ATK_UP",
                "combat": ["ENEMY_ASHEN_LEVY"]
              }
            },
            {
              "label": "금화 주머니를 챙기고 눈감아준다. (골드 +80, HP +30% / 보스 방어·공격 강화)",
              "reward": { "gold": 80, "hpPercentDelta": 30 },
              "bossTags": ["BOSS_ARMOR_UP", "BOSS_ATK_UP"],
              "endNode": true
            }
          ]
        }
      ],
      "nextNodeId": 10
    },
    {
      "nodeId": 10,
      "act": "전(轉) · Lv.3 → Lv.4",
      "title": "성채 진입로 돌파",
      "type": "INFILTRATION",
      "levelUpOnComplete": 4,
      "beats": [
        {
          "beatId": "10-A",
          "speaker": "NARRATOR",
          "text": "잿빛 성채의 육중한 성문 앞이다. 공성추 정면 돌파와 배수로 기습 중 당신의 클래스와 장비에 맞는 전술을 택하라.",
          "itemOverrides": {
            "ITEM_CRUSHER_WEDGE": {
              "label": "[파쇄 쐐기 사용] 공성추 걸림쇠를 풀어 정문을 단숨에 부순다! (보스 방어 약화 & 상급 장비)",
              "bossTag": "BOSS_DEF_DOWN",
              "rewardEquip": "RARE_OR_EPIC",
              "endNode": true
            },
            "ITEM_FIRE_OIL": {
              "label": "[화염 기름병 투척] 배수로 환기구로 내성 보급고를 폭파한다! (보스 체력·공격 약화)",
              "bossTag": "BOSS_HP_DOWN",
              "bossTag2": "BOSS_ATK_DOWN",
              "endNode": true
            }
          },
          "skillTagOverrides": {
            "FORCE": {
              "label": "[장착 파괴(FORCE) 스킬 발동] 폭발적인 타격으로 성문 빗장을 박살 낸다!",
              "replyText": "성문이 무너지며 상급 장비 상자를 확보했다! (Lv.4 달성 · 자유 스탯 +2!)",
              "bossTag": "BOSS_DEF_DOWN",
              "rewardEquip": "RARE_OR_EPIC",
              "endNode": true
            },
            "TRICK": {
              "label": "[장착 기교(TRICK) 스킬 발동] 그림자와 환술로 수비대 코앞을 가로질러 보급고를 턴다!",
              "replyText": "완벽한 잠입으로 보스 보급선을 끊어냈다! (Lv.4 달성 · 자유 스탯 +2!)",
              "bossTag": "BOSS_HP_DOWN",
              "rewardEquip": "RARE_OR_EPIC",
              "endNode": true
            }
          },
          "choices": [
            {
              "label": "정문 공성추 강행 가동 [힘 · 다이스 8]",
              "check": { "stat": "STR", "target": 8 },
              "onSuccess": { "bossTag": "BOSS_DEF_DOWN", "rewardEquip": "RARE_OR_EPIC", "endNode": true },
              "onFailure": { "combat": ["ENEMY_FALLEN_GUARD"], "bossTag": "BOSS_ENRAGED_3D4" }
            },
            {
              "label": "배수로 잠입 및 보급고 교란 [민첩 · 다이스 8]",
              "check": { "stat": "AGI", "target": 8 },
              "itemBypass": "ITEM_SMOKE_POWDER",
              "onSuccess": { "bossTag": "BOSS_HP_DOWN", "endNode": true },
              "onFailure": { "combat": ["ENEMY_FALLEN_GUARD", "ENEMY_ASHEN_LEVY"] }
            }
          ]
        }
      ],
      "nextNodeId": 11
    },
    {
      "nodeId": 11,
      "act": "결(結) · Lv.4 보스전",
      "title": "잿빛 성채 옥좌 — 철완의 바르가스",
      "type": "BOSS_COMBAT",
      "bossId": "BOSS_VARGAS",
      "beats": [
        {
          "beatId": "11-A",
          "speaker": "철완의 바르가스",
          "text": "가슴 갑주에 붉은 균열석을 박은 바르가스가 대검을 들어 올렸다. \"회색 서약단의 생존자여… 내 빗장을 시험하러 왔느냐.\"",
          "choices": [
            {
              "label": "[진실 추궁] \"혼자 지하 균열을 막으려던 걸 안다! 이제 그 짐을 내려놓으십시오!\"",
              "requireFlag": "FLAG_KNOWS_VARGAS_TRUTH",
              "nextBeat": "11-B_SHAKE"
            },
            {
              "label": "[의회 폭로] \"잿빛 의회는 이미 당신을 버렸소! 균열석의 꼭두각시가 되지 마시오!\"",
              "requireFlag": "FLAG_KNOWS_COUNCIL",
              "nextBeat": "11-B_SHAKE"
            },
            {
              "label": "각성한 클래스의 무기를 겨누며 결전을 시작한다!",
              "startBossCombat": true
            }
          ]
        },
        {
          "beatId": "11-B_SHAKE",
          "speaker": "철완의 바르가스",
          "text": "바르가스의 눈빛이 흔들리며 검 끝이 미세하게 처졌다. \"…그렇다면 네 모든 힘을 다해 나를 꺾어 증명해라!\"",
          "bossTag": "BOSS_ATK_DOWN",
          "choices": [
            { "label": "동료들과 함께 최후의 결전에 돌입한다! (보스 공격 약화 적용)", "startBossCombat": true }
          ]
        }
      ],
      "midBossPhase2Popup": {
        "trigger": "HP_BELOW_50",
        "speaker": "철완의 바르가스",
        "text": "균열석이 갈라지며 검붉은 폭풍이 일어난다! \"아직이다… 지하의 심연을 열어줄 순 없다!!\"",
        "choices": [
          {
            "label": "[정화의 성수 투척] 갈라진 균열석에 성수를 꽂아 각성을 억제한다! (고정 피해 15)",
            "requireItem": "ITEM_HOLY_WATER",
            "consumeItem": "ITEM_HOLY_WATER",
            "bossDirectDamage": 15,
            "preventDiceUpgrade": true
          },
          {
            "label": "폭주하는 3d4 대검을 정면에서 맞받아친다!",
            "upgradeBossDice": "3d4"
          }
        ]
      },
      "nextNodeId": 12
    },
    {
      "nodeId": 12,
      "act": "결(結) → 제2장 기(起)",
      "title": "철완의 최후와 북쪽의 봉화",
      "type": "EPILOGUE_HOOK",
      "beats": [
        {
          "beatId": "12-A",
          "speaker": "철완의 바르가스",
          "text": "균열석이 부서지며 정신을 되찾은 바르가스가 북쪽을 가리켰다. \"의회의 사자는 북쪽 설원 '서리 첨탑'으로 향했다… 이 조각이 다음 재앙을 가리킬 것이다.\"",
          "choices": [
            {
              "label": "깨진 균열석 조각을 거두고 Lv.4의 힘으로 북쪽 설원을 향해 나아간다. (제1장 완료)",
              "carryOverItem": "RELIC_SHATTERED_RIFTSTONE",
              "completeChapter": "CH02_FROST_SPIRE"
            }
          ]
        }
      ]
    }
  ]
}