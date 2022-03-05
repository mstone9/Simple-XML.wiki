The Nested use case is very similar to the basic use case.  The attributes are parsed using the Persister serialization object.  The main difference is the class hierarchy and depth. If one wants to have nested attributes within an XML file, then one would need a class hierarchy that reflects the structure.  Here is a simple example of what I'm trying to say:

```
public class NestedUseCase {
    public static void main(String[] args) {
        Serializer serializer = new Persister();

        try{
            URL url = new URL("https://w1.weather.gov/xml/current_obs/KSTJ.xml");
            BufferedReader in = new BufferedReader(new InputStreamReader(url.openStream()));

            Weather weather = serializer.read(Weather.class, in);
            in.close();


            System.out.println(weather.toString());
        }catch(Exception e){
            System.out.println("Exception: " + e.getMessage());
            System.out.println("Cause: " + e.getCause());
        }
    }
}

@Root(strict = false, name="curent_observation")
class Weather{
    @Attribute
    private double version;

    @Element
    private String credit;
    @Element
    private String credit_URL;
    @Element
    private Image image;
    @Element
    private String location;
    @Element
    private String station_id;
    @Element
    private String observation_time;
    @Element
    private String observation_time_rfc822;
    @Element
    private String weather;
    @Element
    private double temp_f;
    @Element
    private double temp_c;

    public double getVersion(){return version;}
    public String getCredit(){return credit;}
    public String getCredit_URL(){return credit_URL;}
    public String getImageUrl(){return image.getUrl();}
    public String getImageTitle(){return image.getTitle();}
    public String getImageLink(){return image.getLink();}
    public String getLocation(){return location;}
    public String getStation_id(){return station_id;}
    public String getObservation_time(){return observation_time;}
    public String getObservation_time_rfc822(){return observation_time_rfc822;}
    public String getWeather(){return weather;}
    public double getTemp_f(){return temp_f;}
    public double getTemp_c(){return temp_c;}

    @Override
    public String toString(){
        return "Weather{" +
                "version=" + version +
                ", credit='" + credit + '\n' +
                ", credit_URL='" + credit_URL + '\n' +
                ", image=" + image +
                ", location='" + location + '\n' +
                ", station_id='" + station_id + '\n' +
                ", observation_time='" + observation_time + '\n' +
                ", observation_time_rfc822='" + observation_time_rfc822 + '\n' +
                ", weather='" + weather + '\n' +
                ", temp_f=" + temp_f +
                ", temp_c=" + temp_c +
                '}';
    }
}

class Image{
    @Element
    private String url;
    @Element
    private String title;
    @Element
    private String link;

    public String getUrl(){return url;}
    public String getTitle(){return title;}
    public String getLink(){return link;}
}
```

```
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



