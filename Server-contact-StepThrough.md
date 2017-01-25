##run()

Once the server is set up, the server control thread(thread 2) will be watching in the run() methods for contacts when it does it will contact the  addThread() method.

##addThread()

1. Check if there is room in clients array for a new client, if not print to console that the connection was refused. Do NOT close the connection or do anything to inform the client. [(Issue 249)](https://github.com/rsanchez-wsu/jfiles/issues/249)
1. Create a new JfilesServerThread Object passing it the server object and the socket for the clients.