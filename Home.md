hi

#### NewTimer
NewTimer / NewCDTimer / NewCDCountTimer / NewNextTimer /  
NewVarTimer / NewVarCountTimer  

(1timer, 2spellId/timerText?, 3icon??, 4optionDefault, 5optionName, 6colorType, 7texture, 8inlineIcon, 9keep, 10countdown, 11countdownMax, ...)  

- mod:NewCDCountTimer("d20", 72143, nil, "Tank|RemoveEnrage", nil, 5, nil, DBM_COMMON_L.ENRAGE_ICON--[[, true]]) -- String timer starting with "d" means "allowDouble". Disabled "keep" arg since cast can be stun-skipped.
- mod:NewVarCountTimer("v47.5-49.5", 69037, nil, nil, nil, 1, 71844, DBM_COMMON_L.DAMAGE_ICON, true, 2, 3)
  

#### ScanForMobs
(1scanId, 2iconSetMethod, 3mobIcon, 4maxIcon, 5scanTable, 6scanningTime, 7optionName, 8allowFriendly, 9skipMarked, 10allAllowed, 11wipeGUID)
- self:ScanForMobs(38454, 2, self.vb.kineticIcon, 5, nil, 12, "SetIconOnKineticBomb", false, nil, true)

  
#### newSpecialWarning
NewSpecialWarningCount  
NewSpecialWarningYou  
NewSpecialWarningMoveAway  
NewSpecialWarningClose  
NewSpecialWarningSpell  
