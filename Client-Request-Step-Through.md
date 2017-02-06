## JFilesServerThread.run()

1. Read in a transmission from the client in the UTF format.
1. Send it to the handle method of the server object. Note that although a method of the server object is called the clients thread is used. The method has the synchronized keyword so that wo commands are ton executed at the same time.

##JFilesServer.handle()

1. Get the user directory.
1. Open files to store command history. 
1. Get up to space marker in the line read in. This is the command.
1. Record Command in the command history.
1. Pass the command to the commands.newInstance() function
1. Execute the command
1. If the command was quit, quit.

##Commands 
1.Step through the commands enum object on that matches the text is found. Otherwise, return an error.