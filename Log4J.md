## Log Levels
| Standard Level | Integer Representation   |
|----------------|--------------------------|
| Off            | 0                        |
| Fatal          | 100                      |
| Error          | 200                      |
| Warning        | 300                      |
| Info           | 400                      |
| Debug          | 500                      |
| Trace          | 600                      |
##
- We can create custom log levels, however, it is not necessary since all levels we need are represented.

## [Configuration Options](https://logging.apache.org/log4j/2.x/manual/configuration.html)
- Writing a XML config file
- Log4J manual has instruction on the syntax used in creating a config file.

## How To Log
To output a log, you need to create a Logger object and call the 'log' method on it. 
- <b>EXAMPLE: </b> final Logger logger = LogManager.getLogger();
logger.log(VERBOSE, "a verbose message");
