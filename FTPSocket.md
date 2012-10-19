This class provides both the control and data connections for a given FTP session.
[[FTPClientSocket]] and FTPServerSocket are subclassed from FTPSocket. FTPSocket should 
only know about the connections themselves without needing to know whether it's a 
client or server flavor. Other non-socket data which is used in both clients and 
servers are also dealt with in FTPSocket.

This class is not intended to be used except as the superclass of another TCPSocket 
that handles protocol layer stuff via the DataAvailable event and Write, WriteData,
Read, and ReadData methods.

### Properties
WorkingDirectory
  Returns the current remote directory (see FTPClientSocket.PWD)

### Methods
**ABOR**()
  Abort the current operation.

**APPE**(RemoteFileName As String, LocalFile As FolderItem, Mode As Integer = 1)
  Like STOR, but appending the data at the current file pointer.

**CDUP**()
  Changes to the remote parent directory (same as CWD("..") )

**Close**()
  Closes the control connection.

**Connect**()
  Connects the FTPClientSocket to a remote server.

**CWD**()
  Sets FTPClient.CurrentDirectory to the current remote working directory.

**DELE**(RemoteFileName As String)
  Deletes the specified remote file.

Protected **DoVerb**(Verb As String, Params As String = "")
  Used by the Verb methods.

**FEAT**()
  Requests the server features list from the remote server.

Private **InsertVerb**(Verb As String, Params As String = "")
  Like DoVerb, but bypassing the PendingVerbs() list.

**List**(TargetDirectory As String = "")
  Retrieves a directory listing for the specified directory or the CWD if no directory is specified.

**MDTM**(RemoteFileName As String)
  Retrieves the modification time of the specified remote file.

**MKD**(NewDirectoryName As String)
  Create a new directory relative to the CWD.

**NLST**(TargetDirectory As String = "")
  Like LIST, but for file names only.

**NOOP**()
  No-operation. This verb does nothing but keep the connection alive.

Private **ParseResponse**(Data As String)
  This is the main logic of the FTP client, parsing responses from the server and queues appropriate commands.

**PASV**()
  Initiates a passive connection to the server, this is the most common way of using FTP these days. See also FTPSocket.Passive

**PORT**(PortNumber As Integer)
  Initiates an active connection to the server, this is an uncommon way of using FTP these days. See also FTPSocket.Passive, FTPClientSocket.PASV.

**PWD**()
  Retrieves the current remote working directory and stores it in FTPClientSocket.CurrentDirectory.

**QUIT**()
  Gracefully ends the connection to the remote server.

**Rename**(OriginalName As String, NewName As String)
  Renames the remote file called OriginalName to NewName.

**REST**(StartPosition As Int64 = 0)
  Reset the remote file's file pointer to the specified StartPosition. Used in conjunction with FTPClientSocket.APPE.

**RETR**(RemoteFileName As String, SaveTo As FolderItem, Mode As Integer = 1)
  Retrieves the specified remote file and stores it in the specified local FolderItem. Mode is the transfer mode; See the constants of the FTPSocket class for Modes.

**RMD**(RemovedDirectoryName As String)
  Deletes the specified remote directory.

**SIZE**(RemoteFileName As String)
  Retrieves the size of the specified remote file, in bytes, and stores it in FTPSocket.DataLength.

**STAT**(RemoteFileName As String = "")
  Retrieves the status of the specified remote file.

**STOR**(RemoteFileName As String, LocalFile As FolderItem, Mode As Integer = 1)
  Uploads the specified LocalFile to the remote server using RemoteFileName. Mode is the transfer mode; See the constants of the FTPSocket class for Modes.

**SYST**()
  Retrieves the system type of the remote server and stores it in FTPSocket.ServerType.

**TYPE**(Assigns TransferType As Integer)
  Sets the data connection to the specified transfer type/mode. See the constants of the FTPSocket class for Modes.

Private **UploadDispatchHandler**(Sender As Timer)
  Handles the Action event of the FTPClientSocket.UploadDispatchTimer Timer. Used in uploading.

Private **VerbDispatchHandler**(Sender As Timer)
  Handles the Action event of the FTPClientSocket.VerbDispatchTimer Timer. Used in queuing and issuing commands.


  