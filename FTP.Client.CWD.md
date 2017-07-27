# [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Client](https://github.com/charonn0/RB-FTP/wiki/FTP.Client).CWD

## Method Signature
```vbnet
 Sub CWD(NewDirectory As String)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|NewDirectory|String|The new remote directory.|

## Notes
Changes the remote directory to the specified directory name. On success, updates the [`WorkingDirectory`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.WorkingDirectory) property.