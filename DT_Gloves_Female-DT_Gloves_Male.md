| Value Name | toml Type | Unreal Type | Extra Info |
| ---------- | --------- | ----------- | ---------- |
| Thumbnail | string | TSoftObjectPtr\<UTexture2D\> | TSoftObjectPtr paths are in engine reference paths. <br> so instead of starting with `/CodeVein2/Content/` it's `/Game/` and the file name doubled like `[filename].[filename]`. <br>so your final path should look like `/Game/[path]/[filename].[filename]` |
| Mesh | string | TSoftObjectPtr\<USkeletalMesh\> | TSoftObjectPtr paths are in engine reference paths. <br> so instead of starting with `/CodeVein2/Content/` it's `/Game/` and the file name doubled like `[filename].[filename]`. <br>so your final path should look like `/Game/[path]/[filename].[filename]` |
| FlagCondition | string | FStoryFlagEvaluationFormula | This struct is just a string and controls what condition the entry will show |
| Color | Array Array | TArray\<FCharacterCustomizeDataTableClothColor\> | Static 3 entries |
| CustomizableColorNumber | int | int32 | The Color Array ALWAYS has 3 entries, this value controls how many are editable |
| bAffectNail | bool | bool | Hides character nails when equip |
| LeftFingerExposureMap | | TMap\<ECharacterCustomizeFinger, bool\>  | ${\color{red}WARNING}$ TMap creation currently not supported, use an empty array for now `[]` |
| RightFingerExposureMap | | TMap\<ECharacterCustomizeFinger, bool\>  | ${\color{red}WARNING}$ TMap creation currently not supported, use an empty array for now `[]` |

