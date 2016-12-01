# Client File System Manipulation  
Currently, all commands (List, Find, sendFile, etc.) mainly manipulate the server's file system. In this way, JFiles behaves more like a more complicated "ssh" command.  
  
Each function should be able to:  
1. Exclusively manipulate the client file system  
1. Exclusively manipulate the server file system  
1. Transfer file data from the client to the server  
1. Transfer file data from the server to the client  
  
# File Indexing  
File indexing using the derby database can speed up search times  