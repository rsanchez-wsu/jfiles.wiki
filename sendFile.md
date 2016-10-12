public void sendFile(String filelocation, ServerSocket servsock);

package: edu.wright.cs.jfiles.server JFilesServer.java

When FILE command is received from client, server calls this method to handle file transfer.
* @param filelocation the location of the desired file
* @param servsock the socket where the server connection resides