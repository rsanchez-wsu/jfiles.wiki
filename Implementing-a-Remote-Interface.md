# Implementing a Remote Interface

A class that implements a remote interface generally adhere to the following rules:
* Your class should usually extend java.rmi.server.UnicastRemoteObject.
* Your class should be able to implement any number of remote interfaces.
* Your class should be able to extend another remote implementation class.
* Your class can use methods not specified in the remote interface, but they must not be available remotely, only locally.

The class that implements the remote interface does not necessarily HAVE to extend java.rmi.server.UnicastRemoteObject, and can extend some other class in place of it. However, the class must then implement functionality to properly export the new object.

reference: https://docs.oracle.com/javase/7/docs/platform/rmi/spec/rmi-objmodel6.html