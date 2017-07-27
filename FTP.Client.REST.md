# [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Client](https://github.com/charonn0/RB-FTP/wiki/FTP.Client).REST

## Method Signature
```vbnet
 Sub REST(StartPosition As Integer = 0)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|StartPosition|Integer|The new position of the file pointer.|

## Notes
Reset the remote file's file pointer to the specified StartPosition. Used in conjunction with [APPE](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.APPE).