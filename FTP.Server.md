##Class declaration
```vbnet
   Class FTP.Server
   Inherits FTP.Connection
```
##Notes
The FTP.Server class provides a FTP server session. It is subclassed from [[FTP.Connection]]. 

When an FTP control connection is established, the the server transmits the FTP handshake and customizable welcome message. Once the handshake is completed, the `Connected` event is raised and commands may be sent by the client.

FTP Protocol logic is located in the `FTP.Server.ParseVerb` method.

## Class Methods
* [`Close`](https://github.com/charonn0/RB-FTP/wiki/FTP.Server.Close)
* [`DoResponse`](https://github.com/charonn0/RB-FTP/wiki/FTP.Server.DoResponse)
* [`FileListing`](https://github.com/charonn0/RB-FTP/wiki/FTP.Server.FileListing)
* [`FindFile`](https://github.com/charonn0/RB-FTP/wiki/FTP.Server.FindFile)
* [`Listen`](https://github.com/charonn0/RB-FTP/wiki/FTP.Server.Listen)

## Class Properties
* [`AllowWrite`](https://github.com/charonn0/RB-FTP/wiki/FTP.Server.AllowWrite)
* [`Banner`](https://github.com/charonn0/RB-FTP/wiki/FTP.Server.Banner)
* [`RootDirectory`](https://github.com/charonn0/RB-FTP/wiki/FTP.Server.RootDirectory)
* [`TimeOutPeriod`](https://github.com/charonn0/RB-FTP/wiki/FTP.Server.TimeOutPeriod)
* [`UTFMode`](https://github.com/charonn0/RB-FTP/wiki/FTP.Server.UTFMode)
* [`WorkingDirectory`](https://github.com/charonn0/RB-FTP/wiki/FTP.Server.WorkingDirectory)