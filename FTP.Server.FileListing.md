# [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Server](https://github.com/charonn0/RB-FTP/wiki/FTP.Server).FileListing

## Method Signature
```vbnet
 Protected Function FileListing(Directory As FolderItem, NamesOnly As Boolean = False) As String
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Directory|FolderItem|The directory to list.|
|NamesOnly|Boolean|Optional. Whether or not to list only file names.|

## Notes
Returns an FTP-style directory listing for the specified directory.