# [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Server](https://github.com/charonn0/RB-FTP/wiki/FTP.Server).DoResponse

## Method Signature
```vbnet
 Protected Sub DoResponse(Code As Integer, Params As String = "")
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Code|Integer|The FTP response code.|
|Params|String|Optional. A human-readable message.|

## Notes
Sends the specified FTP status code and optional parameters. If no message is specified by `Params` then the default message for `Code` will be used.