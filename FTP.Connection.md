##Class declaration
```vbnet
   Class FTP.Connection
```
##Notes
This class provides both the control and data connections for a given FTP session. [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Client](https://github.com/charonn0/RB-FTP/wiki/FTP.Client) and [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Server](https://github.com/charonn0/RB-FTP/wiki/FTP.Server) are subclassed from FTP.Connection. 

`FTP.Connection` should only know about the connections themselves without needing to know whether it's a 
client or server flavor. Other non-socket data which is used in both clients and servers are also dealt with in FTP.Connection.

This class is not intended to be used except as the superclass of another TCPSocket 
that handles protocol layer stuff via the `DataAvailable` event and `Write`, `TransmitData`, `Read`, and `GetData` methods.

## Class Methods
* [`Close`](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection.Close)
* [`Connect`](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection.Connect)
* [`CreateDataSocket`](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection.CreateDataSocket)
* [`CreateDataStream`](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection.CreateDataStream)
* [`Destructor`](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection.Destructor)
* [`FTPLog`](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection.FTPLog)
* [`Listen`](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection.Listen)
* [`Read`](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection.Read)
* [`GetData`](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection.GetData)
* [`Write`](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection.Write)
* [`TransmitData`](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection.TransmitData)

## Class Properties
* [`Anonymous`](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection.Anonymous) As `Boolean`
* [`LoginOK`](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection.LoginOK) As `Boolean`
* [`Passive`](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection.Passive) As `Boolean`
* [`Password`](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection.Password) As `String`
* [`PASVAddress`](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection.PASVAddress) As `String`
* [`Username`](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection.Username) As `String`