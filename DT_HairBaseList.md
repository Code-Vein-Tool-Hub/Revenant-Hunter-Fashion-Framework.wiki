| Value Name | toml Type | Unreal Type | Extra Info |
| ---------- | --------- | ----------- | ---------- |
| Thumbnail | string | TSoftObjectPtr\<UTexture2D\> | TSoftObjectPtr paths are in engine reference paths. <br> so instead of starting with `/CodeVein2/Content/` it's `/Game/` and the file name doubled like `[filename].[filename]`. <br>so your final path should look like `/Game/[path]/[filename].[filename]` |
| BaseMesh | string | TSoftObjectPtr\<USkeletalMesh\> | TSoftObjectPtr paths are in engine reference paths. <br> so instead of starting with `/CodeVein2/Content/` it's `/Game/` and the file name doubled like `[filename].[filename]`. <br>so your final path should look like `/Game/[path]/[filename].[filename]` |
| BaseShadowMesh| string | TSoftObjectPtr\<USkeletalMesh\> | TSoftObjectPtr paths are in engine reference paths. <br> so instead of starting with `/CodeVein2/Content/` it's `/Game/` and the file name doubled like `[filename].[filename]`. <br>so your final path should look like `/Game/[path]/[filename].[filename]` |
| BaseShadowMaterial| string | TSoftObjectPtr\<UMaterialInterface\> | TSoftObjectPtr paths are in engine reference paths. <br> so instead of starting with `/CodeVein2/Content/` it's `/Game/` and the file name doubled like `[filename].[filename]`. <br>so your final path should look like `/Game/[path]/[filename].[filename]` |
| AvailableHairFrontList | string Array | TArray\<FName\> | the available hair parts lists seem to be data for mix and match part parts onto bases, similar to how nioh 2/rise of the ronin/nioh 3 handles hair, but ultimately got scrapped, tho the data is still filled in so it might be used for something |
| AvailableHairFrontSideList| string Array | TArray\<FName\> | |
| AvailableHairSideList| string Array | TArray\<FName\> | |
| AvailableHairTopList| string Array | TArray\<FName\> | |
| AvailableHairBackList| string Array | TArray\<FName\> | |
| AvailableHairOtherList| string Array | TArray\<FName\> | |
| bIsLengthChangeAvailable | bool | bool | |
| bIsCurlAvailable | bool | bool | |