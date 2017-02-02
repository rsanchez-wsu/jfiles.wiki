1. Open Up the JFilesServer, JFilesServerThread, JFilesClient and JFIlesClientThread Java Files.
1. Switch eclipse to debug mode. ![Debug](http://i.imgur.com/1vW3v29.png)
1. Place a breakpoint at the writeUTF line in the send method of  the JFilesServerThread Class. ![Break1](http://i.imgur.com/Ih7GcyK.png)
1. Place a breakpoint at the beginning of the handle method in JFiles Client ![Break2](http://imgur.com/3ZorYYp.png)
1. Run JFilesServer in Debug mode. ![RunDebug](http://imgur.com/jZcZJA4.png)
1. Run JFilesClient in Debug mode. Note there are now two consoles open and you can switch between them. ![Switch Consoles](http://imgur.com/eAnjhwG.png)
1. Type LIST in the Console and hit enter. ![List](http://imgur.com/ZHMklQA.png)