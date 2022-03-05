

## The Persister
In order to parse data from any file, you need a Persister.  See the Persister class [here](http://simple.sourceforge.net/download/stream/doc/javadoc/org/simpleframework/xml/core/Persister.html).  Through the Persister class functionality, you can both serialize and deserialize an object.  See the basic XML File use case on how to [deserialize](https://github.com/mstone9/Simple-XML/blob/main/src/main/java/edu/missouriwestern/csc346/SimpleUseCase.java) a serialized object.

The basic XML file program creates a Credentials (super class) and Password class.  The Credentials class stores information pertaining to the credentials information located in the XML file.  The Credentials class stores the host, port, user and password information.  The Password class produces a hint attribute that hints at the password inside of the credentials object. The Main class creates a Serializer object, a File object and a Credentials object.
   
The Main method reads in the information via an xml file stored in the repository, and not through a URL.  The Main method uses the Serializer class to read the information stored within the XML file, and stores the information in a new Credentials object.  
   
   ```Java
   Serializer serializer = new Persister();
   File source = new File("woz.xml");
   Credentials credentials = serializer.read(Credentials.class, source);
   ```
The XML file known as woz.xml goes as follows:

   ```XML
   <?xml version="1.0"?>
<credentials>
    <host>woz.cs.missouriwestern.edu</host>
    <port>33006</port> <!--This isn't the right port, by the way -->
    <user>csc</user>
    <password xhint="room where woz is located It definitily is not '!😈湯🦊🚴'">********</password>
</credentials>
   ```
The goal of the simple use case is to parse out the host, the port, the user, and the passwords hint.
