public boolean isSame(byte[] first, byte[] second);

package: edu.wright.cs.jfiles.client JFilesClient.java

Method for comparing checksums. Takes two byte arrays containing checksum data and returns true if they are the same and false if they are not. 
* @param first a byte array containing the first file's checksum
* @param second a byte array containing the second file's checksum
* @return returns a boolean of true or false based on how they compare