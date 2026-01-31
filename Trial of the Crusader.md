## Northrend Beasts

## Stage One: Gormok the Impaler

  - [x] **Stomp**: SPELL_CAST_START pull+15 ? cd=20
    - pull:14.54
    - cd 20.06, 20.08
  - [ ] **Impale**: SPELL_AURA_APPLIED + _DOSE pull+8 ? cd=8 ?
    - pull:17.81
    - cd 9.63, 8.40, 8.62, 8.51
  - [ ] **RisingAnger**: SPELL_AURA_APPLIED pull+25 ? cd=17.5 ?
    - pull:25.13
    - cd 17.15 |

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

  - [ ] **Breath**: SPELL_CAST_SUCCESS phase3+14.5 ? cd ? Frothing Rage + ?
    -phase3+14.65
  - [ ] **Crash**: UNIT_SPELLCAST_START phase3+31.7 ?
    - phase3+31.72 ?