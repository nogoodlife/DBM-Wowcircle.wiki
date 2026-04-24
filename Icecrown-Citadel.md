# The Lower Spire

## Lord Marrowgar

### Announces
[x] preWarnWhirlwind: 5s prewarn  
[x] warnBoneSpike: cast start warn  
[x] warnImpale: NewTargetNoFilterAnnounce  

### Warnings
[x] specWarnColdflame: damage + antispam  
[x] specWarnWhirlwind: SPELL_AURA_APPLIED bonestorm  

### Timers

**berserkTimer**: 600  
[x] **timerBoneSpike**: SPELL_CAST_START 69057, 70826, 72088, 72089; 73144, 73145  
pull+15, cd=18  
25nm: > Bone Storm removed+15  
25hc: pause timerBoneSpike on Whirlwind 69076 SPELL_CAST_START and resume on Whirlwind 69076 SPELL_AURA_APPLIED
  - 25nm pull:15.01, 18.07, Bone Storm removed:15.01, 18.08, 18.05, Bone Storm removed:15.10, 18.09, 18.06  

[x] **timerWhirlwindCD**: SPELL_CAST_START 69076
pull+45, cd=90  
  - 25nm pull:45.06, Bone Storm applied/3.04, Bone Storm removed/30.02, 57.34/87.36/90.39, Bone Storm applied/3.06, Bone Storm removed/30.15, 57.45/87.59/90.65

[x] **timerWhirlwind**: duration timer  
[x] **timerBoneSpikeUp**: cast timer  
[x] **timerBoned**: 8s achievement timer  
add achievement failed conditions ?


## Lady Deathwhisper

### Announces
[x] warnAddsSoon: 5s prewarn  
warnReanimating  
[x] warnDarkTransformation: DeformedFanatic +mark  
warnDarkEmpowerment  
[x] warnDominateMind: NewTargetNoFilterAnnounce  
warnSummonSpirit  
[x] warnPhase2  
warnTouchInsignificance  

### Warnings
[x] specWarnVampricMight: dispell magic from add  
[x] specWarnDarkMartyrdom: run from explosion cast start  
[x] specWarnDeathDecay: gtfo warn +watchfeet  
[x] specWarnCurseTorpor: warn +stopcast  
specWarnTouchInsignificance  
specWarnFrostbolt  
[x] specWarnVengefulShade: warn when you explode spirit +failed  
[x] specWarnVengefulShadeOnYou: NewSpecialWarningRun +runaway   


### Timers

[x] **berserkTimer**: 600  
[x] **Adds**:  
pull+9, cd=45 always, no restart on phase2
  - no adds on p2 on 25nm or what?

[x] **timerDominateMindCD**: SPELL_CAST_SUCCESS 71289  
pull+30, cd=40
  - pull:31.66 | 29.90
  - cd 40.06, 40.17, 40.03 | 40.01 40.01
    - always same cd, no restart on phase2
  - [ ] add 3s prewarning when people should use their fears, ams, etc. ?
    - [x] make it NewCDCountTimer by default
    - check remove buffs list, its clearly missing some spells?

[ ] **timerTouchInsignificanceCD**: SPELL_CAST_SUCCESS 71204  
phase2+6, cd=6
  - 25nm Stage2:8.16, 10.35, 8.42, 6.39, 8.34, 6.70, 7.74, 8.50, 6.27, 8.32, 10.54, 8.21, 8.41, 8.33, 8.43, 8.84, 7.63, 6.50, 8.30
    - varTimer v6.3-10.6 ?

[ ] **timerSummonSpiritCD**: SPELL_SUMMON 71426
  - sometimes missing SPELL_SUMMON events ...
  - phase2+12, cd=v12.7-16.9 ?
  - [x] return to UNIT_SPELLCAST_SUCCEEDED
    - 25HC: GetSpellInfo(72478) ??? Призыв дух**ов** 
      - Stage2:11.99, 14.90, 15.53, 15.35, 14.85, 16.62
    - 25nm:  GetSpellInfo(72478) ??? Призыв дух**ов** 
      - Stage2:12.05, 13.39, 13.28
      - Stage2:12.08, 13.97, 15.51, 15.66, 13.57, 14.87, 14.47, 14.10
      - Stage2:12.32, 16.74, 14.72, 14.44, 14.77, 14.60, 14.51, 14.82, 12.71, 14.10, 14.83
      - stage2:12.20, 16.86, 14.03, 14.91, 14.64, 14.72, 16.50, 13.52, 15.66, 13.88, 14.89, 12.91
    - check what spell name in 10nm/10hc ?

