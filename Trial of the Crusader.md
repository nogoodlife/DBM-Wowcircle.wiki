## Northrend Beasts

- **timerNextBoss** 182
  - 25hc Gormok +182.79|182.74=Dreadscale +0.40|0.39=Acidmaw

## Stage One: Gormok the Impaler

- [x] **timerNextStomp**: SPELL_CAST_START 66330, 67647, 67648, 67649
  - pull+14.5, cd=20
    - 25hc pull:14.53, 20.07, 20.03, 20.08, 20.09, 20.07, 20.04, 20.03
    - 25hc pull:14.48, 20.05, 20.04, 20.03, 20.01, 20.10, 20.06, 20.08
- [x] **timerImpaleCD**: SPELL_AURA_APPLIED + _DOSE 67477, 66331, 67478, 67479
  - pull+v16.0-18.5, cd=v8.0-10.0
    - pull:17.81 
    - 25hc pull:17.29, 9.26, 8.09, 8.10, 9.31, 8.48, 9.38, 8.38, 9.70, 9.86
    - 25hc pull:18.35, 9.18, 8.66, 8.98, 8.31, 8.34, 9.91, 9.80, 9.33, 9.19, 9.76
- [x] **timerRisingAnger**: SPELL_AURA_APPLIED + _DOSE 66636
  - pull v18.2-30 ? cd v15-30
    - 25hc pull:18.79, cd = 29.18, 19, 23.83
    - 25hc pull:24.95, cd = 15.37, 15.33, 17.9
    - 25hc pull:29.40, cd = 19.87, 16.69, 23.41
  - need more logs

## Stage Two: Acidmaw (left) & Dreadscale (right)

  - [ ] **Submerge**: UNIT_SPELLCAST_SUCCEEDED
    - ofcource no events at all, because why no ? ...
    - add shedule for submerge acidmaw/dreadscale
  - [ ] **Emerge**: UNIT_SPELLCAST_SUCCEEDED
    - event exists only for Acidmaw or what ? maybe Dreadscale died ? need logs
    - "Появление-npc:35144-262 = pull:73.21/[Stage 1/0.00, Stage 1.5/57.13, Stage 2/13.56] 2.52/16.08/73.21, 50.74"
  - [ ] **AcidicSpew**
  - [ ] **MoltenSpew**
  - [ ] **Sweep**: SPELL_CAST_START phase2+16.3, emerge_acidmaw+22 ? emerge_dreadscale+14.8 ? cd=16.5 ?
    - phase2+16.38
    - cd 17.04
    - emerge acidmaw
    - emerge dreadscale
    - "Сбивание-67646-npc:35144-262 = pull:87.07/[Stage 1/0.00, Stage 1.5/57.13, Stage 2/13.56] 16.38/29.94/87.07, 1.60, 15.44, 1.58"
  - [ ] **ParalyticSpray**: SPELL_CAST_START phase2+8 ? emerge_acidmaw+16.7 ?? cd=6 ?
    - phase2+8.32
    - emerge acidmaw
    - cd 11.23, 6.88, 11.27, 6.30 |
    - "Парализующие брызги-67617-npc:35144-262 = pull:79.01/[Stage 1/0.00, Stage 1.5/57.13, Stage 2/13.56] 8.32/21.88/79.01, 11.23, 6.88, 11.27, 6.30"
  - [ ] **BurningSpray**: SPELL_CAST_START 
  - [ ] **ParalyticBite**
  - [ ] **BurningBite**: SPELL_CAST_SUCCESS phase2+14, emerge_dreadscale+14.2 ? cd=15 ?
    - phase2+13.97
    - emerge dreadscale
    - cd
    - "Обжигающий укус-67626-npc:34799-260 = pull:84.66/[Stage 1/0.00, Stage 1.5/57.13, Stage 2/13.56] 13.97/27.53/84.66",
  - [ ] **SlimePool**: SPELL_CAST_SUCCESS phase2+13, emerge_acidmaw/_dreadscale+12 ? cd=12
    - Dreadscale phase2+13.06
    - Dreadscale cd 12.01, 12.11
    - emerge acidmaw
    - emerge dreadscale
    - "Лужа жижи-67643-npc:34799-260 = pull:83.75/[Stage 1/0.00, Stage 1.5/57.13, Stage 2/13.56] 13.06/26.62/83.74, 12.01, 12.11

## Stage Three: Icehowl

- [ ] **timerBreathCD**: SPELL_CAST_SUCCESS 66689, 67650, 67651, 67652
  - phase3+14.5 ? cd ? Frothing Rage + ?
    -phase3+14.65

Stage3 : 20.01, Massive Crash start/11.21, Staggered/11.30, 21.05, Massive Crash start/19.65, 35.48, Massive Crash start/17.18, Staggered/11.32, 21.41

"Кипящая ярость-67659
Stage 3/0.58, Massive Crash start/31.22, Staggered/11.30, Massive Crash start/40.70, 11.01, Massive Crash start/41.65, Staggered/11.32

  - [ ] **Crash**: UNIT_SPELLCAST_START phase3+31.7 ?
    - phase3+31.72 ?