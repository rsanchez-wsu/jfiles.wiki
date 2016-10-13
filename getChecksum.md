public byte[] getChecksum(File file);

package: edu.wright.cs.jfiles.client JFilesClient.java

Method for producing a Checksum. Takes in a file type and converts it into an MD5 standard checksum which is returned in the form of a byte array.
* @param file the file to be digested into a checksum
* @return a byte array containing the processed file