[x] **timerFrostboltVolleyCD**: SPELL_CAST_SUCCESS 72905, 72906, 72907, 72908
phase2+20, cd=20
  - phase2+20.08 | 20.06
  - cd 20.00 | 20.11, 20.02, 20.04

[x] **Frostbolt**
  - [x] added filter specWarnFrostbolt when interrupt on cd
  - [ ] add filter for players without interrupts - dbm-core.lua/CheckInterruptFilter
    - [x] full ignore for PRIEST, WARLOCK, PALADIN, DRUID for now

## Gunship Battle

[x] **Adds**: pull+12, cd = 60 ?  
[x] **BelowZero**: pull+39(Alliance)/+37(Horde) ? < it autocorrects itself later

## Deathbringer Saurfang

[ ] **CombatStart**: CHAT_MSG_MONSTER_YELL  
Alliance=100.45, Horde=99.83
  - var timers? WUT ??? need more logs
  - PullAlliance > INSTANCE_ENCOUNTER_ENGAGE_UNIT = 100.5 | 100.66 | 100.55
    - PullAlliance RU	= "Все павшие воины Орды, все дохлые псы Альянса – все пополнят армию Короля-лича. Даже сейчас валь'киры воскрешают ваших покойников, чтобы те стали частью Плети!"
    - PullAlliance EN	= "For every Horde soldier that you killed -- for every Alliance dog that fell, the Lich King's armies grew. Even now the val'kyr work to raise your fallen as Scourge."	
  - PullHorde > INSTANCE_ENCOUNTER_ENGAGE_UNIT = 99.88
    - PullHorde RU	= "Кор'крон, выдвигайтесь! Герои, будьте начеку. Плеть только что..."
    - PullHorde EN	= "Kor'kron, move out! Champions, watch your backs. The Scourge have been..."

[ ] **timerCallBloodBeast**: SPELL_SUMMON 72172, 72173 72356, 72357, 72358  
 pull+40, cd=40  
  - sometimes missing all SPELL_SUMMON events ...
  - but we still need this to get beasts GUIDs =_=
    - maybe scan CID instead of GUIDs ?
  - [ ] use SPELL_CAST_SUCCESS 72172, 72173 72356, 72357, 72358 for timer ?
  - or UNIT_SPELLCAST_SUCCEEDED boss1 > spellname=GetSpellInfo(72173)
    - check if events exist on 10nm/10hc/25nm
  - [x] fix prewarning, from 10s to 5s

[x] **timerRuneofBlood**: SPELL_CAST_SUCCESS 72410  
pull+19.2, cd=19.5  
  - pull:19.20 | 19.24
  - cd 19.59, 19.64 | 19.59, 19.55, 19.57, 19.51

[x] **timerBoilingBlood**: SPELL_CAST_SUCCESS 72385, 72441, 72442, 72443  
pull+19.1, cd=v15.5-19.5
  - pull:19.13 | 19.12
  - cd 15.97, 19.19 | 15.93, 19.00, 17.13, 15.80

[x] **timerBloodNova**: SPELL_CAST_START 73058, 72378  
pull+20, cd=20  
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

### Announces

### Warnings

[x] specWarnPungentBlight: warn on cast start +aesoon  
[x] specWarnInhaled3: warn on 3 boss stacks +holdit  
[x] specWarnGastricBloat: warn on 9 stacks +stackhigh

### Timers

[ ] **timerGooCD**: UNIT_SPELLCAST_SUCCEEDED boss1 > GetSpellInfo(72299)  
25hc pull 16.5-19.5 ? cd=10.5-26.5 ?  
10nm/10hc/25nm pull ? cd=30 ?
  - what pull/cd on 10nm/25nm/10hc ?
    - [2026.02.16] 25hc: pull:17.93, 10.56, 10.51, 13.44, 26.25, 11.91, 14.59, 10.73, 10.09, 14.06
    - [2026.02.20] 25hc: pull:16.58, 12.57, 11.67, 12.96, 21.68, 14.40, 12.98, 10.14, 13.78, 12.46
    - [2026.03.20] 25hc: pull:19.20, 22.75, 13.95, 12.59, 14.66, 13.52, 11.36, 14.48, 25.54, 12.04, 11.57, 12.98, 14.84

