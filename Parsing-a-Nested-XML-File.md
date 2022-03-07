The Nested use case is very similar to the basic use case.  The elements are parsed using the Persister serialization object.  The main difference is the class hierarchy. If one wants to have nested attributes within an XML file, then one would need a class hierarchy that reflects the structure.  [Here](https://github.com/mstone9/Simple-XML/blob/main/src/main/java/edu/missouriwestern/csc346/NestedUseCase.java) is an example of deserializing a nested XML file.  




Here is the data from the XML file we are trying to read from:
## XML File
```XML
<?xml version="1.0" encoding="ISO-8859-1"?> 
<?xml-stylesheet href="latest_ob.xsl" type="text/xsl"?>
<current_observation version="1.0"
	 xmlns:xsd="http://www.w3.org/2001/XMLSchema"
	 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	 xsi:noNamespaceSchemaLocation="http://www.weather.gov/view/current_observation.xsd">
	<credit>NOAA's National Weather Service</credit>
	<credit_URL>https://weather.gov/</credit_URL>
	<image>
		<url>https://weather.gov/images/xml_logo.gif</url>
		<title>NOAA's National Weather Service</title>
		<link>https://www.weather.gov</link>
	</image>
	<suggested_pickup>15 minutes after the hour</suggested_pickup>
	<suggested_pickup_period>60</suggested_pickup_period>
	<location>St. Joseph, Rosecrans Memorial Airport, MO</location>
	<station_id>KSTJ</station_id>
	<latitude>39.76806</latitude>
	<longitude>-94.90917</longitude>
	<observation_time>Last Updated on Mar 4 2022, 8:53 pm CST</observation_time>
        <observation_time_rfc822>Fri, 04 Mar 2022 20:53:00 -0600</observation_time_rfc822>
	<weather>Fair</weather>
	<temperature_string>60.0 F (15.6 C)</temperature_string>
	<temp_f>60.0</temp_f>
	<temp_c>15.6</temp_c>
	<relative_humidity>50</relative_humidity>
	<wind_string>South at 12.7 MPH (11 KT)</wind_string>
	<wind_dir>South</wind_dir>
	<wind_degrees>170</wind_degrees>
	<wind_mph>12.7</wind_mph>
	<wind_kt>11</wind_kt>
	<pressure_string>1010.5 mb</pressure_string>
	<pressure_mb>1010.5</pressure_mb>
	<pressure_in>29.84</pressure_in>
	<dewpoint_string>41.0 F (5.0 C)</dewpoint_string>
	<dewpoint_f>41.0</dewpoint_f>
	<dewpoint_c>5.0</dewpoint_c>
	<windchill_string>58 F (14 C)</windchill_string>
      	<windchill_f>58</windchill_f>
      	<windchill_c>14</windchill_c>
	<visibility_mi>10.00</visibility_mi>
 	<icon_url_base>https://forecast.weather.gov/images/wtf/small/</icon_url_base>
	<two_day_history_url>https://www.weather.gov/data/obhistory/KSTJ.html</two_day_history_url>
	<icon_url_name>nskc.png</icon_url_name>
	<ob_url>https://www.weather.gov/data/METAR/KSTJ.1.txt</ob_url>
	<disclaimer_url>https://www.weather.gov/disclaimer.html</disclaimer_url>
	<copyright_url>https://www.weather.gov/disclaimer.html</copyright_url>
	<privacy_policy_url>https://www.weather.gov/notice.html</privacy_policy_url>
</current_observation>
```

If you noticed, there is only one nested element within the XML file:

## Nested XML Elements
```XML
<image>
	<url>https://weather.gov/images/xml_logo.gif</url>
	<title>NOAA's National Weather Service</title>
	<link>https://www.weather.gov</link>
</image>
```

You must create an additional class to read the image information.  This bit of code from the example program lays out the additional class needed:

## Image Class
```Java

/**
 * This class serves to grab the various nested elements from the image element.
 */
class Image{

    //We grab the url element
    @Element
    private String url;

    //We grab the title element
    @Element
    private String title;

    //We grab the link element
    @Element
    private String link;

    //We set getters for each variable in the object.
    public String getUrl(){return url;}

    public String getTitle(){return title;}

    public String getLink(){return link;}
}//End of Image.class
```

Like the basic XML file example, we need a class that reads in the different elements from the XML file:

## Weather Class:

```Java
@Root(strict = false, name="current_observation")
class Weather{

    //We grab the version attribute from the root.
    @Attribute
    private double version;

    //We grab the credit element
    @Element
    private String credit;

    //We grab the credit_URL element
    @Element
    private String credit_URL;

    //We grab the image element, which will be given its own object.
    @Element
    private Image image;

    //We grab the location element
    @Element
    private String location;

    //We grab the station_id element
    @Element
    private String station_id;

    //We grab the observation_time
    @Element
    private String observation_time;

    //We grab the observation_time_rfc822
    @Element
    private String observation_time_rfc822;

    //We grab the weather element
    @Element
    private String weather;

    //We grab the temp_f element
    @Element
    private double temp_f;

    //We grab the temp_c element
    @Element
    private double temp_c;

```
In this example, we read the data from XML using an actual webpage:

## Main Method 
```Java
public class NestedUseCase {
    public static void main(String[] args) {
        //We start off by creating a Persister.
        Serializer serializer = new Persister();

        try{
            //We create a URL object and have it as the URL we want to grab from.
            URL url = new URL("https://w1.weather.gov/xml/current_obs/KSTJ.xml");

            //We then use a BufferedReader open the URL stream and grab the XML file from the URL.
            BufferedReader in = new BufferedReader(new InputStreamReader(url.openStream()));

            //We then create the Weather object and use the serializer to read the BufferedReader and convert
            //the incoming XML file to the Weather object.
            Weather weather = serializer.read(Weather.class, in);
            in.close();

            System.out.println(weather.toString());
        }catch(Exception e){
            //In case we are unable to grab the URL, we then have to have an exception.
            System.out.println("Exception: " + e.getMessage());
            System.out.println("Cause: " + e.getCause());
            System.exit(1);
        }
    }
}
```