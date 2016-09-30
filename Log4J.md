## Log Levels
| Standard Level | Integer Representation   |
|----------------|--------------------------|
| OFF            | 0                        |
| FATAL          | 100                      |
| ERROR          | 200                      |
| WARNING        | 300                      |
| INFO           | 400                      |
| DEBUG          | 500                      |
| TRACE          | 600                      |
##
- We can create custom log levels, however, it is not necessary since all levels we need are represented.

## How To Log
To output a log, you need to create a Logger object and call the 'log' method on it. 
<b>EXAMPLE: </b> 
-info("User logged in succesfully");
-error("Server disconnected");
The approach is the same for all built in logging levels.

For custom levels, we must log like the following:
logger.log(TESTING, "a test message");

## Sample Hello World Program
    import org.apache.logging.log4j.core.Logger;
    import org.apache.logging.log4j.core.LogManager;
    
    public class HelloWord {
        final static Logger logger = LogManager.getLogger(HelloWorld.class);
        logger.info("Hello World!);
        try{
            //Some code that throw exceptions
        }
        catch(Exception e){
            logger.error("Some error occured", e);
        }
    }

## [Configuration Options](https://logging.apache.org/log4j/2.x/manual/configuration.html)
- Writing a XML config file
- Log4J manual has instruction on the syntax used in creating a config file.