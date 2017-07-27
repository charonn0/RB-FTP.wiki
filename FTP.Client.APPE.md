# [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Client](https://github.com/charonn0/RB-FTP/wiki/FTP.Client).APPE

## Method Signature
```vbnet
 Sub APPE(RemoteFileName As String, LocalFile As FolderItem, Mode As Integer = 1, StartOffset As Integer = 0)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|RemoteFileName|String|The name of the remote file.|
|LocalFile|FolderItem|The local file.|
|Mode|Integer|Optional. If specified, the FTP transfer mode to use.|
|StartOffset|Integer|Optional. If specified, the position at which to begin appending.|

## Notes
Like [STOR](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.STOR), but appending the data at the current file pointer.