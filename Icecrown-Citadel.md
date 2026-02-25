# The Lower Spire

## Lord Marrowgar

- [x] **timerBoneSpike**: SPELL_CAST_START pull+15, cd=18
    - pull:14.97 | 14.97
    - cd 18.16 | 18.01 17.98
    - [x] pause timerBoneSpike on Whirlwind 69076 SPELL_CAST_START and resume on Whirlwind 69076 SPELL_AURA_APPLIED
      - or maybe add +3s to current BoneSpike timer ?
      - check how it behaves on 10nm/10hc/25nm

- [x] **timerWhirlwindCD**: SPELL_CAST_START 69076
  - pull+45, cd=90 ?
    - pull:44.88 | 44.95
    - I've never seen 2 Whirlwinds, so... what CD xD ?

## Lady Deathwhisper

  - [x] **Adds**: pull+9, cd=45 always, no restart on phase2
    - check adds cd on normals ?

  - [x] **timerDominateMindCD**: SPELL_CAST_SUCCESS 71289 pull+30, cd=40
    - 31.66 | 29.90
    - cd 40.06, 40.17, 40.03 | 40.01 40.01
      - always same cd, no restart on phase2
    - [ ] add 3s prewarning when people should use their fears, ams, etc. ?
      - [x] make it NewCDCountTimer by default
      - check remove buffs list, its clearly missing some spells?

  - [ ] **timerTouchInsignificanceCD**: SPELL_CAST_SUCCESS 71204 phase2+6, cd=6
    - phase2+6.38 | 8.34
    - cd 6.38, 6.39, 6.17, 7.50, 7.38, 8.30 | 6.59 7.69 8.09 8.25 9.85
    - cd 7.76, 6.07, 8.21, 6.46, 8.79, 8.17, 8.84, 7.27, 7.47, 8.41, 8.12
      - var timer? or diff bcz of tank range ?

  - [ ] **timerSummonSpiritCD**: SPELL_SUMMON 71426 phase2+13, cd=13.5
    - phase2+13.80 | 13.53
    - cd 15.6 14.01 | 15.83 15 16.82
      - sometimes missing 1 spell_summon event ...
    - [ ] return to UNIT_SPELLCAST_SUCCEEDED
      - 25HC: GetSpellInfo(72478) ??? Призыв дух**ов** 
        - phase2+11.99
        - cd 14.90, 15.53, 15.35, 14.85, 16.62
      - 25nm:  GetSpellInfo(72478) ??? Призыв дух**ов** 
        - phase2+12.05
        - cd 13.39, 13.28
      - check what spell name in 10nm/10hc ?

  - [x] **timerFrostboltVolleyCD**: SPELL_CAST_SUCCESS 72905, 72906, 72907, 72908
    - phase2+20, cd=20
      - phase2+20.08 | 20.06
      - cd 20.00 | 20.11, 20.02, 20.04

  - [x] **Frostbolt**
    - added filter specWarnFrostbolt when interrupt on cd
    - add filter for players without interrupts - dbm-core.lua/CheckInterruptFilter
      - full ignore for PRIEST, WARLOCK, PALADIN, DRUID for now

## Gunship Battle

  - [x] **Adds**: pull+12, cd = 60 ?

  - [x] **BelowZero**: pull+39(Alliance)/+37(Horde) ? < it autocorrects itself later

## Deathbringer Saurfang

- [ ] **CombatStart**: Alliance=100.35, Horde=100.35 ?
    - 100.30 > 100.35 ? 100.4 ?

- [ ] **timerCallBloodBeast**: 
  - SPELL_SUMMON 72172, 72173 72356, 72357, 72358
  - pull+40, cd=40
    - sometimes missing all SPELL_SUMMON events for full 1rst pack ...
    - but we still need this to get beasts GUIDs =_=
      - or is it ok to use CID instead of GUIDs + skipMarked ScanForMobs arg ?
  - [ ] use SPELL_CAST_SUCCESS 72172, 72173 72356, 72357, 72358 for timer
  - or UNIT_SPELLCAST_SUCCEEDED boss1 > spellname=GetSpellInfo(72173)
    - check if events exist on 10nm/10hc/25nm
    - and how it affects marking
  - [x] fix prewarning, from 10s to 5s

