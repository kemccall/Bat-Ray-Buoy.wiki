Welcome to the Bat-Ray-Buoy- wiki!

The small concrete viewing platform near [Wind River Building D on the Encinal Basin](https://www.google.com/maps/@37.7811399,-122.2592186,16.04z) provides an ideal area for [bat ray](https://en.wikipedia.org/wiki/Bat_ray) viewing under certain conditions. This is due to it's overhanging walkway combined with the shallow slope of the seabed in that area.The best viewing requires the following two conditions:
* The tide is within a certain range
* The water is fairly clear

Condition #1 is readily obtainable from tide charts and empirical data. Tide chart data for a year in advance is available online (Alameda, CA  StationId: 9414750 here https://www.usharbors.com/harbor/california/alameda-ca/tides/#monthly-tide-chart). Or, tides can be calculated on the Arduino.  My observations indicate tides of over +3 ft are good, although more observations may refine this.

Condition #2 can be determined with a turbidity sensor. Commercial turbidimeters are very expensive. We'll use a sensor from a household dishwasher for $5.

Goal

Build and deploy a buoy in Encinal basin behind building D. The buoy will contain a sensor to measure the clarity (turbidity) of the water and network the data to a host computer. Tidal and turbidity data will be compared with shadow information and presented to the user on a mobile device. Tthis would entail using the Intel Arduino 101 and an Arduino GSM shield.

This could provide an interesting service to Alameda and beyond, possibly garnering publicity for Wind River. Personally,  I have on several occasions brought my kids in the hopes of seeing bat rays, only to be thwarted by the conditions.

Expansion of the initial sensing could include things such as salinity, dissolved oxygen, electrical conductivity, temperature etc. Possibly becoming part of the Data Buoy Coop Panel community (part of the Joint Technical Commission for Oceanography and Marine Meteorology) in supplying beneficial scientific data.
 
Challenges

The IoT challenges will be interesting, encompassing all the issues of remote sensors in addition to demanding physical and mechanical issues.

Waterproof buoy housing
Remote sensor issues such as:
            networking
            power consumption and power source (battery, solar)
            access and maintenance issues
    
Buoy regulations (the only things I've found regarding buoys seem to be about Private Aids to Navigation), while I don't think there will be an issue with a buoy in the basin, this needs investigation. Update - l contacted the Coast Guard and was referred to a Lt. Medina, Waterways Management, 415-399-7443. Left a voice mail 3/8 1:37

Team

    Ken McCall
    Chandrasekhar Pachiappan

![](https://github.com/kemccall/Bat-Ray-Buoy/blob/master/BRB%20enclosure.jpg)