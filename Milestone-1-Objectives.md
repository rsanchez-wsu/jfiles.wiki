# Milestone 1 Objectives:
Issues #11 - #15

## Table of Contents:
<ol>
<li><a href="https://github.com/rsanchez-wsu/jfiles/wiki/Milestone-1-Objectives#overview">Overview</a>
<li><a href="https://github.com/rsanchez-wsu/jfiles/wiki/Milestone-1-Objectives#t5-m1-i1-creating-the-jfile-class-11">T5-M1-I1: Creating the JFile Class</a>....................................................................................(#11)
<li><a href="https://github.com/rsanchez-wsu/jfiles/wiki/Milestone-1-Objectives#t5-m1-i2-creating-the-jfilemanager-class-12">T5-M1-I2: Creating the JFileManager Class</a>...........................................................(#12)
<li><a href="https://github.com/rsanchez-wsu/jfiles/wiki/Milestone-1-Objectives#t5-m1-i3-team-coordination-13">T5-M1-I3: Team Coordination</a>.....................................................................................(#13)
<li><a href="https://github.com/rsanchez-wsu/jfiles/wiki/Milestone-1-Objectives#t5-m1-i4-continue-research-into-exsisting-classesinterfaces-14">T5-M1-I4: Continue Research into Exsisting Classes/Interfaces</a>.....................(#14)
<li><a href="https://github.com/rsanchez-wsu/jfiles/wiki/Milestone-1-Objectives#t5-m1-i5-continuing-development-15">T5-M1-I5: Continuing Development</a>.........................................................................(#15)
</ol>

##Overview

<p>For Team 5's first Milestone, the team shall start the File API. This will consist of the following:</p>

<ol>
 <li>Team 5 shall create the skeleton structure of the File API's JFile class and provide documentation for the basics of that class.
 <li>Team 5 shall create the skeleton structure for JFileManager, which will manage JFile objects.
 <li>Team 5 shall coordinate with other teams and note which methods in the JFile class require coordination with which team(s).
 <li>Team 5 shall finish researching the functionality of the File built-in class and the Runnable built-in interface to see if and how they will be useful.
 <li>If all of the above objectives have been completed, team 5 shall begin work on the copy, cut, paste, and rename methods.
</ol>

## T5-M1-I1: Creating the JFile Class (#11)

> <p>1) Team 5 shall create the skeleton structure of the File API's JFile class and provide documentation for the basics of that class.</p>

<p>This issue shall consist of creating the basic, or skeletal, structure of the class that will be at the heart of the JFiles program's File API. This class shall consist of at minimum the following fields, constructors, and methods:</p>

<p>cut, copy, paste, and other methods that manage files shall be the duty of the JFileManager class, which shall manage files. The goal of the JFile object itself shall be to hold and manage the contents of files, not the files themselves. </p>

### Fields:
<ul>
 <li>File file
 <li>Tag[] tags
 <li>String type
</ul>

### Constructors:
<ul>
 <li>JFile (File file)
 <li>JFile ( )
</ul>

### Methods:
<ul>
 <li>deleteContents()
 <li>rename(String name)
 <li>hasTag (String tagName)
 <li>hasTag (int ID)
 <li>hasTag (Tag tag)
 <li>getType()
</ul>

## T5-M1-I2: Creating the JFileManager Class (#12)

> <p>2) Team 5 shall create the skeleton structure for JFileManager, which will manage JFile objects.</p>

<p>This class shall have methods geared towards managing JFiles, such as copy, paste, delete, etc. This class will interact most closely with the JFile class and will require the most collaboration with other teams. Hopefully, this will take security (authorization, authentication, accounting), networking, and file management and be the meeting point of the three. To this end, most of the methods in this class will consist primarily of implementations of other methods and APIs.</p>

<p>This is separate from a JFolder object (which we may want to make later), in that this creates methods that are needed in implementation to manage JFiles, but may not be appropriate for the JFile class itself. It may be made up entirely of static methods and not need instantiation. All interactions between implantation and JFiles should go through this. In other words, this will be the class that unifies the File API and makes it usable by the implementation team.</p>

<p>The documentation shall reflect this. This class must have the following fields, constructors, and methods:</p>

### Fields:
<ul>
 <li>JFile [] clipboard
</ul>

### Constructors:
<ul>
 <li>JFileManager()
</ul>

### Methods:
<ul>
 <li>cut(String location)
 <li>copy(String location)
 <li>paste(String location)
 <li>delete(String location)
 <li>move(String fromLocation, String toLocation)
 <li>rename(String location, String name)
 <li>open(String location)
 <li>openWith(String location, Appliaction app)
 <li>getDetails(String location)
 <li>getType(String location)
</ul>

***

<p>Setting up appropriate return types will be the duty of the individual who is making the methods. Team 5 should discuss how these methods will be implemented before starting actual work on the methods. This is also the duty of the member who is working on the methods.</p>

## T5-M1-I3: Team Coordination (#13)

> <p>3) Team 5 shall coordinate with other teams and note which methods in the JFile class require coordination with which team(s).</p>

<p>Team 5 shall coordinate with other teams and make comments in the Java documentation on which teams will be important to what methods in the File API. This communication shall be critical in determining how the methods in the File API shall work.</p>

<p>Things that should be included are the following:</p>

<ul>
 <li>Security Measures:
 <ul>
  <li>Authentication
  <li>Authorization
  <li>Accounting
 </ul>
 <li>Networking:
 <ul>
  <li>Server-Side Implementation
  <li>Client-Side Implementation
 </ul>
</ul>

***

<p>The nature of this issue is bound to change as the relationship between teams changes. For milestone one, <b>T5-M1: Starting the File API</b>, team 5 shall focus on preliminary communications and get a stronger feel which teams should be notified for what kinds of development.</p>

## T5-M1-I4: Continue Research into Exsisting Classes/Interfaces (#14)

> <p>4) Team 5 shall finish researching the functionality of the File built-in class and the Runnable built-in interface to see if and how they will be useful.</p>

<p>For this issue, team 5 shall continue researching the File class and Runnable interface in Java. This research shall influence long-term goals and directions f the File API. Since the File API hinges on how we use the File class in Java, knowledge of this class will be absolutely critical to the formation of this API. Team 5 should, in particular, answer the following questions/solve the following problems:</p>

### File class:
<ul>
 <li>Which methods in the File class should be passed down to JFile as-is?
 <li>Which methods in the File class should be passed down to JFile after modification?
 <li>Which methods in the File class should not be passed down to JFile?
 <li>Are there any methods in the File class that require modification beyond what a wrapper can provide? If so, how shall these issues be addressed?
</ul>

### Runnable interface:
<ul>
 <li>Can the Runnable interface be used as the team needs in he openAs(Application app) method?
 <li>If Runnable does not provide the functionality the team needs, is there a class or interface that does? What class/interface is it? Does it require modification?
</ul>


***

<p>This issue should take a high priority. Even though it requires no actual coding, the knowledge gained through this research is critical to the creating and implementation of the File API. Without this knowledge, team 5 cannot progress. Post any important or relevant information as comments in this issue.</p>

## T5-M1-I5: Continuing Development (#15)

> <p>5) If all of the above objectives have been completed, team 5 shall begin work on the copy, cut, paste, and rename methods.</p>

<p>This issue is put in for the sole purpose of giving team 5 more work to do, should they finish everything else. When the deadline for the milestone is met, this issue is to be closed, regardless of whether it was ever reached. It is likely that team 5 will not reach this issue, but is added to cover all possible bases.</p>

<p>The methods chosen for this issue were chosen because they were deemed easiest to build. The cut method, should simply call the copy method to the clipboard and the delete method on the file after.  The delete method is expected to be difficult, but calling the method isn't.</p>