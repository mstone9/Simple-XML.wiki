The Nested use case is very similar to the basic use case.  The attributes are parsed using the Persister serialization object.  The main difference is the class hierarchy and depth. If one wants to have nested attributes within an XML file, then one would need a class hierarchy that reflects the structure.  Here is a simple example of what I'm trying to say:

![image](https://user-images.githubusercontent.com/97793518/156865049-b9120506-548b-4441-9246-11ba85d37c14.png)

Its XML product:

![image](https://user-images.githubusercontent.com/97793518/156865062-6c61a286-5b6e-4ef9-b380-6a644954869d.png)

In this example, you can see how the class structure in the java file reflects the attribute structure of the XML file.  Configuration is the root class, server follows configuration, and security follows server.  The attributes are stored as variables within their respective classes.

Here is an example on how to deserialize a nested XML document:





