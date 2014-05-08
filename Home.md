This project implements both sides of an FTP connection, client and server, for REALstudio/Xojo applications.

Since FTP as a specification has so many disjoint implementations, the FileZilla implementation is used as the reference implementation of this project. A feature of this project is declared to be in working order if it works when connected to a FileZilla server or client (as the case may be).

* [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Connection](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection)This class implements a basic FTP connection. 
* [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Client](https://github.com/charonn0/RB-FTP/wiki/FTP.Client) Subclasses FTP.Connection, implements an FTP client socket.
* [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Server](https://github.com/charonn0/RB-FTP/wiki/FTP.Server) Subclasses FTP.Connection, implements an FTP server socket. The FTP.Server works well when combined with a ServerSocket.
