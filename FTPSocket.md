This class provides both the control and data connections for a given FTP session.
[[FTPClientSocket]] and [[FTPServerSocket]] are subclassed from FTPSocket. 

FTPSocket should only know about the connections themselves without needing to know whether it's a 
client or server flavor. Other non-socket data which is used in both clients and 
servers are also dealt with in FTPSocket.

This class is not intended to be used except as the superclass of another TCPSocket 
that handles protocol layer stuff via the DataAvailable event and Write, WriteData,
Read, and ReadData methods.

### Properties
**Anonymous** As Boolean
  For [[FTPClientSocket]], this property controls whether the client logs in as anonymous or with an account. 
  For [[FTPServerSocket]], this property controls whether the server accepts anonymous logins.

Private **DataBuffer** As MemoryBlock
  This property backs the DataStream BinaryStream created by the CreateDataStream(MemoryBlock) function. 

Protected **DataFile** As FolderItem
  This property backs the DataStream BinaryStream created by the CreateDataStream(FolderItem) function. 

Protected **DataLength** As Int64
  This property represents the length, in bytes, of the DataBuffer or the DataFile properties, depending on which version of CreateDataStream was most recently called.

Protected **DataSocket** As TCPSocket
  This property represents the transient data connection of the FTP session. Call CreateDataSocket to create a new data socket.

Protected **DataStream** As BinaryStream
  Represents whatever data is being sent over the data connection, be it a file or MemoryBlock, and for both client and server versions. See: CreateDataStream(FolderItem) and CreateDataStream(MemoryBlock)

Protected **LoginOK** As Boolean
  Set to True once the [[FTPClientSocket]] is logged in to a remote server or when the [[FTPServerSocket]] authenticates a remote user.

**Passive** As Boolean
  For both [[FTPClientSockets|FTPClientSocket]] and [[FTPServerSockets|FTPServerSocket]], determines whether new data connections are initiated using the PASV command (True) or the PORT command (false).

**Password** As String
  For [[FTPClientSockets|FTPClientSocket]], the password to be sent to the remote server. For [[FTPServerSockets|FTPServerSocket]], this property represents the password sent by the remote client.

Protected **PASVAddress** As String
  Returns the IP and port of the DataSocket in FTP notation i.e. (IP1,IP2,IP3,IP4,Port1,Port2). Works also for PORT addresses.

Protected **ServerFeatures()** As String
  Stores a string array representing the featureset of the server. For [[FTPClientSockets|FTPClientSocket]] the server is the remote server; for [[FTPServerSockets|FTPServerSocket]] the server is the [[FTPServerSocket]] itself.

Protected **ServerType** As String
  Stores a string representing the type of the server (i.e. the output of the SYST command.) For [[FTPClientSockets|FTPClientSocket]] the server is the remote server; for [[FTPServerSockets|FTPServerSocket]] the server is the [[FTPServerSocket]] itself.

Protected **TransferInProgress** As Boolean
  This property is True if the DataSocket is open and being written to.

**Username** As String
    For [[FTPClientSockets|FTPClientSocket]], the username to be sent to the remote server. For [[FTPServerSockets|FTPServerSocket]], this property represents the username sent by the remote client.


### Methods
Protected Sub **Close()**
  Closes the socket.

Protected Sub **Connect()**
  Connects the control connection to the remote server. [[FTPClientSockets|FTPClientSocket]] only (See FTPSocket.Listen for [[FTPServerSockets|FTPServerSocket]].)

Private Sub **CreateDataSocket(PASVParams As String = "")**
  Creates a new TCPSocket and assigns it to FTPSocket.DataSocket. PASVParams can be the IP and port to connect to, in FTP notation i.e. (IP1,IP2,IP3,IP4,Port1,Port2).

Protected Sub **CreateDataStream(BackingFile As FolderItem)**
  Opens the BackingFile as a BinaryStream and assigns it to FTPSocket.DataStream.

Protected Sub **CreateDataStream(Buffer As MemoryBlock)**
  Opens the Buffer as a BinaryStream and assigns it to FTPSocket.DataStream.

Private Sub **DataAvailableHandler(Sender As TCPSocket)**
  Handles the FTPSocket.DataSocket.DataAvailable event.

Private Sub **Destructor()**
  Class destructor.

Private Sub **ErrorHandler(Sender As TCPSocket)**
  Handles errors for both the data and control connections.

Protected Sub **FTPLog(LogLine As String)**
  Raises the FTPLog event.

Protected Sub **Listen()**
  Listens for connections to the control connection. [[FTPServerSockets|FTPServerSocket]] only (See FTPSocket.Connect for [[FTPClientSockets|FTPClientSocket]].)