- [x] **timerRuneofBlood**: SPELL_CAST_SUCCESS 72410
  - pull+19.2, cd=19.5
    - pull:19.20 | 19.24
    - cd 19.59, 19.64 | 19.59, 19.55, 19.57, 19.51

- [x] **timerBoilingBlood**: SPELL_CAST_SUCCESS 72385, 72441, 72442, 72443
  - pull+19.1, cd=v15.5-19.5
    - pull:19.13 | 19.12
    - cd 15.97, 19.19 | 15.93, 19.00, 17.13, 15.80

- [x] **timerBloodNova**: SPELL_CAST_START 73058, 72378
  - pull+20, cd=20
    - [x] pull:20.05 | 20.04
    - [x] cd 20.11, 20.00 | 20.19, 20.04, 20.09, 20.01

# The Plagueworks

## Rotface (right)

- [x] **timerWallSlime**: CHAT_MSG_MONSTER_YELL
  - pull+26, cd=20.5
    - pull 26.39 | 26.45
    - cd 20.56 20.57 20.58 20.55 | 20.58 20.55 20.51

- [x] **timerSlimeSpray**: SPELL_CAST_START 69508
  - pull+15, cd=25
    - 25hc pull:15.05, 27.29, 26.82, 27.62, 29.93, 27.91
    - 25hc pull:14.93, 25.26, 28.76, 25.90, 29.31
    - [ ] cd varTimer v25-30 ?

- [ ] **timerVileGasCD**: SPELL_AURA_APPLIED 72272, 72273
  - pull+24.5 ? cd = 30 ?
    - 25hc pull:26.14, 29.73 29.77 35.44?? 30.06
    - 25hc pull:24.49, 31.26, 29.91, 32.94
  - куда прикрутить отображение ренжи до боя ?

- [x] **timerStickyOoze**: SPELL_CAST_START 69774
  - cd=15
    - cd 15.03, 15.08, 15.04, 15.07, 15.01, 15.05, 15.03, 15.03

## Festergut (left)

- [ ] **timerGooCD**: UNIT_SPELLCAST_SUCCEEDED boss1 > GetSpellInfo(72299)
  - pull+13 ? 25hc cd=10 ? 10hc cd=15 ?
    - 2026.02.20 25hc: pull:16.58, cd=12.57, 11.67, 12.96, 21.68, 14.40, 12.98, 10.14, 13.78, 12.46
    - 2026.02.16 25hc: pull:17.93, cd=10.56, 10.51, 13.44, 26.25, 11.91, 14.59, 10.73, 10.09, 14.06

- [x] **timerGasSporeCD**: SPELL_CAST_SUCCESS 69278, 71221
  - pull+20, cd=v40.0-43.5
    - pull:19.94 | 19.95 | 19.94
    - cd 40.09, 43.38 | 40.10, 41.48 | 40.13, 41.29

- [x] **timerGastricBloatCD**: SPELL_AURA_APPLIED 72219, 72551, 72552, 72553
  - pull+v10.8-11.0, cd=v12.0-13.0
    - pull:10.86, 12.33, 12.03, 12.41, 12.20, 12.47, 12.33, 12.17
    - pull:10.97, 12.22, 12.41, 12.41, 12.45, 12.20, 12.32, 12.14, 12.08, 12.48
    - pull:10.91, 12.26, 12.26, 12.51, 12.54, 12.28, 12.21, 12.52, 12.07, 11.97, 13.79

- [x] **timerInhaledBlight**: SPELL_AURA_APPLIED 69166, 71912
  - pull+v33.4-33.6, cd=v33.5-35.0
    - 25hc pull:33.44, 34.98, 34.98
    - 25hc pull:33.44, 33.73, 34.36
    - 25hc pull:33.58, 34.15, 33.62

- **VileGas**
  - no timers ? is it random or what ?
  - куда прикрутить отображение ренжи до боя ?

## P.Putricide

