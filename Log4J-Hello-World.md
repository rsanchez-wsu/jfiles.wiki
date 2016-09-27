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
            