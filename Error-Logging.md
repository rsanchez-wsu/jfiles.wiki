I was thinking that we (or atleast someone involved with the project) should write code to dump error messages into a log file. At first it will be able to do little more than record error messages but as we refine the project, we can update it to capture information about the state of the project at run time when something goes wrong and we can use it as a major debugging tool. 

### Log4J
 - Can create "Key Events" to be fired with custom levels
 - Example includes firing an event labeled "WARN" when a user incorrectly enters a passcode
 - limitations and requirements for passwords. IE character minimum, special characters, etc.
 - Can control when logging is on or off
 - Example includes only turning on logging when an issue arises
 - log even when successful. 