- set Stage2 and Stage3 after timerReengage for visual clarity ?
- [x] **timerSlimePuddleCD**: SPELL_CAST_SUCCESS 70341
  - pull+10, phase2+15.5, phase3+23.5, cd=35
    - 25hc pull:9.96, Stage2:15.61, 35.03, Stage3:23.71
    - 25hc pull:10.04, Stage2:15.68, 35.09, Stage3:23.54

- [x] **timerUnboundPlagueCD**: SPELL_CAST_SUCCESS 72855, 72856, 70911
  - pull+10, phase2+55.5, phase3+58.5 ? cd=60 ?
    - pull:9.97, Stage2:55.64
    - pull:10.04

- [ ] **timerUnstableExperimentCD**: SPELL_CAST_START 70351, 71966, 71967, 71968
  - pull+30 ? phase2+25.5, cd=38 ?
    - 25hc Stage2 25.74
    - 25hc Stage2 25.61

- [x] **timerChokingGasBombCD**: SPELL_CAST_SUCCESS 71255

  - phase2+20.5, phase3+20.5, cd=36
    - 25hc Stage2:20.65, 36.00, Stage3:20.69
    - 25hc Stage2:20.68, 36.05, Stage3:20.61
  - [x] increase chokingsoon warning from 3s to 5s before cast
  
- [ ] **timerMalleableGooCD**: SPELL_CAST_SUCCESS 72615, 72295, 74280, 74281
  - phase2+10.5, phase3+17.5, cd=20
    - 25hc Stage2:10.67, 20.09, 20.01, Stage3:17.66, 20.07
    - 25hc Stage2:10.66, 20.05, 20.07, Stage3:17.64
    - check timers on 10nm/10hc/25nm

- [x] **timerMutatedPlagueCD**: SPELL_AURA_APPLIED + _DOSE 72451, 72463, 72671, 72672
  - cd=10
    - no phase3 timer because there can be distance between boss and tank ?
    - 25hc Stage3:8.79, 10.00, 10.07, 10.03
    - 25hc Stage3:8.67, 10.05, 10.13

# The Crimson Hall

## BPCouncil

  - **TargetSwitch**: SPELL_AURA_APPLIED cd=46.5 ?
    - 70952 (valanar mid) 70981 (keleseth left) 70982 (taldaram right)
      - 70952 pull:0.05
      - 70981 pull:46.45 (valanar+46.41)

  - **KineticBomb**: UNIT_SPELLCAST_SUCCEEDED pull+24, cd=18
    - pull:24.34
    - cd 19.50 18.86
      - check if different cd in 10nm/10hc

  - **GlitteringSparks**: UNIT_SPELLCAST_SUCCEEDED no pull timer ? cd=v20-21 for now ?
    - pull:14.05/[Valanar Empowered/0.05] 14.00
    - cd 20.97

  - **ShockVortex**: SPELL_CAST_START cd=18.2 ?
    - cd 20.50

  - **EmpoweredShockVortex**: SPELL_CAST_START pull+18.2, cd=30 ?
    - pull:18.23/[Valanar Empowered/0.05] 18.19
    - cd ?
    - check if variant timers
    - what start timer after 2nd valanar phase ?

  - **ConjureFlames**: SPELL_CAST_START cd=20 ?
    - nmpull:20.00/[Valanar Empowered/0.05] 19.95, Keleseth Empowered/26.45, 1.98/28.44
  
  - **EmpoweredFlames**
    - added SendSync, no idea if it works xD
      - bcz no CHAT_MSG_RAID_BOSS_EMOTE sometimes
      - CHAT_MSG_RAID_BOSS_EMOTE(msg, _, _, _, target)
        - maybe if no target, we still can get targetname from msg ? check if that needed

  - **DarkNucleus**: SPELL_SUMMON pull+12 ? cd=10 ?
    - nmpull:15.92/[Valanar Empowered/0.05] 15.88, 12.53, 14.56, Keleseth Empowered/3.44, 8.91/12.34
      - cd 12.34-14.56 ?

