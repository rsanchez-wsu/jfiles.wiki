**1. public JFile(File file)**
<p>package edu.wright.cs.jfiles.fileapi<p>     

 - @param file: The file being stored in the JFile object

**2. public JFile(File file, Map<String, String> tags)**
<p>package edu.wright.cs.jfiles.fileapi<p>     

 - @param file: The file being stored in the JFile object
 - @param tags: The tags associated with the file

**3. public JFile(String path)**
<p>package edu.wright.cs.jfiles.fileapi<p>     

 - @param path: Path to wanted file

**4. public rename(String name)**
<p>package edu.wright.cs.jfiles.fileapi<p>     

 - @param name: The new name of the file
 - @param return: True is the same name given doesn't have any illegal charactes,
false if it does

**5. public hasTagkey(String key)**
<p>package edu.wright.cs.jfiles.fileapi<p>     

 - @param key: The given key to look for
 - @param return: True if the key is in the map, false if it is not

**6. public hasTagValue(String value)**
<p>package edu.wright.cs.jfiles.fileapi<p>     

 - @param value: The given value to look for
 - @param return: TRue if the given value is in the map, false if it is not

**7. public String getTag(String key)**
<p>package edu.wright.cs.jfiles.fileapi<p>     

 - @param key: The given key for the key value pair
 - @param return: The value from the key value pair

**8. public setTag(String key, String value)**
<p>package edu.wright.cs.jfiles.fileapi<p>     

 - @param key: String to identify the value with
 - @param value: The value to store

**9. public getPath()**
<p>package edu.wright.cs.jfiles.fileapi<p>     

 - @param return: The absolute path of the file

**10. public boolean revokeTag(String key)**
<p>package edu.wright.cs.jfiles.fileapi<p>     

 - @param key: String to find the tag with
 - @param return: True if there is a similar tag, false otherwise

**11. public String getType()**
<p>package edu.wright.cs.jfiles.fileapi<p>     

 - @param return: String of what the file is

**12. public long getFileSize()**
<p>package edu.wright.cs.jfiles.fileapi<p>     

 - @param return: A long that represents the raw size of the file

**13. public boolean isDirectory()**
<p>package edu.wright.cs.jfiles.fileapi<p>     

 - @param return: Try if the file in the JFile object is a directory, false if not

**14. public boolean isFile()**
<p>package edu.wright.cs.jfiles.fileapi<p>     

 - @param return: True if the file in this JFile object is a file, false if not

**15. protected boolean deleteContents()**
<p>package edu.wright.cs.jfiles.fileapi<p>     

 - @param return: True if the file was able to be deleted, false if not

**16. public boolean isHidden()**
<p>package edu.wright.cs.jfiles.fileapi<p>     

 - @param return: True if the file is hidden, false otherwise

**17. public JFile clone()**
<p>package edu.wright.cs.jfiles.fileapi<p>     

 - @param return: deep copy of the JFile being cloned