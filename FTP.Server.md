The [https://github.com/charonn0/RB-FTP/blob/master/FTP%20Sockets/FTP.Server.rbbas FTP.Server] provides an FTP server. It is subclassed from [[FTP.Connection]].

When an FTP control connection is established, the the server transmits the FTP handshake. Once the handshake is completed, the '''Connected''' event is raised and commands may be sent by the client.

FTP Protocol logic is located in the ''FTP.Server.ParseVerb'' method.

## Methods
* `Close()` Closes the control connection.
* `DoResponse(Code As Integer, Params As String = "")` Transmits the FTP message code and option parameters to the client.
* `FileListing(Directory As FolderItem, NamesOnly As Boolean = False) As String` Creates a directory listing for the specified directory. If NamesOnly=False, then then
the returned listing is in [http://cr.yp.to/ftp/list/eplf.html EPLF format], otherwise only a CRLF-delimited list a file/directory names is returned.
* `FindFile(Name As String, AllowNonExistant As Boolean = False) As FolderItem` Locates the requested file or directory within the socket's WorkingDirectory or RootDirectory. Returns a folderitem corresponding to the found item, or Nil if none are found. If `AllowNonexistant=True`, the returned FolderItem(if any) is not guaranteed to exist on disk.
* `Listen()` Opens the socket and listens for incoming client requests.

## Properties
* `AllowWrite As Boolean` If true, the remote client may upload, delete, rename, or otherwise modify files and directories. If False, then these operations will fail.
* `Banner As String` A brief welcome message or MotD displayed to all users upon connection.
* `RootDirectory As FolderItem` The top of the directory tree which the user has access to.
* `TimeOutPeriod As Integer` The length of time in milliseconds after which an inactive connection is automatically closed.
* `UTFMode As Boolean` If True, then all string values are treated as UTF8. The client may set this value using the "OPTS UTF8 ON/OFF" FTP verb.
* `WorkingDirectory As String` The path to the user's current working directory relative to the RootDirectory.