This class provides both the control and data connections for a given FTP session. [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Client](https://github.com/charonn0/RB-FTP/wiki/FTP.Client) and [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Server](https://github.com/charonn0/RB-FTP/wiki/FTP.Server) are subclassed from FTP.Connection. 

FTP.Connection should only know about the connections themselves without needing to know whether it's a 
client or server flavor. Other non-socket data which is used in both clients and servers are also dealt with in FTP.Connection.

This class is not intended to be used except as the superclass of another TCPSocket 
that handles protocol layer stuff via the DataAvailable event and `Write`, `TransmitData`, `Read`, and `GetData` methods.

## Class Methods
* `[Close()](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection.Close)`
* `Connect()` Connects the control connection to the remote server. FTP.Client only (See `Listen` for FTP.Server.)

* `CreateDataSocket(PASVParams As String = "")` Creates a new TCPSocket and assigns it to FTPSocket.DataSocket. PASVParams can be the IP and port to connect to, in FTP notation i.e. (IP1,IP2,IP3,IP4,Port1,Port2).

* `CreateDataStream(BackingFile As FolderItem)` Opens the BackingFile as a BinaryStream and assigns it to FTPSocket.DataStream.

* `CreateDataStream(Buffer As MemoryBlock)` Opens the Buffer as a BinaryStream and assigns it to FTPSocket.DataStream.

* `DataAvailableHandler(Sender As TCPSocket)` Handles the FTPSocket.DataSocket.DataAvailable event.

* `Destructor()` Class destructor.

* `ErrorHandler(Sender As TCPSocket)` Handles errors for both the data and control connections.

* `FTPLog(LogLine As String)` Raises the FTPLog event.

* `Listen()` Listens for connections to the control connection. FTP.Server only (See FTPSocket.Connect for FTP.Client.)

* `Read() As String` Reads the entire contents of the control connection's buffer.

* `GetData() As String` Reads the entire contents of the data connection's buffer.

* `SendCompleteHandler(Sender As TCPSocket, UserAborted As Boolean)` Handles the FTPSocket.DataSocket.SendComplete event.

* `SendProgressHandler(Sender As TCPSocket, BytesSent As Integer, BytesLeft As Integer)` As Boolean
Handles the FTPSocket.DataSocket.SendProgress event.

* `Write(Command As String)* ` Writes the Command to the control connection.

* `TransmitData(Data As String)` Writes the Data to the data connection, if in ASCII or EBCDIC mode, **converts **the data to the specified encoding.

## Class Properties
* `Anonymous` Boolean.
For [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Client](https://github.com/charonn0/RB-FTP/wiki/FTP.Client), this property controls whether the client logs in as anonymous or with an account. 
For [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Server](https://github.com/charonn0/RB-FTP/wiki/FTP.Server), this property controls whether the server accepts anonymous logins.

* `DataReadBuffer` String.
This property accumulates data sent over the data connection. 

* `DataSocket` TCPSocket.
This property represents the transient data connection of the FTP session. Call CreateDataSocket to create a new data socket.

* `LoginOK` Boolean.
Set to True once the [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Client](https://github.com/charonn0/RB-FTP/wiki/FTP.Client) is logged in to a remote server or when the [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Server](https://github.com/charonn0/RB-FTP/wiki/FTP.Server) authenticates a remote user.

* `Passive` Boolean.
For both [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Client](https://github.com/charonn0/RB-FTP/wiki/FTP.Client) and [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Server](https://github.com/charonn0/RB-FTP/wiki/FTP.Server), determines whether new data connections are initiated using the `PASV` command (True) or the PORT command (false).

* `Password` String.
For FTP.Client, the password to be sent to the remote server. For FTP.Server, this property represents the password sent by the remote client.

* `PASVAddress` String.
Returns the IP and port of the DataSocket in FTP notation i.e. (IP1,IP2,IP3,IP4,Port1,Port2). Works also for PORT addresses.

* `ServerFeatures()` String array.
Stores a string array representing the featureset of the server. For FTP.Client the server is the remote server; for FTP.Server the server is the * [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Server](https://github.com/charonn0/RB-FTP/wiki/FTP.Server) itself.

* `ServerType` String.
Stores a string representing the type of the server (i.e. the output of the SYST command.) For FTP.Client the server is the remote server; for FTP.Server the server is the [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Server](https://github.com/charonn0/RB-FTP/wiki/FTP.Server) itself.

* `TransferInProgress` Boolean.
This property is True if the DataSocket is open and being written to.

* `Username` String.
For FTP.Client, the username to be sent to the remote server. For FTP.Server, this property represents the username sent by the remote client.