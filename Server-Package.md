The purpose of the server package is to host a file server. JFiles clients are able to connect and communicate with this server.

Currently supported commands:

* `list`
* `FIND <filename>`
- This command will return a file from the filesystem
* `ERROR <message>`
- This command will return an error with a custom error message
* `LS <source>`
- This command will return a list of files in a given directory
* `INFO <message>`
- This command will return a client connection information
* `findr <filename>`

Configs:

* `maxThreads` - Default 10
* `Port` - Default 9786

## Classes

* [[JFilesServer|server.JFilesServer]]
* [[JFilesServerThread|server.JFilesServerThread]]

## Contributors

* [[Team 4|Team-4]]