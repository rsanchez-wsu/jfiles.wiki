## Team Members
* Christopher Adams - christofo  [The Genius]
* Brian Denlinger - bdenlinger  [The other one]
* Alexander Magill - DarthPacer [President Harambe]
* Michael Morath -MichaelMorath [The new guy]
* Tyler Trippel - tytrip [The Intern]

Brainstorming Session:  
Encryption  
Server side gui  
How to send files across the network  
client authentication  
Connection - statefull vs stateless  
Logging and breadcrumbs    
Error logging  
XML data structure  
Permissions  
Client/Server mode by passing command line flag  
GUI color scheme  
Unicode support  
File size limitations (upload restrictions)  
File type restrictions  
Public files/file sharing  


Suggestions for improvement

1. Better documentation for issues. We need to go into more detail and specifics about each issue to make it clear what needs to be done.
2. Better comments for commits. Comments need to be in more detail and address specific changes. 
 
3. Make it more clear whether an issue is still open or resolved. 

4. Assign issues to specific team members at the time of issue creation. At the moment it is sometimes unclear who is doing what.  

5. Better documentation of information on slack on github. Slack information needs to be moved and documented on github. 

6. Better enumeration of issues. In other words, spliting up issues into smaller components. 

7. More specific descriptions including in suggestions for improvement #irony

## Idea's for the future of the project
- Flesh out the Log4j2, and have more detailed errors being logged. Currently, we have more generalized errors being logged such as 'An error has occurred'. We would like this to be more specific to the issue that occured and alert the user/logging database of that. Additionally, we should replace IO Exceptions and other exceptions, should be replaced with custom logging errors.
- On the GUI, would be cool if we had numerous themes available for the user to choose from. This would tie into User profiles and would be customized per user; and have a more flashy default setting. For example, if a incorrect username/password would be entered, a picture of Gandalf would appear saying 'YOU SHALL NOT PASS', and underneath, say "Without correct credentials".