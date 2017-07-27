# [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Client](https://github.com/charonn0/RB-FTP/wiki/FTP.Client).CHMOD

## Method Signature
```vbnet
 Sub CHMOD(RemoteFileName As String, NewPerms As String)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|RemoteFileName|String|The name of the remote file.|
|NewPerms|String|The new permissions of the file.|

## Notes
`NewPerms` is passed verbatim to the server. Typically, but not necessarily, these are UNIX-style permissions.
