A parameter passed to a remote object can be of any type that is serializable, such as primitives and other remote objects. The rule applies to return values.

## Passing Non-remote Objects

Non-remote objects that are passed to or returned by a remote method invocation are passed by copy. In other words, the object is serialized.

## Passing Remote Objects

Remote objects passed to/by remote method invocations are passed as stubs with the exception of remote objects that are not exported. Remote objects that are passed as a parameter are only allowed to implement remote interfaces.

## Referential Integrity

If two references to the same object are passed remotely from one JVM to another in a remote method call, those references refer to a single copy of the object in the receiver JVM.

## Class Annotation

During a remote method call, the RMI system adds the class' uniform resource locator to the class descriptor in the call stream. Classes must be downloaded on demand when a remote method is invoked.

## Parameter Transmission

//page under construction

reference: https://docs.oracle.com/javase/7/docs/platform/rmi/spec/rmi-objmodel7.html