Welcome to the Simple-XML wiki! The purpose of this wiki is to help developers implement the simple framework into their maven projects, create the constructors in their program, and deserialize the various use cases in XML files.

## How to add Simple Framework to a Maven Project:
Maven is a software tool used for Java project management and build automation. The maven central repository is used to host various projects, which can be referenced and and downloaded using a project descriptor. For more information, see the [Maven](https://maven.apache.org/what-is-maven.html) project home. All of the releases of the Simple Framework are accessed from Maven.

```XML
<dependency>
    <groupId>org.simpleframework</groupId>
    <artifactId>simple-xml</artifactId>
    <version>2.7.1</version>
</dependency>
```

## The Persister
In order to parse data from any file, you need a Persister.  See the Persister class [here](http://simple.sourceforge.net/download/stream/doc/javadoc/org/simpleframework/xml/core/Persister.html).  Through the Persister class functionality, you can both serialize and deserialize an object.  See the basic XML File use case on how to [deserialize](https://github.com/mstone9/Simple-XML/blob/main/src/main/java/edu/missouriwestern/csc346/SimpleUseCase.java) a serialized object.

The Main method reads in the information via an xml file stored in the repository, and not through a URL.  The Main method uses the Serializer class to read the information stored within the XML file, and stores the information in a new Credentials object.  
   
   ```Java
   Serializer serializer = new Persister();
   File source = new File("woz.xml");
   Credentials credentials = serializer.read(Credentials.class, source);
   ```
