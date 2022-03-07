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

## Elements Within XML File
We need to explain how the Persister reads and stores elements within an XML file.  You need to create a class that lays out what the elements are.  You do this by creating a @Root tag before defining your class, and creating @Element tags before each of your variables.  Here's an example:

```Java
@Root
class State{

    //We grab the state element
    @Element
    private String state;

    //We grab the slug element
    @Element
    private String slug;

    //We grab the code element
    @Element
    private String code;

    //We grab the nickname element
    @Element
    private String nickname;
```
The Root State class corresponds with the initial state tag within each state in the XML file.  The Elements within the State class correspond to the elements within the XML file.  The Element private String state, slug, code and nickname corresponds to the tag state, slug, code and nickname in the XML file.  The @Element and @Root tags are built-in with the org.simpleframwork.xml library.

```XML
<state>
    <state>Alabama</state>
    <slug>alabama</slug>
    <code>AL</code>
    <nickname>Yellowhammer State</nickname>
```

Here's an example of creating a Persister to read an XML file.  The method uses the Serializer class to read the information stored within the XML file, and stores the information in a Credentials object.  
   
   ```Java
   Serializer serializer = new Persister();
   File source = new File("woz.xml");
   Credentials credentials = serializer.read(Credentials.class, source);
   ```