[x] **timerGasSporeCD**: SPELL_CAST_SUCCESS 69278, 71221  
pull+20, cd=v40.0-43.5 (4th cast "v50.0-51.5")
  - 25hc pull:20.06, 40.06, 42.28, 50.42, 40.05
  - 25hc pull:19.98, 40.07, 41.91, 51.53, 40.06

[x] **timerGastricBloatCD**: SPELL_AURA_APPLIED 72219, 72551, 72552, 72553
pull+v10.8-11.0, cd=v12.0-13.0  
  - pull:10.86, 12.33, 12.03, 12.41, 12.20, 12.47, 12.33, 12.17
  - pull:10.97, 12.22, 12.41, 12.41, 12.45, 12.20, 12.32, 12.14, 12.08, 12.48
  - pull:10.91, 12.26, 12.26, 12.51, 12.54, 12.28, 12.21, 12.52, 12.07, 11.97, 13.79  

[x] **timerInhaledBlight**: SPELL_AURA_APPLIED 69166, 71912  
pull+v33.4-33.6, cd=v33.5-35.0
  - 25hc pull:33.44, 34.98, 34.98
  - 25hc pull:33.44, 33.73, 34.36
  - 25hc pull:33.58, 34.15, 33.62

[x] **timerPungentBlight**: SPELL_AURA_APPLIED 69166, 71912 (stacks>=3)  
3rd stack +30.3
  - [ ] make it v30.3-31.5 or nah
    - 25hc 30.34 | 31.44 | 30.8 ... +3s cast time

[ ] **timerVileGasCD**: SPELL_CAST_SUCCESS 69240, 71218, 73019, 73020  
pull+9.95, cd= {30, 40, 41, 20, 30, 40}
  - how the f that works ? any elpers ?
    - 25hc pull:9.92, 30.06, 40.08, 41.48, 20.76
    - 25hc pull:10.05, 30.00, 40.08, **62.68**, 30.00 ... [2026-03-20]
    - 25hc pull:9.93, 30.14, 39.98, 41.98, 21.40, 30.11, 40.08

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

- [x] **timerTargetSwitch**: SPELL_AURA_APPLIED
  - 70952 (valanar mid) 70981 (keleseth left) 70982 (taldaram right)
  - cd=46.5 ? 
  - [ ] maybe varTimer v46.35-46.6 ?
    - 25hc pull:0.05 | 0.01 | 0.13
    - 25hc 1rst+46.41 | 1rst+46.57 | 1st+46.36 | 2nd+46.54 | 2nd+46.57

- [ ] **timerKineticBombCD**: UNIT_SPELLCAST_SUCCEEDED GetSpellInfo(72080)
  - pull+24 ? cd=18 ?
    - 25hc pull:23.92, 18.77, 21.36, 23.14, 22.35
    - 25hc pull:22.21, 22.17, 24.06, 21.76
      - check if different cd in 10nm/10hc/25nm

- [ ] **timerGlitteringSparksCD**: UNIT_SPELLCAST_SUCCEEDED GetSpellInfo(71807)
  - no pull timer ? cd=v20-21 for now ?
    - pull:14.05/[Valanar Empowered/0.05] 14.00
    - cd 20.97
    - 25hc pull:14.61/[Valanar Empowered/0.01] 14.60, 19.08, Taldaram Empowered/12.89, 17.69/30.58
    - pull:14.88/[Valanar Empowered/0.13] 14.75, 20.02, Taldaram Empowered/11.59, 34.97/46.56
  - [ ] remove this timer or what? v17.7-46.6 cd = complete bullshit
  - maybe i don't understand how it works ?

- [ ] **timerEmpoweredShockVortex**: SPELL_CAST_START 72039, 73037, 73038, 73039
  - pull+18.2 ? cd=30
    - [ ] pull v15.5-18.5 ?
    - pull:18.23/[Valanar Empowered/0.05] 18.19
    - 25hc pull:15.64/[Valanar Empowered/0.01] 15.63, 29.99
    - 25hc pull:16.64/[Valanar Empowered/0.13] 16.52

- [ ] **timerShockVortex**: SPELL_CAST_START 72037
  - cd=18.2 ? 
    - [ ] cd varTimer v18.5-21.9 ?
    - 25hc pull:75.66/[Valanar Empowered/0.01, Taldaram Empowered/46.57] 29.08/75.66, Keleseth Empowered/17.46, 1.59/19.05
    - 25hc pull:46.74/[Valanar Empowered/0.13, Taldaram Empowered/46.36] 0.25/46.61, 18.52, 21.85

