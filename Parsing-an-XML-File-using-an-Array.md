Parsing an XML file using an array is a bit more tricky than the previous two examples.  In order to create an array, you must know the various elements/attributes of the data within the XML file.  The arrays store information pertaining to their respective elements with the attributes associated with them.  

[Here](https://github.com/mstone9/Simple-XML/blob/main/src/main/java/edu/missouriwestern/csc346/ArrayUseCase.java) is the use case example for parsing an XML file using an array.  In this example, we create a States class that stores a State object as an arraylist.  Each State object stores information for one individual state, and all of its various attributes.  The [XML file](https://civilserviceusa.github.io/us-states/data/states.xml) can be found here.

States class:

```Java
@Root
class States{
    @ElementList(inline = true)
    private ArrayList<State> states;

    public Object[] getStates(){return states.toArray();}
}
```

State class:
```Java
@Root
class State{

    @Element
    private String state;

    @Element
    private String slug;

    @Element
    private String code;

    @Element
    private String nickname;

    @Element
    private String website;

    @Element
    private String admission_date;

    @Element
    private int admission_number;

    @Element
    private String capital_city;

    @Element
    private String capital_url;

    @Element
    private int population;

    @Element
    private int population_rank;

    @Element
    private String constitution_url;

    @Element
    private String state_flag_url;

    @Element
    private String state_seal_url;

    @Element
    private String map_image_url;

    @Element
    private String landscape_background_url;

    @Element
    private String skyline_background_url;

    @Element(required = false)
    private String twitter_url;

    @Element(required = false)
    private String facebook_url;
```
In order to further explain this, I will zoom in on one state from the array array.  If you look in the XML file, you can find the state of Alabama.  Within the state of Alabama, there are various attributes within, including its date of admission to the union, its capital city, and its population.  One State Object array stores all attributes within the Alabama element.  The parcer then looks at the next state (Alaska), finds its attributes, and stores that in the array array.  Once the parcer reaches the end of the XML file, it no longer creates arrays.  Once the final state's array is created, it then prints out all of the arrays created during the read of the XML file.
