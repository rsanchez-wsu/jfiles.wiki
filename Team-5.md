<p>We are currently focused on how we could split up our teams so that we could focus on more specific ideas. Here are the broad team ideas we have developed:</p>

<ul>
<li><b>Current Tasks</b>
<ul>
<li><i>File API</i>
<ul>
<li>Java's existing file class
<ul>
<li>May extend the file class and add functionality
<ul>
<li>This way we would only have to merge in any functionality we find that we need, with minimum editing. (+)
<li>We could override methods to directly change their function very easily. (+)
<li>We can override to disable any methods that are not going to be used would otherwise pose a security risk to the program. (+)
<li>Overriding methods to can also cause confusion if other members expect a method to function a particular way, so documentation will be extremely important. (-)
<li>Unless we do a major overhaul of the class, we may not have as much as control as creating a new class with a File field. (-)
</ul>
<li>May create new object with a File field
<ul>
<li>This may be easier to incorporate into an object we make for grouping file objects of this kind. (+)
<li>With this route, we would know all functionality of the object. Only the methods in File we want the program to be able to use will be usable via this object. (+)
<li>We would also have to create methods for handling all methods for all fields of the file object. (-)
</ul>
<li>May use as-is
<ul>
<li>Obviously the quickest option now, but may be hard to work around later. (+/-)
<li>Will eliminate the need for an entire team to put more pressure on other teams. (+/-)
<li>Most valid when considering the use of a class that only has static methods. (+/-) <--! I know there's a name for this, but for the life of me I can't think of it. Please correct me if you know of the word and clear this comment.>
</ul>
</ul>
<li>FileUtility class idea
<ul>
<li>Can be used to supplement the functionality of file objects by adding static methods outside of the file class.
<ul>
<li>Can be used to create references to static things such as a users home directory. The variable can be loaded in during startup from config.
</ul>
</ul>
</ul>
<li><i>File Reader/Explorer API</i>
<ul>
<li>Read-only mode
<li>Authority modes or authorization
<li>Creating new documents
<li>Other Utilities: <--! Someone start list then delete comment>
</ul>
<li><i>Implementation</i>
<ul>
<li>CLI or GUI?
<ul>
<li>Suggestion: Use CLI now, but go ahead and build some GUIs for particular functions, such as new folder and the like.
</ul>
<li>XML Config Files loaded at startup
</ul>
<li><i>Client API</i>
<ul>
<li>Decryption (if applicable)
</ul>
<li><i>Server API</i>
<ul>
<li>Encryption (if applicable)
</ul>
<li><i>Database API</i>
<ul>
<li>Will hold file objects and provide functionality for handling groups of files, such as folders
</ul>
</ul>
<li><b>Future Tasks</b>
<ul>
<li><i>Security API</i>
<ul>
<li>Encryption types/ implementation <--!Someone list; delete comment when done.>
<li>Encryptions inside of each other
<ul>
<li>Security or efficiency?
<li>Configurability for preference?
</ul>
</ul>
</ul>
</ul>

<p>It is important to note that these ideas are currently focused on networking, since that is the subject we are tackling first. We also incorporated other teams ideas into this to make this as comprehensive as possible.</p>

***

<p>From here, we focused on the File API idea, which is the subject our team wants to tackle.</p>

<p>Java has a class built in called <a href="http://docs.oracle.com/javase/7/docs/api/java/io/File.html">File</a> that can be used to iterate through the files, each file could then have the information about each file to an XML file.<--!Either change "have" to "add" or "to an XML file" to "on an XML file"></p>