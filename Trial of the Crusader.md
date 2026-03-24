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
  - pull v15-30, cd v15-30
    - 25hc pull:17.56, cd = 29.18, 19, 23.83
    - 25hc pull:24.95, cd = 15.37, 15.33, 17.9
    - 25hc pull:29.40, cd = 19.87, 16.69, 23.41

## Stage Two: Acidmaw (left) & Dreadscale (right)

### Acidmaw 35144
  - **Submerge** sheduled
    - no events at all
    - 25hc Emerge +42.0-42.95
  - **Emerge**: UNIT_SPELLCAST_SUCCEEDED GetSpellInfo(66947)
    - INSTANCE_ENCOUNTER_ENGAGE_UNIT Acidmaw=nil +8.10-8.12
  - Stationary mode (AcidmawMobile = false)
    - **timerSweepCD** SPELL_CAST_START 66794, 67644, 67645, 67646
      - Emerge + 13.4 | 13.43 | 13.41
      - cd = 16.46 ? 16.03 16.01
    - [ ] **timerParalyticSprayCD** SPELL_CAST_START 66901, 67615, 67616, 67617
      - Emerge1 +5.58 | 5.59, cd = 10.87, 6.71, 10.86, 6.70 | 10.85, 6.69, 10.89, 6.67
      - Emerge3 +14.94 | 14.91, cd = 17.18 | 17.13
      - Emerge5 +14.91, cd = 17.14
      - WTFF?? need real logs
  - AcidmawMobile = true
    - [x] **timerParalyticBiteCD** SPELL_CAST_SUCCESS 66824, 67612, 67613, 67614
      - Emerge2 +11.97, cd = 15.01
      - Emerge4 +11.97, cd = 15.03
    - [x] **timerSlimePoolCD** SPELL_CAST_SUCCESS 67641, 66883, 67642, 67643
      - Emerge2 +9.02, cd = 12.08, 12.06
      - Emerge4 +9.05, cd = 12.06, 12.08
    - [ ] **timerAcidicSpewCD** SPELL_CAST_START 66818
      - need real logs

### Dreadscale 34799
  - **Submerge** sheduled
    - no events at all
    - 25hc INSTANCE_ENCOUNTER_ENGAGE_UNIT=Dreadscale +44.49, Emerge +42.1-42.6
  - **Emerge**: UNIT_SPELLCAST_SUCCEEDED GetSpellInfo(66947)
    - INSTANCE_ENCOUNTER_ENGAGE_UNIT=nil +8.09-8.13
  - start DreadscaleMobile = true
    - [x] **timerSlimePoolCD** SPELL_CAST_SUCCESS 67641, 66883, 67642, 67643
      - stage2 + 13.40, cd = 12.09, 12.08
      - emerge + 9.04, cd = 12.50, 12.10
      - emerge + 9.03, cd = 12.55, 12.08
    - **timerMoltenSpewCD** SPELL_CAST_START 66821
      - Stage2: 9.44, cd= 21.03
      - Emerge +17.99, cd = 21.02
      - Emerge +18.04, cd = 21.00
    - **timerBurningBiteCD** SPELL_CAST_SUCCESS 66879, 67624, 67625, 67626
      - Stage2: 14.41, cd= 15.05
      - Emerge + 12.01, cd = 15.02
      - Emerge + 11.97, cd = 14.99
  - DreadscaleMobile = false
    - **timerBurningSprayCD** SPELL_CAST_START 66902, 67627, 67628, 67629
      - Emerge +14.92, cd = 17.14
      - Emerge +14.92, cd = 17.16
    - **timerSweepCD** SPELL_CAST_START 66794, 67644, 67645, 67646
      - Emerge +13.39, cd = 16.02
      - Emerge +13.39, cd = 16.05

## Stage Three: Icehowl

- [ ] **timerBreathCD**: SPELL_CAST_SUCCESS 66689, 67650, 67651, 67652
  - phase3+14.5 ? cd ? Frothing Rage + ?

- [ ] **timerNextCrash**: UNIT_SPELLCAST_START GetSpellInfo(66683)
  - phase3+31.7, cd ?

- [ ] add **FerociousButt** timer for SPELL_CAST_SUCCESS 66770 67654 67655 67656 ?