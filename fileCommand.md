public void fileCommand(String[] words, Socket sock);

package: edu.wright.cs.jfiles.client
JFilesClient.java

Downloads a file from the server and compares checksums to verify file.

* @param words - an array of words given by the user as a command  
* @param sock - an active Socket object connected to the server