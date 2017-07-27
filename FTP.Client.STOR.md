# [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Client](https://github.com/charonn0/RB-FTP/wiki/FTP.Client).STOR

## Method Signature
```vbnet
 Sub STOR(RemoteFileName As String, LocalFile As FolderItem, Mode As Integer = 1)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|RemoteFileName|String|The remote file name.|
|LocalFile|FolderItem|The local file.|
|Mode|Integer|Optional. If specified, the FTP transfer mode to use.|

## Notes
Uploads the specified `LocalFile` to the remote server using `RemoteFileName`. `Mode` is the transfer mode; See the constants of the FTP.Connection class for Modes.