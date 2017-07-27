# [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Client](https://github.com/charonn0/RB-FTP/wiki/FTP.Client).NLST

## Method Signature
```vbnet
 Sub NLST(TargetDirectory As String = "")
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|TargetDirectory|String|Optional. If not specified then the current working directory is used.|

## Notes
Like [LIST](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.LIST), but for file names only.