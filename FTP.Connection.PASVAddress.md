# [FTP](https://github.com/charonn0/RB-FTP/wiki/FTP).[Connection](https://github.com/charonn0/RB-FTP/wiki/FTP.Connection).PASVAddress

## Property Declaration
```vbnet
 Dim PASVAddress As String
```

## Notes
Gets and sets the IP address and port to be used in data connections, using FTP-style notation. When getting the PASVAddress, returns the local IP and port that the remote host should connect to. When setting the PASVAddress, creates a new data connection to the IP and port specified in PASVAddress.
