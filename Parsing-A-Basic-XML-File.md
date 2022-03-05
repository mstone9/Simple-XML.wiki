The basic XML file program creates a Credentials (super class) and Password class.  The Credentials class stores information pertaining to the credentials information located in the XML file.  The Credentials class stores the host, port, user and password information.  The Password class produces a hint attribute that hints at the password inside of the credentials object. The Main class creates a Serializer object, a File object and a Credentials object.
   
## The XML File To Parse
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

## The Main Line
```Java
public class SimpleUseCase {
    public static void main(String[] args) throws Exception {
        Serializer serializer = new Persister();
        File source = new File("woz.xml");
        Credentials credentials = serializer.read(Credentials.class, source);
        System.out.println(credentials.toString());
    }
}
```
## The Credentials Class

```Java
@Root
class Credentials{


    @Element
    private String host;

    @Element
    private int port;

    @Element
    private String user;

    @Element
    private Password password;

    public Credentials(){
        super();
    }

    public String getHost() {
        return host;
    }

    public int getPort() {
        return port;
    }

    public String getUser() {
        return user;
    }
    public String getPassword(){
        return password.getXhint();
    }

    @Override
    public String toString(){
        return String.format("%s\n%s\n%s\n%s\n",host,port,user,password.getXhint());
    }
}

@Root
class Password{

    @Attribute
    private String xhint;

    public String getXhint(){
        return xhint;
    }
}
```