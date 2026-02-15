| Value Name | toml Type | Unreal Type | Extra Info |
| ---------- | --------- | ----------- | ---------- |
| Thumbnail | string | TSoftObjectPtr\<UTexture2D\> | TSoftObjectPtr paths are in engine reference paths. <br> so instead of starting with `/CodeVein2/Content/` it's `/Game/` and the file name doubled like `[filename].[filename]`. <br>so your final path should look like `/Game/[path]/[filename].[filename]` |
| Mesh | string | TSoftObjectPtr\<USkeletalMesh\> | TSoftObjectPtr paths are in engine reference paths. <br> so instead of starting with `/CodeVein2/Content/` it's `/Game/` and the file name doubled like `[filename].[filename]`. <br>so your final path should look like `/Game/[path]/[filename].[filename]` |
| FlagCondition | string | FStoryFlagEvaluationFormula | This struct is just a string and controls what condition the entry will show |
| Color | Array Array | TArray\<FCharacterCustomizeDataTableClothColor\> | Static 7 entries |
| CustomizableColorNumber | int | int32 | The Color Array ALWAYS has 7 entries, this value controls how many are editable |
| PartVisibilityInfoArray | Array Array | TArray\<FCharacterCustomizeDataTableClothPartVisibility\> | |
| RightVolumeType | string | ECharacterCustomizeBootsHeightType | |
| LeftVolumeType | string | ECharacterCustomizeBootsHeightType | |
| bHasBoots | bool | bool | Used for outfits that have boots built into them |
| HairAffectType | string | ECharacterCustomizeClothHairAffectType |
| bAffectNail | bool | bool | Hides character nails when equip |
| bAffectPedicure | bool | bool | Hides character toenails when equip |
| DefaultMaskRowName | string | FName | DT_Mask_Female/DT_Mask_Male Entry Name to equip with the outfit |
| DefaultGlovesRowName| string | FName | DT_Gloves_Female/DT_Gloves_Male Entry Name to equip with the outfit |
| DefaultBootsRowName| string | FName | DT_Boots_Female/DT_Boots_Male Entry Name to equip with the outfit |
| DefaultOuterRowName| string | FName | DT_Outer_Female/DT_Outer_Male Entry Name to equip with the outfit |