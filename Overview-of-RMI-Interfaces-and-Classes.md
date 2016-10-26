The interfaces and data structures that dictate the behavior of Java's RMI system are located in the java.rmi package.  

# java.rmi.Remote Interface

A remote interface is any interface that declares a group of methods that can be invoked from a JVM.  

In order for it to be considered a remote interface, it must:

* directly or indirectly extend java.rmi.Remote
* methods must be declared in such a way as to satisfy remote method declaration, that is:
    * must have the java.rmi.RemoteException in its throws clause
    * remote objects passed as parameters or return values must be declared as the remote interface, not as the
      implementation class from which it was directly instantiated

//this page is under construction

reference: https://docs.oracle.com/javase/7/docs/platform/rmi/spec/rmi-objmodel5.html