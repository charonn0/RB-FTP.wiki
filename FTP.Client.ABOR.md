# [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Client](https://github.com/charonn0/RB-FTP/wiki/FTP.Client).ABOR

## Method Signature
```vbnet
 Sub ABOR()
```

## Notes
Tells the server to abort the current operation immediately. This command is sent without going through the queue and without regard to the current operation or state. 

You should call the `Close` method immediately after (or in lieu of) this method as the session will no longer be in a valid state. This method simply notifies the server of the abort command; the server may or may not honor it, and may or may not attempt to continue the session. Thus it is wisest to always `Close` the session completely and re-connect if necessary.