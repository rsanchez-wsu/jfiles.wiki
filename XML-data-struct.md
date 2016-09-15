My question is, do we want to send an entire recursively generated directory structure?  I'd assume not as the possible structure could contain millions of folders and files.  The other option is when a get result is made on a collection, the XML is relatively flat.  3 possible types.

    <dir name="Folder">
        metadata...
    </dir>
    <file name="File">
        metadata...
    </file>
    <link name="link">
        metadata...
    </link>

## Metadata
What kind of metadata should be included?
* Size
* Type
* Created
* Last Modified
* Blocks?
* Permissions (Linux or Windows permissions???)