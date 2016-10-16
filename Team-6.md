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