- [ ] **timerConjureFlamesCD**: SPELL_CAST_START 71718
  - cd=20
    - [ ] add pull timer 20, and cd v20-... ?
    - 25nm pull:20.00/[Valanar Empowered/0.05] 19.95, Keleseth Empowered/26.45, 1.98/28.44
    - 25hc pull:20.15/[Valanar Empowered/0.01] 20.14, 23.10, Taldaram Empowered/3.33, Keleseth Empowered/46.54",
    - 25hc pull:20.12/[Valanar Empowered/0.13] 19.99, 20.45, Taldaram Empowered/5.92, Keleseth Empowered/46.57"

- **EmpoweredFlames**: > timerConjureFlamesCD SPELL_CAST_START 72040
  - [ ] need its own timer, taldaram+v21.7-25.1 ? cd v16-17.9 ?
  - [x] added SendSync, no idea if it works xD
    - bcz no CHAT_MSG_RAID_BOSS_EMOTE sometimes
    - CHAT_MSG_RAID_BOSS_EMOTE(msg, _, _, _, target)
  - SPELL_CAST_START 72040
    - 25hc pull:71.65/[Valanar Empowered/0.01, Taldaram Empowered/46.57] 25.07/71.64, 16.10, Keleseth Empowered/5.37"
    - 25hc pull:68.22/[Valanar Empowered/0.13, Taldaram Empowered/46.36] 21.73/68.09, 17.85, Keleseth Empowered/6.99"

- [ ] **timerDarkNucleusCD**: SPELL_SUMMON 71943
  - pull+12 ? cd=10 ?
    - [ ] pull v12.79-15.92 ? cd v12.22-16.08 ?
    - 25nm pull:15.92/[Valanar Empowered/0.05] 15.88, 12.53, 14.56, Keleseth Empowered/3.44, 8.91/12.34
    - 25hc pull:14.25/[Valanar Empowered/0.01] 14.25, 12.56, 14.16, Taldaram Empowered/5.60, 8.91/14.51, 12.35, 14.98, Keleseth Empowered/10.30, 5.78/16.08
    - pull:12.79/[Valanar Empowered/0.13] 12.66, 10.16, 14.06, Taldaram Empowered/9.48, 4.76/14.24, 12.22, 14.52, 14.44

## Lanathel

- [x] **FirstBite**: pull+15
    - pull:14.89

- [x] **timerNextPactDarkfallen**: SPELL_AURA_APPLIED 71340
  - pull+15, InciteTerror+25.5, cd=30.5
    - 25hc pull:14.98, 30.59, 30.55, 30.52, Incite Terror:25.44
    - 25hc pull:15.12, 30.56, 30.64, 30.53, Incite Terror:25.52, 30.59
    - 25hc pull:15.03, 30.50, 30.59, 30.50, Incite Terror:25.45, 30.57

- [x] **timerNextSwarmingShadows**: CHAT_MSG_RAID_BOSS_EMOTE SwarmingShadows
  - pull+30.5, InciteTerror+30.5, cd=30.5
    - pull:30.48 | 30.42
    - InciteTerror+30.50
    - cd 30.48, 30.55, 30.55 | 30.48, 30.66, 30.58, 30.52

- **timerBloodBoltCD**: SPELL_CAST_SUCCESS 71818, 71819, 71820, 71821
  - no pull+ timer ? no InciteTerror+ timer ? cd=v10-15
    - 25hc pull:21.61, 0.00, 11.72, 0.00, 14.35, 0.00, 12.34, 0.00, 13.43, 0.00, 12.69, 0.00, 10.11, 0.00, 12.35, 0.00, 14.58, 0.00, Incite Terror/7.79, 14.00/21.79, 0.00, 10.33, 0.00, 1.94, 0.00, 9.49, 0.00, 4.91, 0.00, 7.85, 0.00, 6.99
    - 25hc pull:23.47, 0.00, 14.74, 0.00, 14.83, 0.00, 12.84, 0.00, 10.76, 0.00, 14.24, 0.00, 10.97, 0.00, 11.89, 0.00, Incite Terror/17.28, 7.38/24.65, 0.00, 12.79, 0.00, 4.25, 0.00, 10.80, 0.00, 1.46, 0.00, 11.46, 0.00, 1.93, 0.00, 8.69, 0.00, 2.98
  - v10-15 before InciteTerror, remove timer after InciteTerror bcz its bullshit ?
    - [ ] or just delete it completely
  - check how it works in 10nm/10hc/25nm

