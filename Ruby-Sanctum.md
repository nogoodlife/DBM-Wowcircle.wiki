## Baltharus

- [ ] **timerBladeTempest**: SPELL_AURA_APPLIED 75125
  - [x] pull+16.5, cd=dv24.0-29.0
    - 25hc pull:16.58, 25.57, 26.98, 25.57
    - 25hc pull:16.55, 25.58, 24.09, 25.58, 25.56, 28.92, 25.60
  - no boss2/boss3 frames on circle so no start timer for new boss copy ?
    - how we can find clones guids ? on name_plate_add_unit with awesome or what ?
  - added NewSpecialWarningSoon and NewCastAnnounce

## Saviana

- [ ] **Conflag**: pull+27.5, cd=50 ?
  - conflag UNIT_SPELLCAST_SUCCEEDED pull+28.54 28.62
  - beacon SPELL_AURA_APPLIED pull+27.47 27.58

- [X] **Breath**: SPELL_CAST_START pull+12, cd=25
  - pull+12.10 12.01
  - cd 24.37 (pause on airphase, resume on landing)

- [x] **FlightL** pull+23, cd=37

## Zarithrian

- [x] **Fear**: SPELL_CAST_START pull+14, cd=40
  - pull+13.98 13.95
  - cd 40.13 40.11

- [x] **Adds**: CHAT_MSG_MONSTER_YELL pull+16, cd=42
  - pull+15.98 15.96 
  - cd 42.09 42.08

## Halion

  - [ ] needs phase2 boss2target sync from inside tank for proper ShadowBreath/SoulConsumption timers on phase2 ?
  - [ ] needs phase3 boss1target sync from outside tank for proper FieryBreath/FieryCombustion timers on phase3 ?
    - [after they fix this issue](https://forum.wowcircle.com/showthread.php?t=1370513)

- [ ] **FieryBreath**: SPELL_CAST_START pull+10, phase3=5 ? cd=19
    - pull+10.06, 10.19
    - phase3 9.62, 17.01
      - probably phase3 timer v2-5 from boss1target not from phase3 announce
        - maybe pause on phase2 resume on boss1target on phase3 ? o_O
      - need outside tank logs, maybe add boss1target sync ?
    - cd 19.08, 19.07, 18.99, 19.06, 19.04, 19.08, 19.10, 19.08

- [ ] **FieryCombustion**: SPELL_CAST_SUCCESS pull+15 , phase3+22.5 ? cd=20
    - pull+14.97, 15.03
    - phase3+22.44 22.46
      - or timer not from stage3 but from boss1target ?
      - need outside tank logs, maybe add boss1target sync ?
        - wowcircle has no bossframes outside on phase3, soooo... xD
    - cd 20.08, 20.08, 20.05 20.00, 20.03, 20.07, 20.05, 20.11, 21.53

- [x] **Meteor**: CHAT_MSG_MONSTER_YELL pull+20, phase3+32, cd=40
    - pull+19.98 | 20.06
    - phase3+32.47 | 32.47
    - cd 40.08, 40.08, 40.00, 40.06, 40.08 40.05

- [ ] **ShadowBreath**: SPELL_CAST_START phase2+35 ? cd=19
    - phase2+41.50 | 42.70 | 34.86
      - phase2 timer not from stage2 but from boss2target ? 
        - then we need SendSync boss2 target from tank ?
      - need inside tank logs/vid
    - cd 19.08, 19.08, 19.02, 19.04, 19.11

- [ ] **SoulConsumption**: SPELL_CAST_SUCCESS phase2+30 ? cd=20
    - phase2+36.57 | 37.72 | 29.82
      - phase2 timer not from stage2 but from boss2target ? 
        - then we need SendSync boss2 target from tank ?
      - need inside tank logs/vid
    - cd 20.02, 20.10, 20.01, 20.09, 20.09

- [x] **TwilightCutterSpawn**: CHAT_MSG_MONSTER_YELL phase2+35, cd=20
    - phase3+29.98(yell)+5(cast)=34.98 | 30.09(yell)+5=35.09
    - duration 10s
    - between yells 30.08, 30.03 30.06 30.02