## Lanathel

  - [x] **FirstBite**: pull+15
    - pull:14.89

  - [x] **PactDarkfallen**: SPELL_AURA_APPLIED pull+15, InciteTerror+25.5, cd=30.5
    - pull:14.98
    - InciteTerror+25.44
    - cd 30.59, 30.55, 30.52

  - [ ] **SwarmingShadows**: CHAT_MSG_RAID_BOSS_EMOTE pull+30.5, InciteTerror+30.5, cd=30.5
    - pull:30.48
    - InciteTerror+
    - cd 30.48, 30.55, 30.55

  - **BloodBolt**: SPELL_CAST_SUCCESS no pull+ timer ? no InciteTerror+ timer ? cd=v10-15
    - pull:21.50
    - InciteTerror+13.98
    - cd 14.73, 14.30, 12.77, 11.42, 10.94, 10.97, 10.13, 12.05, 10.47
      - v10.47-14.73

  - [ ] **InciteTerror**: SPELL_CAST_SUCCESS pull+127(25nm/hc), pull+124(10nm/hc), cd=100
    - check pull/cd timers for 10nm/10hc/25nm, cd timer for 25hc
    - 25nm pull:130.84 - but it starts moving 3s before = 127

# Frostwing Halls

## Valithria

- [ ] **Suppressers**: pull+70 > 61 > 61 > 61 > ?

- [ ] **BlazingSkeleton**: pull+30 > 61 > 62 > 63 ?

- [ ] **Abom**: pull+5 > 60 > 60 > 60 ?

- [ ] **Portal**: UNIT_SPELLCAST_SUCCEEDED pull+45, cd=45
    - pull:47.42
    - cd 48.00, 47.80

## Sindragosa

- [x] **Airphase**: CHAT_MSG_MONSTER_YELL pull+50, cd=120
    - pull:49.89
    - cd 120.09

- [ ] **Groundphase**: Airphase+45 ? (46s shedule)
    - Airphase+
      - 45.24 from 45.2workaround
      - 44.61 44.91 from UNIT_TARGET boss1target
    - 45.3 for now, check it proper grounding works or it fires from workaround only

- [ ] **UnchainedMagic**: SPELL_CAST_SUCCESS pull+10.5 ? SindragosaLanded+13 ? cd=33.5 ?
    - pull 11.18 10.83
    - SindragosaLanded+13.84 13.13 OR stage1.5+59.08 57.73?
    - cd 34.64 32.48 31.91 31.72
    - need keep arg for cd ? cuz it can be delayed by other casts

- [x] **FrostBreath**: SPELL_CAST_START varCD=20-25
    - add pull and SindragosaLanded timers ?
      - pull+11.52
      - SindragosaLanded+12.28 
      - no reset on phase2
    - cd 21.72 21.60 21.25 22.91
      - idk if var timers need keep arg ? bcz it can be delayed by other casts

- [x] **IcyGrip**
    - no events at all ?
    - it can be delayed by other casts

- [ ] **BlisteringCold**: SPELL_CAST_START pull+v33.5-35 ? SindragosaLanded+v37-38.5, Phase2+v35-36.5, cd=v66-67.5 ?
    - pull+36.42 35.00 | -1.5=34.92 33.5
    - SindragosaLanded+38.74 38.50 | -1.5=37.24 37.00
    - phase2+36.60 | -1.5=35.1
      - -1.5 cuz ~1.5s between IcyGrip and BlisteringCold
    - it can be delayed by delayed IcyGrip

- [ ] **TailSmash**: SPELL_CAST_START pull+20, SindragosaLanded+20 ? cd=29
    - pull+19.97 19.98
    - SindragosaLanded+20.09 21.41 19.39
    - cd 29.19 29.18 28.28 | phase2 cd 31.64 32.00 ?
      - var timer v28-32 ?

# The Frozen Throne

## Lich King

- [ ] **Infest**: SPELL_CAST_START pull+5, phase2+17, cd="v21-24"
    - pull 5.04 5.06
    - phase2 17.45 17.55
    - cd 23.89, 21.66 21.41, 22.59, 24.58, 23.81, 22.64, 21.63, 22.09

