##main()
The main method calls the JFilesServer Creation method with a the value of the constant PORT (9786). In theory this would tell the new server where to listen for new contacts. In the current main build it does not; the creation method uses the constant PORT instead of the value passed to it so changing this value will not change the port.

##JFilesServer Creation method

1. This method will start a new socket on the PORT port (9786) the socket is stored in the socket variable which is local to this instance of JFilesServer. Note that there can only be one instance of JFIlesServer, since they all use the same socket. 
1. Run the CreateXml() method which prints some code to the console and doesn't do anything to affect the main program currently.
1. Run the setup() method