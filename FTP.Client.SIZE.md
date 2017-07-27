# [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Client](https://github.com/charonn0/RB-FTP/wiki/FTP.Client).SIZE

## Method Signature
```vbnet
 Sub SIZE(RemoteFileName As String)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|RemoteFileName|String|The remote file to query.|

## Notes
Retrieves the size of the specified remote file, in bytes, and stores it in FTP.Connection.DataLength.