- [x] **DrudgeGhouls**: SPELL_CAST_START 70358 pull+10, cd=30
    - pull:10.58 10.02
    - cd 30.03, 30.06, 29.98, 30.08, 30.08, 30.02, 30.02, 30.06   

- [x] **Trap**: SPELL_CAST_START pull+15, cd=15
    - pull:15.08
    - cd 16.03, 15.08, 15.09, 16.81, 15.02
      - cd var timer "v15-17" or nah ?

- [ ] **ShamblingHorror**: SPELL_SUMMON pull+20, cd=60
    - [x] pull+21.05
    - [x] cd 60.11, 60.05, 60.05, 60.08
    - Enrage/aoe timers ?

- [ ] **NecroticPlague**: SPELL_CAST_SUCCESS pull+30, cd=30
    - 25hc pull+31.02 | 25 nm pull:30.09
      - check if normal and heroic have different pull timers
    - cd 30.08, 30.02, 32.02, 30.05, 30.08, 30.03, 30.08

- [x] **RagingSpirit**: SPELL_CAST_SUCCESS 69200 phase1.5+3, phase1.5cd=22, phase2.5+5, phase2.5cd=17
    - phase1.5 3.14 3.03
    - phase2.5 4.91 4.99
    - cd phase1.5 22.02, 22.12 22.02, 22.14
    - cd phase2.5 17.06, 17.10, 17.03 17.17, 17.03, 17.02  

- [ ] **SoulShriek**: SPELL_CAST_START > RagingSpirit+"v21-23.5", cd=12
    - after RagingSpirit spell_cast_success 21.41 23.44 21.66; 22.28 22.48 21.98
    - cd 12.24
    - no idea how it behaves after phase3 frostmourne room

- [ ] **Soulreaper**: SPELL_CAST_SUCCESS phase2+32, phase3=37.5, leftFrostmourne+12.4, cd=34 ?
    - phase2+31.46 31.67
    - phase3+37.89 -25nm
    - leftFrostmoure 12.71 | 12.44
    - cd phase2 34.25, 34.18, cd phase3/leftFrostmourne 36.27
      - need keep arg ? var timer ? different cd on p2/p3 ? what ?
    - 10hc logs where ?

- [ ] **Defile**: SPELL_CAST_START phase2+37, phase3+32 ? leftFrostmourne+1.4, cd=32 ?
    - phase2+36.96 37.02
    - phase3 32.97 -25nm
    - leftFrostmourne+1.40 1.39
    - cd phase2 32.83, 34.99 | cd leftFrostmourne 35.03 | 33.99
      - make var timer "v32-35" ?
    - 10hc logs where
    
- [ ] **SummonValkyr**: SPELL_SUMMON phase2+16.50, cd=48.5
    - Stage2+15.44, cd = 47.60, 48.24
    - phase2+16.58
    - cd 49.5 between 1st valks in a pack, but 1 sometimes missing, soo... cd = 48.5 +keep ?
    - missing UNIT_SPELLCAST_SUCCEEDED, using SPELL_SUMMON
    - sometimes missing first phase2 SPELL_SUMMON event
    - use CHAT_MSG_MONSTER_YELL instead of SPELL_SUMMON
      - ruRU "Валь'кира, твой господин зовет!"
      - enUS "Val'kyr, your master calls!"
      - phase2+15.52 | 15.44 | 15.57 | 15.44 | 15.56
      - cd = 48.25 | 47.60, 48.24 | 25nm 49.41

- [x] **VileSpirit**: SPELL_CAST_START phase3 ? leftFrostmourne+12, cd=30.5
    - phase3+47.17 -25nm ??? HUH ?
      - is it real cd or thats because someone died in HarvestSoul ?
    - leftFrostmourne+ 12.73 | 12.56
    - cd 30.71 30.99
    - 10hc/25nm logs where

- [ ] **HarvestSoul**: SPELL_CAST_SUCCESS phase3+11, cd=75 ?
    - phase3+11.09
    - cd ?

- [x] **HarvestSoul(Heroic)**: SPELL_CAST_SUCCESS phase3+11, leftFrostmourne+56
    - phase3+11.17
    - leftFrostmourne 56.47