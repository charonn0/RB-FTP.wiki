# [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Client](https://github.com/charonn0/RB-FTP/wiki/FTP.Client).List

## Method Signature
```vbnet
 Sub List(TargetDirectory As String = "")
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|TargetDirectory|String|Optional. If not specified then the current working directory is used.|

## Notes
Retrieves a directory listing for the specified directory or the CWD if no directory is specified.