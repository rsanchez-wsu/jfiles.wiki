My question is, do we want to send an entire recursively generated directory structure?  I'd assume not as the possible structure could contain millions of folders and files.  The other option is when a read request is made on a collection, the XML is relatively flat.  3 possible types.

    <dir name="Folder">
        metadata...
    </dir>
    <file name="File">
        metadata...
    </file>
    <link name="link">
        metadata...
    </link>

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