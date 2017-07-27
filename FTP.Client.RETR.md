# [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Client](https://github.com/charonn0/RB-FTP/wiki/FTP.Client).RETR

## Method Signature
```vbnet
 Sub RETR(RemoteFileName As String, SaveTo As FolderItem, Mode As Integer = 1)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|RemoteFileName|String|The remote file name.|
|SaveTo|FolderItem|The local file.|
|Mode|Integer|Optional. If specified, the FTP transfer mode to use.|

## Notes
Retrieves the specified remote file and stores it in the specified local FolderItem. `Mode` is the transfer mode; See the constants of the FTP.Connection class for Modes.