My question is, do we want to send an entire recursively generated directory structure?  I'd assume not as the possible structure could contain millions of folders and files.  The other option is when a read request is made on a collection, the XML is relatively flat.  3 possible types.

    <fileSystem>
         <currentPath system="DOS">C:\Users\dummy\Documents</currentPath>
         <directory>
              <name>Documents</name>
              <lastModifiedTime>10/03/16 02:35:15</lastModifiedTime>
              <lastAccessTime>10/03/16 02:35:15</lastAccessTime>
              <creationTime>10/02/16 02:35:15</creationTime>
              <size>115</size>
         </directory>
         <file>
              <name>compressed_folder.zip</name>
              <size unit="bytes">40476900</size>
              <blocks>9883</blocks>
              <type mime-type="application/zip">zip<type>
              <create>2016-09-16T05:35:11</create>
              <modified>2016-09-16T05:35T11</modified>
              <owner>user</owner>
              <owner_group>administrator</owner_group>
              <permissions type="Unix">777</permissions>
         </file>
         <link name="link">
              <create>2016-04-26T06:54:12</create>
              <modified>2016-04-26T06:54:12</modified>
              <owner>user</owner>
              <owner_group>administrator</owner_group>
              <permissions type="Unix">777</permissions>
              <target>/foo/bar/target.txt</target>
         </link>
     </fileSystem>

Also, a read request could be made on an individual file, folder, or link.  This should result in the same XML structure being sent, but only containing a single item.

Another type was mentioned, special.  Not sure how these should be treated.  We may just want to ignore them.

## Metadata
What kind of metadata should be included?  This depends on what kind of system (Linux vs. Windows) the host is.
* Size (type=bits,bytes...)
* Type (mime-type, ???)
* Created datetime
* Last Modified datetime
* Blocks?
* Permissions (type=Linux,Windows)
* Owner name
* Owner groups
* Number of links
* Attributes (read-only, archieve, hidden, etc.)