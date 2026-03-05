Naxxramas 25 HC : https://forum.wowcircle.com/showthread.php?t=845634

# ArachnidQuarter

## Anub'Rekhan

- **Locust**: SPELL_CAST_START 28785 54021
  - [x] 25HC: pull+70, cd=52, duration=23(3s cast +20s)
  - check timers in 10/25nm, 10HC

- **Impale**: SPELL_CAST_SUCCESS 28783, 56090
  - 25HC: pull+ ? locustFade+ ? cd ?
    - pull+17.27
    - cd 15.02 18.11 11.36 14.88 18.51
    - locustFade+12.12
  - check timers in 10/25nm, 10HC

## Faerlina

  - **Enrage**:

  - **PoisonVolley**: SPELL_CAST_SUCCESS 28796, 54098
    - 25HC: pull+12.6 ? cd=12.7
      - pull+ ?
      - cd 12.73, 12.74
    - only when boss doesn't have 28732, 54097 debuff

## Maexxna
  
  - [ ] add dispel poison NewSpecialWarningDispel ? for SPELL_AURA_APPLIED 28776
    - cd ~ v10-20 so no point in adding this timer

  - **WebSpray**: SPELL_CAST_SUCCESS 29484, 54125
    - [x] 25HC: pull+39.8, cd=30
      - pull+39.86
      - cd 30.15, 30.13, 30.05

  - **WebWrap**: SPELL_AURA_APPLIED 28622
    - 25HC: 
      - pull+21.45
      - cd 39.31 40.42 39.97

  - [x] **Spider**: shedule pull+30, cd=40

# ConstructQuarter

## Patchwerk
  - 25HC:
    - [x] add warnFrenzySoon announce at 11%
    - [] add specWarnFrenzy at SPELL_AURA_APPLIED 28131 ? + defensive sound alert

## Gluth

## Grobbulus

## Thaddius

# MilitaryQuarter

  - Gothik

  - Razuvious

  - Horsemen

# PlagueQuarter

  - Heigan

  - Loatheb

  - Noth

# FrostwyrmLair

  - Sapphiron

## Kel'Thuzad

- **timerManaBomb** SPELL_CAST_SUCCESS 27819
  - cd=v25-31.26 ?
    - 25hc pull:258.19/[Stage 1/0.00, Stage 2/213.04] 45.15/258.19, 31.55, Stage 3/17.24, 17.25/34.50, 32.47, 26.91


- **timerFrostBlast** SPELL_CAST_SUCCESS 27808
  - cd=v35.5-42.67 ?

- **timerFissureCD** SPELL_CAST_SUCCESS 27810
  - missing SPELL_CAST_SUCCESS 27810
  - only SPELL_SUMMON 27810 exists
    - cd=v14.2-17.0 ?
    - 25hc pull:254.03/[Stage 1/0.00, Stage 2/213.04] 40.99/254.03, 0.00, 0.00, 16.34, 0.00, 0.00, 16.33, 0.00, 0.00, 16.22, 0.00, 0.00, Stage 3/4.07, 10.67/14.74, 0.00, 0.00, 15.00, 0.00, 0.00, 16.94, 0.00, 0.00, 16.55, 0.00, 0.00, 14.21, 0.00, 0.00

- timerMCCD SPELL_CAST_SUCCESS 28410
  - 