| Value Name | toml Type | Unreal Type | Extra Info |
| ---------- | --------- | ----------- | ---------- |
| Thumbnail | string | TSoftObjectPtr\<UTexture2D\> | TSoftObjectPtr paths are in engine reference paths. <br> so instead of starting with `/CodeVein2/Content/` it's `/Game/` and the file name doubled like `[filename].[filename]`. <br>so your final path should look like `/Game/[path]/[filename].[filename]` |
| Mesh | string | TSoftObjectPtr\<USkeletalMesh\> | TSoftObjectPtr paths are in engine reference paths. <br> so instead of starting with `/CodeVein2/Content/` it's `/Game/` and the file name doubled like `[filename].[filename]`. <br>so your final path should look like `/Game/[path]/[filename].[filename]` |
| AnimClass | string | TSubclassOf\<UAnimInstance\> | Currently Null |
| ShadowMesh| string | TSoftObjectPtr\<USkeletalMesh\> | TSoftObjectPtr paths are in engine reference paths. <br> so instead of starting with `/CodeVein2/Content/` it's `/Game/` and the file name doubled like `[filename].[filename]`. <br>so your final path should look like `/Game/[path]/[filename].[filename]` |
| ShadowMaterial| string | TSoftObjectPtr\<UMaterialInterface\> | TSoftObjectPtr paths are in engine reference paths. <br> so instead of starting with `/CodeVein2/Content/` it's `/Game/` and the file name doubled like `[filename].[filename]`. <br>so your final path should look like `/Game/[path]/[filename].[filename]` |
| bIsLengthChangeAvailable | bool | bool | |
| bIsCurlAvailable | bool | bool | |