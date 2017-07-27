The FTP.Client provides an FTP client. Its public methods correspond to common FTP verbs. It is subclassed from [[FTP.Connection]].

When an FTP control connection is established, the client waits for the server to
initiate the FTP handshake. Once the handshake is completed, the '''Connected''' event is
raised and commands may be sent to the server.

You may queue up as many FTP commands as are needed, they will be executed one-at-a-time. The next command is not sent until a response from the server is received for the current command. 

FTP Protocol logic is located in the `FTP.Client.ParseResponse` method.

## Methods
* [`Close`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.Close)
* [`Connect`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.Connect)
* [`DoVerb`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.DoVerb)
* [`ParseResponse`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.ParseResponse)
* [`VerbDispatchHandler`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.VerbDispatchHandler)

## FTP command methods
These methods each correspond to an FTP command, or sequence of commands, to be sent to the server. All operations (except `ABOR`) are asynchronous and executed one-at-a-time in the order they are invoked.

* [`ABOR`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.ABOR)
* [`APPE`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.APPE)
* [`CDUP`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.CDUP)
* [`CWD`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.CWD)
* [`DELE`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.DELE)
* [`FEAT`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.FEAT)
* [`List`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.List)
* [`MDTM`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.MDTM)
* [`MKD`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.MKD)
* [`NLST`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.NLST)
* [`NOOP`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.NOOP)
* [`PASV`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.PASV)
* [`PORT`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.PORT)
* [`PWD`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.PWD)
* [`QUIT`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.QUIT)
* [`Rename`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.Rename)
* [`REST`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.REST)
* [`RETR`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.RETR)
* [`RMD`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.RMD)
* [`SIZE`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.SIZE)
* [`STAT`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.STAT)
* [`STOR`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.STOR)
* [`SYST`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.SYST)
* [`TYPE`](https://github.com/charonn0/RB-FTP/wiki/FTP.Client.TYPE)