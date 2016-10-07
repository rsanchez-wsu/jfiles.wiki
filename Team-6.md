# Team 6

## Team 6 Group Contact List

**Name:** Jason Phares  
**Email:** phares.705@gmail.com  
**GitHub ID:** SasquatchMighty  
**Slack ID:** phares_jason  

**Name:** Blake Dugas  
**Email:** dugas.4@wright.edu  
**GitHub ID:** btdugas  
**Slack ID:** btdugas  

**Name:** Patrick Dull  
**Email:** dull.24@wright.edu  
**GitHub ID:** TiberiusMagnus  
**Slack ID:** tiberiusmagnus  

**Name:** Nicholas Spencer "Chase"  
**Email:** n.chase.Spencer@gmail.com  
**GitHub ID:** cspencer44  
**Slack ID:** cspencer  

**Name:** Brandon Howard  
**Email:** howard.250@wright.edu  
**GitHub ID:** w012bwh  
**Slack ID:** w012bwh  

***

## Ideas:  
1. Establish communication between a client and a local server.
1. Plain Text communication will be the easiest, but not realistic. Therefore encryption will be needed for client and sever communication.  
1. Adding, deleting, modification of files. We are likely only going to view files at first, but later we can expand to adding files to the server, editing them and deleting them.  
1. After we are able to delete files we should look into creating "trash can" that stores the deleted files. This would allow us to easily restore the deleted files by simply returning them to their original directory.    
1. Read only mode that will allow clients to view but not modify files.  
1. An Interactive GUI would be nice. This could include such features as  :
    * Drop down menus to allow the user to quickly sort the files.  
    * Drag and drop files that snap to a grid to sort files are always pleasing to use.  
    * Different icons for different file types.  
1. The Server creates and maintains a log of user logins and logouts. Also a log of what files users modified.
   

***
## Additional Ideas
 
### GUI Mockup ideas  
Items we need to include in our wire frame:  
    * A refresh button (to see changes possibly made by other users)  
    * Dropdown menuse to save UI space.  
    * A back and forward button for ease of navigation.  
    * Different icons for directories and files for quick comprehension.  
    * Windowed GUI that allow for resizing. Use scroll bars to maintain GUI integrity, so items are not shifted or repositioned inside the window causing confusion.  
    * Area for text output to inform the user.  
    * Connectivity indicator to warn user about client server interruption.   
    * Displaying the file path in a designated location for ease of reference.   



### User Privlages  
Levels of permission.  
    * Guest: Read only Access  
    * Worker: Granted modify privileges. Can view or change files but not delete them. Should they be able to add files or is this a level higher privilege.  
    * Manager: Granted Delete privileges, add and create files. 
    * Admin: All access  
Explore the idea of limiting a user’s access to designated file structures. An Accounting worker could modify payroll files, but not see server log files. A Helpdesk worker could modify server log files, but not modify payroll files.  

### Audit Logging  
Creation and development of a Log:  
*Option 1: A log that records username & time stamp stored separate from user accounts.  
This Option is preferred for security (i.e. user couldn’t manipulate log); but it requires more server resources.    
*Option 2: logging being stored in the user’s system.Similar to a cookie. (less secure, but less server resources)  

### Client Side GUI Features
- allow user to change what file details are initially displayed (file name, date modified, file size, etc.)
- allow user to change display (small or large icon size)
- menu bar at the top or left side of the GUI that will contain delete, edit, and other commands
- re-sizable window that can make file transfer easier 

### Handling exceptions in JavaFX
Using JavaFX for the GUI, I did some research on how to handle exceptions.  For different exceptions we could handle in them in the background but for some we might want to take to a screen to display an error or just use a pop up that will tell the user that an error has occurred. Oracle's website has a pretty in depth of the different exceptions and how to handle them all here: https://docs.oracle.com/javase/tutorial/essential/exceptions/.  