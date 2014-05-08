The FTP.Client provides an FTP client. Its public methods correspond to common FTP verbs. It is subclassed from [[FTP.Connection]].

When an FTP control connection is established, the client waits for the server to
initiate the FTP handshake. Once the handshake is completed, the '''Connected''' event is
raised and commands may be sent to the server.

You may queue up as many FTP commands as are needed, they will be executed one-at-a-time. The next command is not sent until a response from the server is received for the current command. 

FTP Protocol logic is located in the `FTP.Client.ParseResponse` method.

## Methods
* `ABOR()` Abort the current operation.
* `APPE(RemoteFileName As String, LocalFile As FolderItem, Mode As Integer = 1)` Like STOR, but appending the data at the current file pointer.
* `CDUP()` Changes to the remote parent directory (same as CWD(".."))
* `Close()` Closes the control connection.
* `Connect()` Connects the FTP.Client to a remote server.
* `CWD(NewDirectory As String)` Changes the remote directory to the specified directory name. On success, updates the WorkingDirectory property.
* `DELE(RemoteFileName As String)` Deletes the specified remote file.
* `DoVerb(Verb As String, Params As String = "", HighPriority As Boolean = False)` Adds a verb to the list of pending verbs. If HighPriority=True then the verb is added at the top of the list; if false, the verb is added at the end of the list.
* `FEAT()` Requests the server features list from the remote server.
* `List(TargetDirectory As String = "")` Retrieves a directory listing for the specified directory or the CWD if no directory is specified.
* `MDTM(RemoteFileName As String)` Retrieves the modification time of the specified remote file.
* `MKD(NewDirectoryName As String)` Create a new directory relative to the CWD.
* `NLST(TargetDirectory As String = "")` Like LIST, but for file names only.
* `NOOP()` No-operation. This verb does nothing but keep the connection alive.
* `ParseResponse(Data As String)` This is the main logic of the FTP client, parsing responses from the server and queues appropriate commands.
* `PASV()` Initiates a passive connection to the server, this is the most common way of using FTP these days. See also FTP.Connection.Passive
* `PORT(PortNumber As Integer)` Initiates an active connection to the server, this is an uncommon way of using FTP these days. See also FTP.Connection.Passive, FTP.Client.PASV.
* `PWD()` Retrieves the current remote working directory and stores it in FTP.Client.WorkingDirectory.
* `QUIT()` Gracefully ends the connection to the remote server.
* `Rename(OriginalName As String, NewName As String)` Renames the remote file called OriginalName to NewName.
* `REST(StartPosition As Int64 = 0)` Reset the remote file's file pointer to the specified StartPosition. Used in conjunction with FTP.Client.APPE.
* `RETR(RemoteFileName As String, SaveTo As FolderItem, Mode As Integer = 1)` Retrieves the specified remote file and stores it in the specified local FolderItem. Mode is the transfer mode; See the constants of the FTP.Connection class for Modes.
* `RMD(RemovedDirectoryName As String)` Deletes the specified remote directory.
* `SIZE(RemoteFileName As String)` Retrieves the size of the specified remote file, in bytes, and stores it in FTP.Connection.DataLength.
* `STAT(RemoteFileName As String = "")` Retrieves the status of the specified remote file.
* `STOR(RemoteFileName As String, LocalFile As FolderItem, Mode As Integer = 1)` Uploads the specified LocalFile to the remote server using RemoteFileName. Mode is the transfer mode; See the constants of the FTP.Connection class for Modes.
* `SYST()` Retrieves the system type of the remote server and stores it in FTP.Connection.ServerType.
* `TYPE(Assigns TransferType As Integer)` Sets the data connection to the specified transfer type/mode. See the constants of the FTP.Connection class for Modes.
* `VerbDispatchHandler(Sender As Timer)` Handles the Action event of the FTP.Client.VerbDispatchTimer Timer. Used in queuing and issuing commands.


