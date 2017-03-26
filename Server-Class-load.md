When the class is loaded, a JFiles server object is created as the new single instance and stored in instance.

##JFilesServer Creation method

1. Start a new socket on the PORT port (9786). The socket is stored in the socket variable which is local to this instance of JFilesServer. (Note that there can only be one instance of JFIlesServer, since they all use the same socket)
1. Run the CreateXml() method which prints some code to the console and doesn't do anything to affect the main program currently.
1. Run the setup() method.

##setup()

1. Look in various for a server config file. In the current build no file exists in any of these places so the default values will be used.
2. Log a "maximum number of threads"  from the config file(default 10). There is no indication that this does anything outside the setup method and the number of possible clients appears to be 50.
3. Run the start() method.