- [ ] **timerNextInciteTerror**: SPELL_CAST_SUCCESS 73070
  - 10nm/10hc pull+124 ? cd=120 ?
  - 25nm/25hc pull+127, cd=100 ?
    - check pull/cd timers for 10nm/10hc, cd timer for 25nm/25hc
    - 25nm pull:130.84
    - 25hc pull:131.00 | 131.03
      - [ ] make it NewVarTimer v127-131; 127 - boss start moving, 131 - actual cast

# Frostwing Halls

## Valithria

- [ ] **Suppressers**: pull+70 > 61 > 61 > 61 > ?

- [ ] **BlazingSkeleton**: pull+30 > 61 > 62 > 63 ?

- [ ] **Abom**: pull+5 > 60 > 60 > 60 ?

- [ ] **Portal**: UNIT_SPELLCAST_SUCCEEDED
  - pull+45, cd=45
    - pull:47.42
    - cd 48.00, 47.80

## Sindragosa

- [x] **Airphase**: CHAT_MSG_MONSTER_YELL pull+50, cd=120
    - pull:49.89
    - cd 120.09

- [x] **timerNextGroundphase**: UNIT_TARGET boss1
  - v44.2-45.8, landingPhaseWorkaround shedule = 46.5
    - Airphase+44.61 44.91 45.22 45.77 45.81 44.27 44.56 45.22
  - Boss should be in target or focus for that event to appear on landing. Thats why we use Sync to recieve info from other dbm users

- [x] **timerUnchainedMagic**: SPELL_CAST_SUCCESS 69762
  - pull+v10.5-12.5, SindragosaLanded+v12.5-13.9, cd=v30.0-35.0
    - it can be delayed by other casts
    - 25nm pull:12.49, 34.98, Stage1:13.80, 32.07, Stage1:12.60, 32.46
    - 25hc pull:10.84, 30.09, Stage1:13.14, 32.08, Stage1:14.73, 33.74

- [x] **timerNextFrostBreath**: SPELL_CAST_START 69649, 71056, 71057, 71058 or 73061, 73062, 73063, 73064
  - varCD=20-25
    - add pull and SindragosaLanded timers ?
    - no reset on phase2
    - cast can be delayed by other casts
    - 25nm pull:9.84, 22.52, Stage1:11.98, 23.94, 22.86, Stage1:11.07, 22.83, 24.04

- [ ] **IcyGrip**
    - no events at all ?
    - it can be delayed by other casts

- [ ] **timerNextBlisteringCold**: SPELL_CAST_START 70123, 71047, 71048, 71049
  - pull+v33.5-36.5, SindragosaLanded+v36-40, Phase2+v35-36.5 ? cd=v66-67.5 ?
    - it can be delayed by delayed IcyGrip be FrostBreath cast
    - -1.5 cuz IcyGrip ~1.5s before BlisteringCold cast start
    - 25nm pull:35.42, Stage1:39.78, Stage1:39.98  
    - 25hc pull:34.94, Stage1:38.91, Stage1:36.80

- [x] **timerTailSmash**: SPELL_CAST_START 71077
  - pull+20, SindragosaLanded+20 ? cd=29
    - pull+19.97 19.98
    - SindragosaLanded+20.09 21.41 19.39
    - cd 29.19 29.18 28.28 31.64 32.00
      - cd var timer v28-32 ?
    - 25nm pull:19.99, Stage1:21.40, 30.46, Stage1:19.39, 31.04


# The Frozen Throne

## Lich King

- [x] **timerInfestCD**: SPELL_CAST_START 70541, 73779, 73780, 73781
  - pull+5, phase2+17.4, cd=v21.1-24.6
    - 25hc pull:5.09, 22.23, 22.26, 24.20, 21.31, 23.47, 22.56, Stage2:17.49, 22.71, 21.82, 23.39, 23.57, 21.81, 23.61, 21.84, 21.79, 23.74, 23.31, 22.75, 22.67, 21.15, 21.67, 23.08

- [x] **timerDrudgeGhouls**: SPELL_CAST_START 70358 
  - pull+10, cd=30
    - 25hc pull:10.07, 30.06, 30.07, 30.06, 30.09

