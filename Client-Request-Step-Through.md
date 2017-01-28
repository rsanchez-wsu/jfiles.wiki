## run()

1. Read in a transmission from the client in the UTF format.
1. Send it to the handle method of the server object. Note that although a method of the server object is called the clients thread is used. Be careful to make sure sure that nothing bad happens if the server is handling multiple commands at once.