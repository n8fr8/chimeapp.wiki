Welcome to the chimeapp wiki!

## Wind Chime Discovery Protocol

### Scheme

wcdp: or wcdp://

### Parameters

* name
* chimeId
* ssid
* bssid (optional)
* key (optional)
* latitude (optional)
* longitude (optional)
* radius (optional)

* serviceUri
* servicePackage (optional)
* serviceType [web,fdroid,piratebox,librarybox]
* begin
* end

### Examples

wcap:lat=135.2&lon=35.4&begin=0000-00-00T03:00:00Z&end=0000-00-00T05:59:59Z&ssid=librarybox.lan&bssid=24:a4:3c:9e:d2:84&serviceType=fdroid&servicePackage=org.fdroid.fdroid&serviceUri=http%3A%2F%2F192.168.1.1%2Ffdroid%2Frepo%3Ffingerprint%3DB7C2EEFD8DAC7806AF67DFCD92EB18126BC08312A7F2D6F3862E46013C7A6135

wcap:ssid=librarybox.lan&bssid=24:a4:3c:9e:d2:84&serviceType=fdroid&serviceUri=http%3A%2F%2Flibrarybox.lan%2Ffdroid%2Frepo%3Ffingerprint%3DB7C2EEFD8DAC7806AF67DFCD92EB18126BC08312A7F2D6F3862E46013C7A6135

wcap:ssid=piratebox&serviceType=chat&serviceUri=http%3A%2F%2F192.168.1.1%2Fchat



****
## KML sample with WCDP

&lt;?xml version="1.0" encoding="UTF-8"?&gt; 
&lt;kml xmlns="http://earth.google.com/kml/2.0"&gt; &lt;Document&gt;
&lt;Placemark&gt; 
 &lt;name&gt;Weekly Cafe&lt;/name&gt; 
 &lt;TimeSpan&gt; 
  &lt;begin&gt;0000-00-00T03:00:00Z&lt;/begin&gt;
  &lt;end&gt;0000-00-00T05:59:59Z&lt;/end&gt;
 &lt;/TimeSpan&gt;
 &lt;description&gt;wcap:ssid=librarybox.lan&amp;bssid=24:a4:3c:9e:d2:84&amp;serviceType=fdroid&amp;serviceUri=http%3A%2F%2Flibrarybox.lan%2Ffdroid%2Frepo%3Ffingerprint%3DB7C2EEFD8DAC7806AF67DFCD92EB18126BC08312A7F2D6F3862E46013C7A6135&lt;/description&gt;
 &lt;Polygon&gt;   
  &lt;altitudeMode&gt;absolute&lt;/altitudeMode&gt;
  &lt;outerBoundaryIs&gt;  &lt;LinearRing&gt;
  &lt;coordinates&gt;
   135.2, 35.4, 0. 
   135.4, 35.6, 10000.
   135.2, 35.6, 5000.
   135.2, 35.4, 0. 
  &lt;/coordinates&gt;
 &lt;/LinearRing&gt; &lt;/outerBoundaryIs&gt; &lt;/Polygon&gt;
&lt;/Placemark&gt;
&lt;/Document&gt; &lt;/kml&gt;