- [ ] **timerShamblingHorror**: SPELL_SUMMON 70372
  - pull+20, cd=60
	  - 25hc pull:21.02, 60.06, 60.03
  - **timerEnrageCD**: SPELL_CAST_START 72143, 72146, 72147, 72148
    - summon+19 ? cd=d20 ?
    - how tf is that works ?
      - pull:40.04, 21.21, 21.47, 22.54, 22.75

- [x] **timerTrapCD**: SPELL_CAST_START 73539
  - pull+15, cd=15
    - pull:15.08
    - cd 16.03, 15.08, 15.09, 16.81, 15.02
      - cd var timer "v15-17" or nah ?

- [ ] **timerNecroticPlagueCD**: SPELL_CAST_SUCCESS 70337, 73912, 73913, 73914
  - pull+30, cd=30
    - 25hc pull+31.02 | 25 nm pull:30.09
      - check if normal and heroic have different pull timers
    - cd 30.08, 30.02, 32.02, 30.05, 30.08, 30.03, 30.08

- [x] **timerRagingSpiritCD**: SPELL_CAST_SUCCESS 69200
  - phase1.5+3, phase1.5cd=22, phase2.5+5, phase2.5cd=17
    - 25hc Stage1.5: 3.16, 22.02, 22.04, Stage2.5: 4.94, 17.08, 17.10, 17.08

- [ ] **timerSoulShriekCD**: SPELL_CAST_START 69242, 73800, 73801, 73802
  - RagingSpirit+"v21-23.5", cd=12
    - after RagingSpirit spell_cast_success 21.41 23.44 21.66; 22.28 22.48 21.98
    - cd 12.24
    - no idea how it behaves after phase3 frostmourne room
    - [ ] add timers on nameplate events

- [x] **timerSoulreaperCD**: SPELL_CAST_SUCCESS 69409, 73797, 73798, 73799
  - phase2+31.5, phase3=37.5, leftFrostmourne+v10.5-18, cd=v33.6-38.6
    - leftFrostmoure timer has big variance bcz SoulReaper has his own ~5s variance + can it be delayed by VileSpirit cast ~+5.5
    - 25hc Stage2:31.44, 35.07, 33.80, 33.75, 37.51, 36.85, 34.73, 33.63, 34.24, 34.68, Left Frostmourne:18.00, 35.17, Left Frostmourne:10.53, 38.62

- [ ] **timerDefileCD**: SPELL_CAST_START 72762
  - phase2+37, phase3+32 ? leftFrostmourne+1.4, cd=v32.1-35.0
    - 25hc Stage2:36.94, 32.53, 33.61, 33.01, 33.45, 32.15, 34.42, 33.75, 34.55, 32.66, Left Frostmourne:1.49, 34.53, Left Frostmourne:1.42, 33.23, Left Frostmourne:1.40
    
- [ ] **timerSummonValkyr**: CHAT_MSG_MONSTER_YELL + SPELL_SUMMON 69037
  - phase2+15.5, cd=v45.5-50.0
  - missing UNIT_SPELLCAST_SUCCEEDED
  - sometimes missing first phase2 SPELL_SUMMON event
  - [x] use CHAT_MSG_MONSTER_YELL for timer, and SPELL_SUMMON for icons
    - ruRU "Валь'кира, твой господин зовет!"
    - enUS "Val'kyr, your master calls!"
    - 25nm Stage2:15.56, 48.43, 50.01
    - 25hc Stage2:15.46, 50.04, 45.54, 49.26, 49.15, 45.71, 47.63, 48.80

- [x] **timerVileSpirit**: SPELL_CAST_START 70498
  - phase3+17 ? leftFrostmourne+12, cd=30.5
    - 10hc/25nm logs where
    - 25hc Left Frostmourne:12.49, 31.08, Left Frostmourne:12.56, 31.04, Left Frostmourne:12.41

- [ ] **timerHarvestSoulCD**: SPELL_CAST_SUCCESS 68980, 74325, 74326, 74327
  - phase3+11, cd=75 ?
    - phase3+11.09
    - cd ?

- [x] **timerHarvestSoulCD(Heroic)**: SPELL_CAST_SUCCESS 73654, 74295, 74296, 74297
  - phase3+11, leftFrostmourne+56.5
		- 25hc Stage3:11.11, Left Frostmourne:56.53, Left Frostmourne:56.61

- **IceSphere**
  - [ ] add warning on nameplate events