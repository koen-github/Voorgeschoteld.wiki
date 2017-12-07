# LiveBusTracking

From the API from NDOVloket, it's possible to retrieve the live bus GPS-coordinates. 
Those coordinate can be obtained using the following link 

tcp://pubsub.besteffort.ndovloket.nl:7658

Use the ZeroMQ protocol and subscribe to the following channel:

/SYNTUS/KV6posinfo

Now you will receive all the live bus locations for all Syntus busses.

For example (one part of a random buslocation):

```
 <KV6posinfo>
        <ONROUTE>
            <dataownercode>SYNTUS</dataownercode>
            <lineplanningnumber>2029</lineplanningnumber>
            <operatingday>2017-12-07</operatingday>
            <journeynumber>22805</journeynumber>
            <reinforcementnumber>0</reinforcementnumber>
            <userstopcode>46120100</userstopcode>
            <passagesequencenumber>0</passagesequencenumber>
            <timestamp>2017-12-07T23:57:25.787+01:00</timestamp>
            <source>VEHICLE</source>
            <vehiclenumber>4042</vehiclenumber>
            <punctuality>115</punctuality>
            <distancesincelastuserstop>960</distancesincelastuserstop>
            <rd-x>206879</rd-x>
            <rd-y>504943</rd-y>
        </ONROUTE>
    </KV6posinfo>
```

# Convert RD-coordinates

Coordinates are in RD-coordinates: https://nl.wikipedia.org/wiki/Rijksdriehoeksco%C3%B6rdinaten
RD-X: 206879
RD-Y: 504943
To convert them into Longitude and Latitude use this tool: https://www.gpscoordinaten.nl/converteer-rd-coordinaten.php


To convert them yourself using code use this script:

https://superruub.wordpress.com/2017/03/30/convert-rd-rijksdriehoek-coordinates-to-google-maps-coordinates/
