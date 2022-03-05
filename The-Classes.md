```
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