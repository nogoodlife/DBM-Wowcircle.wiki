## Northrend Beasts

- **timerNextBoss** 182
  - 25hc Gormok +182.79|182.74=Dreadscale +0.40|0.39=Acidmaw

## Stage One: Gormok the Impaler

- **timerCombatStart** CHAT_MSG_MONSTER_YELL CombatStart 51.2
- **timerEngage** timerCombatStart+11.4
  - [ ] set timer alongside with timerCombatStart ?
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
- [ ] add green(5)/pink(3) colors for acidmaw/dreadscale abilities by default
- red ? for sweep and slimepool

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
      - Emerge+15.9 ??? cd = 21 ???
      - need real transcriptor logs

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
    - 25hc Stage3: 24.07, Massive Crash start/5.70, Staggered/11.38, 19.50/30.88/36.59
- [ ] **timerNextCrash**: UNIT_SPELLCAST_START GetSpellInfo(66683) Могучее сокрушение
  - phase3+30 ? cd=54.1 ?
    - 25hc Stage3:29.77, Massive Crash start/0.00, Staggered/11.38, 42.75/54.13
  - warning attached to CHAT_MSG_RAID_BOSS_EMOTE L.Charge
    - and there is no such event sometimes... CIRCLE WTF???
    - maybe check UnitName("boss1target") on SPELL_AURA_REMOVED 67662 stun removal?
      - not really, cuz it can be removed by trinkets, bubble, death, etc ?
      - [ ] add sync ? like bpc valaran empowered flame
- [ ] add **FerociousButt** timer for SPELL_CAST_SUCCESS 66770 67654 67655 67656 ?
  - 25hc Stage3:17.77, Massive Crash start/12.00, Staggered/11.38, 17.91/29.29/41.29

## Jaraxxus

- **timerNetherPowerCD** SPELL_CAST_SUCCESS 67009
  - pull+15, cd = 42 ?
  - [ ] pull+v15-18, cd=v42.0-46.2, add NewNextTimer timerprototype, varnext timer/options localization, etc
  - or do i care about that stuff ? just make it VarCD timer ?
  - [ ] find real SPELL_CAST_SUCCESS spellids
    - [ ] 10nm
    - [ ] 10hc
    - [ ] 25nm
    - 25hc 67009 pull:15.04, 45.50, 42.02, 44.06
    - 25hc 67009 pull:18.04, 46.15, 42.03, 43.40, 42.04, 42.01
- **timerFlameCD** SPELL_CAST_SUCCESS 66197, 68123, 68124, 68125
  - need more logs from actual raids
  - 25hc pull:33.19, 34.31
  - SPELL_AURA_APPLIED
    - 66197, 68123, 68124, 68125 - 2s trigger debuff
    - 66199, 68126, 68127, 68128 - debuff that spawns actual flame aoe
- **timerFleshCD** SPELL_CAST_SUCCESS 67051, 67050, 67049, 66237
  - pull+24 ? cd=30 ?
    - 25hc pull:28.60, 22.21, 26.79
    - 25hc pull:24.43, 29.92
- [x] **timerPortalCD** SPELL_CAST_SUCCESS 66269, 67898, 67899, 67900
  - pull+20, cd=120
    - 25hc pull:20.30
    - 25hc pull:21.29, 120.07, 120.10
- [x] **timerVolcanoCD** SPELL_CAST_SUCCESS 67901, 67902, 67903, 66258
  - pull+79.9, cd=120
    - 25hc pull:79.91
    - 25hc pull:79.94, 120.00, 120.01
- [ ] **timerFelLightning** SPELL_CAST_SUCCESS 66528, 67029, 67030, 67031
  - pull+v10-14 ? cd=v12-17.1 ?
  - add 67888 ?
  - wtf with this timer?
    - 25hc pull:10.12, 14.16, 14.25, 17.09, 14.82, 14.11
    - 25hc pull:13.57, 15.13, 14.39, 16.13, 15.93, 11.98

## Champions

- bruh... no.

## Twins

- timerSpecial 45 ?

## Anub'arak

- **timerSubmerge**
- **timerEmerge**
- **timerAdds**
- **timerShadowStrike**
- **timerFreezingSlash**
- **timerPCold**
