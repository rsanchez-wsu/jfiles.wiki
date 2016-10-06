#Idea Tree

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
   <li>`FileUtility` class idea
   <ul>
    <li>Can be used to supplement the functionality of file objects by adding static methods outside of the file class.
     <li>Can be used to create references to static things such as a users home directory. The variable can be loaded in during startup from config. May not be needed if we can look up system information for this, but may still be desired to create quick links to important pieces of system information.
   </ul>
   <li>How to save objects if necessary
   <ul>
    <li>Directly as objects
    <li>Via text information and parsing
    <li>A combination of objects and parsing
    <li>Via XML
    <li><i>How the project develops will determine how and what option is best. It may be that this entire subject is moot, but it is better to have our options listed now.</i>
   </ul>
   <li>Important Methods and Fields:
   <ul>
    <li>`open( )`
    <ul>
     <li><i>Function:</i> Opens the file with the default application for this file type.
     <li>Has the same issue as seen in the `FileUtility` class idea. Either we need a way to determine this from the system or set this via configs. Another option, is use system information as default (if possible) and use config information if it is there. This way, the user can determine a default in the config that is separate from the one in their OS. I can see this being useful for some one who wants to say use one browser to open images in an editor and another to open them in a viewer.
    </ul>
    <li>`openWith(Application app)`
    <ul>
     <li><i>Function:</i> Opens the file with a selected application.
     <li>May want some way to check compatibility.
     <li>May want to use the pre-built file selector, or we could create a new one based from our actual project.
     <li>May want to search only for files with a particular extension (may be handled already in the file chooser).
    </ul>
    <li>`Tag[] tags`
    <ul>
     <li><i>Function:</i> Lists tags that the user can assign to files.
     <li>Will tags be pre-determined or customizable?
     <li>Maybe a file can be used to store tag names. This creates a balance between  
    </ul>
   </ul>
   </ul>
   <li><i>File Reader/Explorer API</i>
   <ul>
    <li>Read-only mode
    <li>Authority modes or authorization
    <li>Creating new documents
    <li>Suggested Files/Folders?
    <li>Frequent Files/Folders?
    <li>Hiding Files
    <li>Set file Tags
    <li>OS Awareness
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
    <li>[Add specifics here.]
   </ul>
   <li><i>Server API</i>
   <ul>
    <li>[Add specifics here.]
   </ul>
   <li><i>Database API</i>
   <ul>
    <li>Will hold file objects and provide functionality for handling groups of files, such as folders.
    <li>May hold computer objects that store information on computers that can then be used by the <i>Server API</i> and <i>Client API</i> teams.
   </ul>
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

#File API Specific

<p>From here, we focused on the File API idea, which is the subject our team wants to tackle.</p>

<p>Java has a class built in called <a href="http://docs.oracle.com/javase/7/docs/api/java/io/File.html">File</a> that can be used to iterate through the files, each file could then have the information about each file to an XML file.<--!Either change "have" to "add" or "to an XML file" to "on an XML file"></p>

<p>We have many options for how we organize data on files, and the team that receives this subject must determine which path they think is best.</p>

##Three Ideas

<ol>
<li><b><i>We will look into what base concept for the file we want to commit to (Java's File).</i></b>
 <ul>
  <li><b>Summary:</b> Though the idea of the wrapper is more secure, there are concerns regarding orverrid-ability of files methods in the wrapper.
  <li>We already knew that we could handle files one of three ways using the File class. We now know that, since we have to modify some of File's functionality, using File outright is not an option. This leaves extension and an object wrapper. We favor the wrapper because it is more controlled. By making a JFile object with a private File field, we can create a wrapper that limits the functionality of File to exactly what we want. This means JFile will be able to do everything we want it to without anything we don't. This makes this option more secure. The extension route, though appropriate since a more specific version of File is our intent, is less secure.
  <li>This means that any and all methods we want to use from File need to be passed down from the private object. Another thing that would be of concern is how we will modify File methods. We can run File methods in JFile methods, but may not be able to do something in the middle of the method, without overriding the method, which we can't do with a wrapper. One solution to this, though cumbersome, would be to create an inner-class that extends File and overrides the methods we need overridden. This is the biggest drawback.
 </ul>
<li><b><i>Further develop a list of methods for our File object and what functionality we will want it to have.</i></b>
 <ul>
  <li>openAsExe()
  <ul>
    <li>This is in regards to the fact that "openWith(Application app)" inherently assumes the object is a file to be opened by another application, as opposed to being an application itself. This method should run the application on its own if it is an application and throw an error if it is not (of if there is some other error).
  </ul>
  <li>delete()
  <li>copy()
  <li>paste()
  <li>showProperties()
  <ul>
    <li>What properties? Can we get these from File?
  </ul>
  <li>createFile()
  <li>zipFolder()
  <ul>
    <li>For further down the road. This would be simple(r) in Linux, but should have functionality in all OSs if we include it.
  </ul>
  <li>unZipFolder()
  <ul>
    <li>For further down the road. This would be simple(r) in Linux, but should have functionality in all OSs if we include it.
  </ul>
  <li>getFileType()
  <ul>
    <li>This is necessary for checking whether a file is indeed a file, an executable, a folder, or something else, for use in other methods.
  </ul>
  <li>getURI()
  <li>setURL()
  <li>rename(String Name)
  <ul>
    <li>This will most likely be run in a GUI made by a team working on a GUI API. We could also remove the input parameter and make the method itself throw the user a GUI, but I prefer to keep the focus of each API separated.
  </ul>
  <li>getLastChanged()
  <ul>
    <li>For use in accounting.
  </ul>
  <li>getProperties()
  <ul>
    <li>A GUI for this is advisable.
  </ul>
  <li>move(Location location)
  <ul>
    <li>"Location" will be some TBD object. May be File. May be JFile.
  </ul>
  <li>getSize()
  <ul>
    <li>For use in determining if a drive has enough room when copying. May also be usable in other ways.
  </ul>
  <li>getLocation()
 </ul>
<li><b><i>Think about how we want to handle folders.</i></b>
<ul>
  <li>Can File be used to handle Folders?
  <li>If yes, we can extend JFile and bring in the methods on File necessary for managing a folder.
  <li>if no, we can create a folder object that can hold an "JFile[] contents", and build functionality for the object to be a folder.
  <li>Without reading into File more, there is little we can do for this. We need to know which route we are going to go down to do any further conceptual development.
</ul>
</ol>

##Other Things We Considered

<ul>
 <li>We can pass authentication, authorization, and accounting methods into JFile (and if necessary JFolder) methods once those methods become available
 <li>We need to look into the class File and interface Runnable, as these will most likely be critical to our API.
 <li>In OS-aware methods, we discussed using the System object, though we need to read more into this before committing to this concept more. Additionally, we think it would be wise for there to be some initialization that loads this information at start so that it can be quickly accessible. For this, we suggest an object in memory. For further down the road, if we have time, we can create an object that just loads in the information from the system that we need into memory instead of using System, but that is a ways away.
</ul>

***
<a href="https://github.com/rsanchez-wsu/jfiles/wiki/You'll-never-belive-these-5-guidelines,-Number-four-will-surprise-you!">You'll never belive these 5 guidelines, Number four will surprise you!</a>
***

#End Notes

<p><i>Please note:</i> This wiki does not overlook options that would otherwise be impractical. It's main purpose currently is to come up with and organize as many options as possible and contemplate what implications those options may have.</p>