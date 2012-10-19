The FTPClientSocket provides an FTP client. Its public methods correspond to common FTP verbs.

### Properties
WorkingDirectory
  Returns the current remote directory (see FTPClientSocket.PWD)

### Methods
ABOR()
  Abort the current operation.

APPE(RemoteFileName As String, LocalFile As FolderItem, Mode As Integer = 1)
  Like STOR, but appending the data at the current file pointer.

CDUP()
  Changes to the remote parent directory (same as CWD("..") )

Close()
  Closes the control connection.

Connect()
  Connects the FTPClientSocket to a remote server.

CWD()
  Sets FTPClient.CurrentDirectory to the current remote working directory.

DELE(RemoteFileName As String)
  Deletes the specified remote file.

Protected DoVerb(Verb As String, Params As String = "")
  Used by the Verb methods.

FEAT
  Requests the server features list from the remote server.

Private InsertVerb(Verb As String, Params As String = "")
  Like DoVerb, but bypassing the PendingVerbs() list.

List(TargetDirectory As String = "")
  Retrieves a directory listing for the specified directory or the CWD if no directory is specified.

MDTM(RemoteFileName As String)
  Retrieves the modification time of the specified remote file.

MKD(NewDirectoryName As String)
  Create a new directory relative to the CWD.

NLST(TargetDirectory As String = "")
  Like LIST, but for file names only.

NOOP()
  No-operation. This verb does nothing but keep the connection alive.

Private ParseResponse(Data As String)
  This is the main logic of the FTP client, parsing responses from the server and queues appropriate commands.

PASV()
  Initiates a passive connection to the server, this is the most common way of using FTP these days. See also FTPSocket.Passive

PORT(PortNumber As Integer)
  Initiates an active connection to the server, this is an uncommon way of using FTP these days. See also FTPSocket.Passive, FTPClientSocket.PASV.
