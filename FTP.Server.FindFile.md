# [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Server](https://github.com/charonn0/RB-FTP/wiki/FTP.Server).FindFile

## Method Signature
```vbnet
 Protected Function FindFile(Name As String, AllowNonExistant As Boolean = False) As FolderItem
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Name|String|The name or path of the file or directory to locate.|
|AllowNonexistant|Boolean|Optional. Whether or not to return files that don't exist.|

## Return value
The located FolderItem, or Nil if not found/doesn't exist.

## Notes
Locates the local file specified by `Name`, which may be a name or a relative or absolute path. Paths are relative to the server's [RootDirectory](https://github.com/charonn0/RB-FTP/wiki/FTP.Server.RootDirectory) if they begin with a slash (/) and relative to the [WorkingDirectory](https://github.com/charonn0/RB-FTP/wiki/FTP.Server.WorkingDirectory) if not.