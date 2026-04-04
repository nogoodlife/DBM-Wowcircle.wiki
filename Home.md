hi

#### NewTimer
(1timer, 2spellId/timerText?, 3spellId/icon?, 4optionDefault?, 5optionName, 6colorType, 7texture, 8inlineIcon, 9keep, 10countdownVoice?, 11countdownMax, ...)  
- colorType: 0?, 1=Add(blue), 2=AOE(red), 3=Target(pink), 4=Interrupt, 5=Role(green), 6=Phase, 7=Important(yellow) ?

NewTimer  
NewNextTimer | Отсчёт времени до следующего $spell:%s (%ss)  
NewCDTimer  
NewVarTimer  
NewCDCountTimer | Отсчёт времени (со счётчиком) до восстановления $spell:%s (%ss)
NewVarCountTimer | Отсчёт времени (с количеством и разбросом) до восстановления $spell:%s (%ss)  
NewBuffActiveTimer | Отсчет времени действия spellname (Xs)  
NewCastTimer | Отсчет времени применения заклинания spellname (Xs)  

- mod:NewCDCountTimer("d20", 72143, nil, "Tank|RemoveEnrage", nil, 5, nil, DBM_COMMON_L.ENRAGE_ICON) -- "d" = "allowDouble". dv = "dv30.5-40"
- mod:NewVarCountTimer("v47.5-49.5", 69037, nil, nil, nil, 1, 71844, DBM_COMMON_L.DAMAGE_ICON, true, 2, 3)
  
### newAnnounce
{spellId, color, icon, optionDefault, optionName, castTime, preWarnTime, soundOption, noFilter}  
NewSpellAnnounce | Предупреждение для spellname  
NewCastAnnounce | Предупреждать о применении заклинания spellname

#### newSpecialWarning
NewSpecialWarningCount  
NewSpecialWarningYou    
NewSpecialWarningClose  
NewSpecialWarningSpell  
NewSpecialWarningSoon | Спецпредупреждение, что скоро spellname  
NewSpecialWarningMoveAway | Спецпредупреждение "отдегите от остальных" для spellname  
NewSpecialWarningRun | Спецпредупреждение "убегайте" для spellname  
NewSpecialWarningPreWarn | Спецпредупреждение за 5 сек. до spellname  

#### ScanForMobs
(1scanId, 2iconSetMethod, 3mobIcon, 4maxIcon, 5scanTable, 6scanningTime, 7optionName, 8allowFriendly, 9skipMarked, 10allAllowed, 11wipeGUID)
- self:ScanForMobs(38454, 2, self.vb.kineticIcon, 5, nil, 12, "SetIconOnKineticBomb", false, nil, true)

### 
IsMeleeDps  
IsMelee  
IsRanged  
IsSpellCaster  
IsMagicDispeller  
IsTank  
IsDps
IsHealer
