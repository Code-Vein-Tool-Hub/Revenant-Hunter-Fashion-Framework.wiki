| Value Name | toml Type | Unreal Type | Extra Info |
| ---------- | --------- | ----------- | ---------- |
| Thumbnail | string | TSoftObjectPtr\<UTexture2D\> | TSoftObjectPtr paths are in engine reference paths. <br> so instead of starting with `/CodeVein2/Content/` it's `/Game/` and the file name doubled like `[filename].[filename]`. <br>so your final path should look like `/Game/[path]/[filename].[filename]` |
| Mesh | string | TSoftObjectPtr\<USkeletalMesh\> | TSoftObjectPtr paths are in engine reference paths. <br> so instead of starting with `/CodeVein2/Content/` it's `/Game/` and the file name doubled like `[filename].[filename]`. <br>so your final path should look like `/Game/[path]/[filename].[filename]` |
| AnimClass | string | TSubclassOf\<UAnimInstance\> | Currently Null |
| AttachRowName | string | FName | DT_AccessoryAttachToList Entry Name on where to equip the accessory |
| RootTransform | array | FEulerAngleTransform | |
| OrientTransform| array | FEulerAngleTransform | |
| MeshTransform | array | FEulerAngleTransform | |
| bTransformable | bool | bool | |
| bScaleNegate| bool | bool | |
| MaxColor | string | ECharacterCustomizeAccessoryColorSlot | ENum for max colour because ???, probably legacy data from CV1 |
| MaxColorNum | int | int32 | The Color Array ALWAYS has 3 entries, this value controls how many are editable |
| Color | Array Array | TArray\<FCharacterCustomizeDataTableAccessoryColor\> | Static 3 entries |
| Cost | int | int32 | |
| FlagCondition | string | FStoryFlagEvaluationFormula | This struct is just a string and controls what condition the entry will show |
| bIsHat | bool | bool | used for hats |
| bSpaEnable | bool | bool | Keeps accessory equipped while in spa |
| bIsToSameAsHair | bool | bool | Color is controlled by hair color |
