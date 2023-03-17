# Data Formats

This page is a full description of all dataformats that are supported by k3b-geoHelper.

<a name='toc'>Data Formats Table of content</a>

* Introduction
	* [region of the world](data#region)
	* [point-of-interest](data#marker)
* [dataformats](data#dataformats)
	* [Geo uri](data#geo)
	* [gpx-1.0, gpx-1.1 and gpz](data#gpx)
	* [kml-2.2 and kmz](data#kml)
	* [wikimedia](data#wikimedia) that is used by web-apis of wikipedia and wikivoyage
	* [poi and poz](data#poi)
* [Data Fields](data#data)
	* [ll=lat,lon](data#ll) : Latitude(north), Longitude(east)
	* [n=name](data#n) : name, title or caption of the point
	* [d=description](data#d) : Information about the point.
	* [z=zoomLevel](data#z) : how much detail should be shown
	* [z2=ZoomMax](data#z2) : (not used yet. reserved for zoom intervalls)
	* [link](data#link) : url pointing to additional informations
	* [s=symbol](data#s) : symbol-id or url pointing to a symbol, preview-image, icon
	* [id=id](data#id) : unique number or value identifying the point.
	* [t=time](data#t) : that relates to the point
	* [geoUri](data#geoUri) : (xml only) contains info in geo-uri or various http(s)-geo-url formats
	* [infer=1](data#infer) : (xml with geoUri only) try to infer lat,lon and name from description

## Introduction

k3b-geoHelper's main purpose is to handle points and regions of the world that can be shown in a map.

A **<a name='region'>region of the world</a>** usually has a

* geographic coordinate that defines the center of the region as [latitude-north and longitude-east](data#ll).
* [zoomlevel](data#z) that defines how big the visible part of the world is. With zoomlevel 1 you can see all continents. With zoomlevel 6 you see one country. With zoomlevel 13 you will see streets.
* optionally a [name](data#n) that can become a title of a bookmark.

A **<a name='marker'>point-of-interest</a>** or poi-marker usually has a

* geographic coordinate in the map as [latitude-north and longitude-east](data#ll)
* optionally a [description](data#d) some plain or html text describing the point-of-interest.
* optionally a [name](data#n) of the point-of-interest.
* optionally a [link](data#link) with a url pointing to additional informations. 
* optionally a [symbol](data#s) with a png or jpg icon url belonging to the point-of-interest.

There are several possible <a name='formats'>dataformats</a> that k3b-geoHelper can handle:

* [geo uri](data#geo)-s
* [gpx-1.0](data#gpx10) , [gpx-1.1](data#gpx) and [gpz](data#gpx) files or urls.
* [kml-2.2](data#kml) and [kmz](data#kml) files or urls that are used by google
* [wikimedia](data#wikimedia) that is used by web-apis of wikipedia and wikivoyage
* [poi](data#poi) and [poz](data#poi) files or urls, k3b-s internal xml format

Here is a short introduction of the supported formats. You can find a more detailed description in the [fields section](data#data).

### <a name='geo'>Geo uri</a> with k3b-s extensions

A [geo uri](http://tools.ietf.org/html/draft-mayrhofer-geo-uri-00) describes a [visible region](data#region) to display or a [geografic point of interest](data#marker)

In general a geo uri looks like this

* geo:lat,lon?q=(name)&z=zoomLevel&z2=ZoomMax&link=link&s=symbol&d=description&id=id&t=time
* geo:0,0?q=lat,lon(name)&z=zoomLevel&z2=zoomMax&link=link&s=symbol&d=description&id=id&t=time

Example:

* geo:0,0?q=52.366667,9.716667(Hannover)

The same way as a webbrowser can interprete a url like *http://github.com/* android apps and the k3b-geoHelper library
can interprete [geo:0,0?q=52.366667,9.716667(Hannover)](geo:0,0?q=52.366667,9.716667(Hannover)) .

Since k3b-geoHelper needs more than the current [geo uri standard defines](http://tools.ietf.org/html/draft-mayrhofer-geo-uri-00)
there are some k3b-geoHelper-specific additions to the format. For a complete list see [fields section](data#data).

**Note:** uri field content

* it **can** be url-encoded, but it is not neccessary.
* it **must** be url-encoded if the field contain url-special-chars **?** or **&**

Examples that the lib can parse:

* geo:...&d=hello+world&...and
* geo:...&d=hello%20world&.. are valid geo uris while
* geo:...&d=hello world&...is not a valid uri but k3b-geoHelper understands it.

Note: Currently GoogleMaps for android supports "geo:0,0?q=52.366667,9.716667(Hannover)" but not "geo:52.366667,9.716667?q=(Hannover)"

* java api
  * interface [IGeoPointInfo](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/IGeoPointInfo.html)
  * class [GeoPointDto](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/GeoPointDto.html) implements [IGeoPointInfo](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/IGeoPointInfo.html)
  * [de.k3b.geo.api.IGeoPointInfo GeoUri#fromUri(java.lang.String)](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/io/GeoUri.html#fromUri(java.lang.String))
  * [java.lang.String GeoUri#toUriString(de.k3b.geo.api.IGeoPointInfo)](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/io/GeoUri.html#toUriString(de.k3b.geo.api.IGeoPointInfo))


See also: gero-uri junit-tests

* /k3b-geoHelper/src/test/java/de.k3b.geo.io.[GeoUriTests.java](https://github.com/k3b/k3b-geoHelper/blob/master/k3b-geoHelper/src/test/java/de/k3b/geo/io/GeoUriTests.java)

### <a name='gpx'>gpx-1.0 and gpx-1.1</a> xml file format

[gpx-1.0](http://www.topografix.com/GPX/1/0/) and [gpx-1.1](http://www.topografix.com/GPX/1/1/) is a
standard xml fileformat to describe one ore more [geografic points of interest](data#marker).

**gpz** or **.gpx.zip** means gpx in zip file that may also contain the referenced [Symbol images](#s). The Zip structure is inspired by the [kmz](https://developers.google.com/kml/documentation/kmzarchives) zip format.

In general gpx xml looks like this:

* &lt;gpx version="1.0" ...>&lt;wpt lat="lat" lon="lon">&lt;name>name&lt;/name>....&lt;/wpt>&lt;/gpx>
* &lt;gpx version="1.1" ...>&lt;trk>&lt;trkseg>&lt;trkpt lat="lat" lon="lon">&lt;name>name&lt;/name>....

k3b-geoHelper will extract a poi-marker for every gpx **wpt** or **trkpt** element.
For a complete list see [fields section](data#data).

See also gpx junit-regression-testdata

* /k3b-geoHelper/src/test/resources/de/k3b/geo/io/regressionTests/[gpx10.gpx](https://github.com/k3b/k3b-geoHelper/blob/master/k3b-geoHelper/src/test/resources/de/k3b/geo/io/regressionTests/gpx10.gpx) and
* /k3b-geoHelper/src/test/resources/de/k3b/geo/io/regressionTests/[gpx11.gpx](https://github.com/k3b/k3b-geoHelper/blob/master/k3b-geoHelper/src/test/resources/de/k3b/geo/io/regressionTests/gpx11.gpx)

### <a name='kml'>kml-2.2</a> xml file format

[kml](https://developers.google.com/kml/documentation/kmlreference?csw=1) is the xml fileformat that
is used by google. 

[.kmz](https://developers.google.com/kml/documentation/kmzarchives) or **.kml.zip** means kml in zip file that may also contain the referenced [Symbol images](#s).

In general kml looks like this

* &lt;kml>...&lt;Placemark>...&lt;coordinates>lon,lat&lt;/coordinates>...&lt;name>name&lt;/name>....&lt;/kml>

k3b-geoHelper will extract a poi-marker for every kml **Placemark** element.

For a complete list see [fields section](data#data).

See also kml junit-regression-testdata

* /k3b-geoHelper/src/test/resources/de/k3b/geo/io/regressionTests/[kml22.kml](https://github.com/k3b/k3b-geoHelper/blob/master/k3b-geoHelper/src/test/resources/de/k3b/geo/io/regressionTests/kml22.kml).

### <a name='wikimedia'>wikimedia web-api-xml</a> file format

This is the xml fileformat that
is used by the web-apis of wikimedia, [wikipedia, wikivoyage,](https://en.wikipedia.org/w/api.php) ... .

Example: this query asks the german wikivoyage.org for entries around "Las Palmas, Gran Canaria"

* https://de.wikivoyage.org/w/api.php?action=query&format=xml&prop=coordinates|info|pageimages|extracts&inprop=url&piprop=thumbnail&generator=geosearch&ggscoord=28.12722|-15.43139&ggsradius=10000&ggslimit=5&pilimit=5&exsentences=2&explaintext&exintro

In general wikimedia looks like this

	<api ...><query><pages>
		<page pageid='7445' title='Las_Palmas' touched='2015-02-10T08:04:45Z' fullurl='https://de.wikivoyage.org/wiki/Las_Palmas'>
			<coordinates><co lat='52' lon='9'/></coordinates>
			<thumbnail source='theIconUrl' width='50' height='38'/>
		</page>
	</pages></query></api>

---

Wikidata is slightly different 

Example: this query asks wikidata.org for entries around the greek island of "Rhodos"

* https://www.wikidata.org/w/api.php?action=query&format=xml&prop=entityterms|coordinates|info&inprop=url&generator=geosearch&ggscoord=36.45284|28.22016&ggsradius=10000&ggslimit=25

The answer looks like this

	<api ...><query><pages>
		<page _idx="34777" pageid="34777" ns="0" title="Q31833" ... >
			<entityterms>
				<label>
					<term>Aquarium of Rhodes</term>
				</label>
				<description>
					<term>
					research centre, aquarium and museum in Rhodes, Greece
					</term>
				</description>
			</entityterms>
			<coordinates>
				<co lat="36.4571" lon="28.2207" primary="" globe="earth"/>
			</coordinates>
		</page>
	</pages></query></api>

---

k3b-geoHelper will extract a poi-marker for every **page** element.

For a complete list see [fields section](data#data).

See also wikimedia junit-regression-testdata

* /k3b-geoHelper/src/test/resources/de/k3b/geo/io/regressionTests/[wikimedia.poi](https://github.com/k3b/k3b-geoHelper/blob/master/k3b-geoHelper/src/test/resources/de/k3b/geo/io/regressionTests/wikimedia.poi).

### k3b-s internal <a name='poi'>poi</a> xml format

The k3b-geoHelper internally uses its own **poi xml format** to define a [visible region](data#region) and to describe [poi-marker details](data#marker).

**.poz** or **.poi.zip** means poi in zip file that may also contain the referenced [Symbol images](#s). The Zip structure is inspired by the [kmz](https://developers.google.com/kml/documentation/kmzarchives) zip format. 

Most [geo uri](data#geo) parameters correspond to a xml-attribute with the same name.

In general poi looks like this

* &lt;poi ll='lat,lon' n='name' z='zoomLevel' z2='zoomMax' link='link' s='symbol' d='description' id='id' t='time' geoUri='geoUri' />

k3b-geoHelper will create a poi-marker for every **poi** element.
For a complete list see [fields section](data#data).

See also poi junit-regression-testdata

* /k3b-geoHelper/src/test/resources/de/k3b/geo/io/regressionTests/[poi.xml](https://github.com/k3b/k3b-geoHelper/blob/master/k3b-geoHelper/src/test/resources/de/k3b/geo/io/regressionTests/poi.xml).

## <a name='data'>Data Fields</a>

This paragraph lists the fields currently supported by k3b-geoHelper.

* java 
  * interface [IGeoPointInfo](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/IGeoPointInfo.html)
  * class [GeoPointDto](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/GeoPointDto.html) implements [IGeoPointInfo](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/IGeoPointInfo.html)

It contains an example for each [dataformat](data#dataformats) that supports the current field.

### <a name='ll'>ll=lat,lon : Latitude(north), Longitude(east)</a>
* [geo:](data#geo)179.345,-86.7890123?...
* [geo:](data#geo)0,0?q=179.345,-86.7890123&...
* [&lt;gpx](data#gpx) version="1.0" >...&lt;wpt lat="179.345" lon="-86.7890123">...
* [&lt;gpx](data#gpx) version="1.1" >...&lt;trkpt lat="179.345" lon="-86.7890123">...
* [&lt;kml](data#kml)>...&lt;coordinates>-86.7890123,179.345&lt;/coordinates>...
* [wikimedia: &lt;page](data#wikimedia)...&lt;co lat="-86.7890123" lon="179.345"/> ...
* [&lt;poi](data#poi) ll='179.345,-86.7890123' ... />
* java 
  * [double IGeoPointInfo#getLatitude()](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/IGeoPointInfo.html#getLatitude())
  * [double IGeoPointInfo#getLongitude()](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/IGeoPointInfo.html#getLongitude())
  * [GeoPointDto#setLatitude(double)](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/GeoPointDto.html#setLatitude(double))
  * [GeoPointDto#setLongitude(double)](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/GeoPointDto.html#setLongitude(double))

This field is used to define

* map´s [visible region](data#region)
* a map´s bookmark
* a [point-of-interest](data#marker) in a map.

note: GoogleMaps on android only understands "[geo:](data#geo)0,0?q=..."

### <a name='n'>n=name : name, title or caption of the point</a>
* [geo:](data#geo)0,0?q=(Name of the point)&...
* [geo:](data#geo)0,0?q=(Name+of+the+point)&...
* [geo:](data#geo)0,0?q=179.345,-86.7890123(Name of the point)&...
* [geo:](data#geo)?...&n=Name of the point&...
* [geo:](data#geo)?...&n=Name+of+the+point&...
* [geo:](data#geo)?...&n=Name%20of%20the%20point&...
* [&lt;gpx](data#gpx)>...&lt;name>name&lt;/name>...
* [&lt;kml](data#kml)>...&lt;name>name&lt;/name>...
* [wikimedia: &lt;page](data#wikimedia) title='name' ...> ... 
* [wikidata: ](data#wikimedia)&lt;page>&lt;entityterms>&lt;label>&lt;term>name&lt;/term>...
* [&lt;poi](data#poi) n='Name of the point' ... />
* java 
  * [java.lang.String IGeoPointInfo#getName()](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/IGeoPointInfo.html#getName())
  * [GeoPointDto#setName(java.lang.String)](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/GeoPointDto.html#setName(java.lang.String))

This field is used to define

* a [bookmark](data#region) in a map
* a [point-of-interest](data#marker) to be displayed as the title of the map's bubble.

note: GoogleMaps on android only understands "[geo:](data#geo)0,0?q=179.345,-86.7890123(Name of the point)"

### <a name='d'>d=description : Information about the point</a>.
* [geo:](data#geo)...&d=Some Text that describes the point&...
* [geo:](data#geo)...&d=Some+Text+that*describes+the+point&...
* [geo:](data#geo)...&d=Some%20Text%20that%20describes%20the%20point&...
* [&lt;gpx](data#gpx)>...&lt;description>Some Text that describes the point&lt;/description>...
* [&lt;kml](data#kml)>...&lt;description>Some Text that describes the point&lt;/description>...
* [wikimedia: &lt;page](data#wikimedia)>...&lt;extract>Some Text that describes the point&lt;/extract>...
* [wikidata: ](data#wikimedia)&lt;page>&lt;entityterms>&lt;description>&lt;term>Some Text that describes the point&lt;/term>...
* [&lt;poi](data#poi) d='Some Text that describes the point' ... />
* [&lt;poi](data#poi) >&lt;d>Some Text that describes the point&lt;/d>&lt;/poi>

* java 
  * [java.lang.String IGeoPointInfo#getDescription()](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/IGeoPointInfo.html#getDescription())
  * [GeoPointDto#setDescription(java.lang.String)](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/GeoPointDto.html#setDescription(java.lang.String))

This field is used to define

* a [point-of-interest](data#marker) to be displayed as the main text of the map's bubble.

### <a name='z'>z=zoomLevel : how much detail should be shown</a>
* [geo:](data#geo)...&z=8&...
* [&lt;poi](data#poi) z='8' ... />
* java 
  * [int IGeoPointInfo#getZoomMin()](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/IGeoPointInfo.html#getZoomMin())
  * [GeoPointDto#setZoomMin(int)](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/GeoPointDto.html#setZoomMin(int))
  * [IGeoPointInfo#NO_ZOOM](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/IGeoPointInfo.html#NO_ZOOM)

Value 0..18 or -1 if there is no value

* 1=World
* 3=Continent (ie Africa)
* 6=Country (ie Germany)
* 18=MostDetailed.
* -1=no zoomlevel

This field is used to define

* the [visible region](data#region) as the map's zoomlevel and bookmark's zoomlevel

### <a name='z2'>z2=ZoomMax</a> : (not used yet. reserved for zoom intervalls)
* [geo:](data#geo)...&z=8&z2=12...
* [&lt;poi](data#poi) z='8' z2='12' ... />
* java 
  * [int IGeoPointInfo#getZoomMax()](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/IGeoPointInfo.html#getZoomMax())
  * [GeoPointDto#setZoomMax(int)](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/GeoPointDto.html#setZoomMax(int))
  * [IGeoPointInfo#NO_ZOOM](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/IGeoPointInfo.html#NO_ZOOM)

### <a name='link'>link=link : url pointing to additional informations</a>
* [geo:](data#geo)...&link=https://link/to/some/page.htm&...
* [&lt;gpx](data#gpx) version="1.0" >...&lt;url>https://link/to/some/page.htm &lt;/url>...
* [&lt;gpx](data#gpx) version="1.1" >...&lt;link href='https://link/to/some/page.htm' />...
* [&lt;kml](data#kml)>...&lt;atom:link href='https://link/to/some/page.htm' />...
* [wikimedia: &lt;page](data#wikimedia) fullurl='https://link/to/some/page.htm' ...>... 
* [&lt;poi](data#poi) link='file://sdcard/copy/test.htm' ... />
* java 
  * [java.lang.String IGeoPointInfo#getLink()](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/IGeoPointInfo.html#getLink())
  * [GeoPointDto#setLink(java.lang.String)](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/GeoPointDto.html#setLink(java.lang.String))

any kind of url is possible. ie:

* http: and https:  for internet links
* file: for local files
* content: android specific content uri (ie for media items)
* intent: url to android specific activity
* [geo:](data#geo) url to a point in an other map/zoomlevel

This field is used to define

* a [point-of-interest](data#marker) as the link button in the map's bubble.

### <a name='s'>s=symbol : symbol-id or url pointing to a symbol, preview-image, icon</a>
* [geo:](data#geo)...&s=https://link/to/some/image.png&...
* [&lt;gpx](data#gpx)>...&lt;sym>https://link/to/some/image.png &lt;/sym>...
* [&lt;kml](data#kml)>...&lt;Style>...&lt;Icon>&lt;href>https://link/to/some/image.png &lt;/href>...
* [wikimedia: &lt;page](data#wikimedia) ...>&lt;thumbnail source="https://link/to/some/image.png" />... 
* [&lt;poi](data#poi) s='file://sdcard/copy/test.jpg' ... />

* java 
  * [java.lang.String IGeoPointInfo#getSymbol()](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/IGeoPointInfo.html#getSymbol())
  * [GeoPointDto#setSymbol(java.lang.String)](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/GeoPointDto.html#setSymbol(java.lang.String))

any kind of url is possible.

If the symbol contains a colon ":" it is interpreted as a url. else as an id.

### <a name='id'>id=id : unique number or value identifying the point</a>.
* [geo:](data#geo)...&id=42&...
* [wikimedia: &lt;page](data#wikimedia) pageid='42' ...> ... 
* [&lt;poi](data#poi) id='x97' ... />
* [&lt;poi](data#poi) ... >&lt;id>x97&lt;/id></poi>
* java 
  * [java.lang.String IGeoPointInfo#getId()](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/IGeoPointInfo.html#getId())
  * [GeoPointDto#setId(java.lang.String)](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/GeoPointDto.html#setId(java.lang.String))

Note: In the sample files for the automated /k3b-geoHelper/src/test/resources/de/k3b/geo/io/[regressionTests/](https://github.com/k3b/k3b-geoHelper/blob/master/k3b-geoHelper/src/test/resources/de/k3b/geo/io/regressionTests/) 
the id attribute contain the expected parsing result in [geo:-uri](data#geo) format.

### <a name='t'>t=time : that relates to the point</a>
* [geo:](data#geo)...&t=2015-02-10T08:04:45Z&...
* [&lt;gpx](data#gpx)>...&lt;time>2015-02-10T08:04:45.000Z&lt;/time>...
* [&lt;kml](data#kml)>...&lt;when>2015-02-10T08:04:45.000Z&lt;/when>...
* [wikimedia: &lt;page](data#wikimedia) touched='2015-02-10T08:04:45.000Z' ...> ... 
* [&lt;poi](data#poi) t='2015-02-10T08:04:45Z' ... />
* java 
  * [java.util.Date IGeoPointInfo#getTimeOfMeasurement()](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/IGeoPointInfo.html#getTimeOfMeasurement())
  * [GeoPointDto#setTimeOfMeasurement(java.util.Date)](http://static.javadoc.io/com.github.k3b/k3b-geoHelper/1.1.5/de/k3b/geo/api/GeoPointDto.html#setTimeOfMeasurement(java.util.Date))

time is in [iso date format ISO8601](https://en.wikipedia.org/wiki/ISO_8601).

example: if the poi represents a foto then the time corresponds to "when the photo was taken".

For a list of different supported time formats see : time-parser junit-tests

* /k3b-geoHelper/src/test/java/de.k3b.util/[IsoDateTimeParserTests.java](https://github.com/k3b/k3b-geoHelper/blob/master/k3b-geoHelper/src/test/java/de/k3b/util/IsoDateTimeParserTests.java)

### <a name='geoUri'>geoUri=geoUri : (xml only) contains info in geo-uri or various http(s)-geo-url formats</a>
* [&lt;poi](data#poi) geoUri='geo:0,0?q=179.345,-86.7890123(Name of the point)' />
* varios http(s)-url-formats for maps.google.com, www.openstreetmap.org, www.here.com, www.yandex.com
  * For examples see junit-regression-testdata at /k3b-geoHelper/src/test/resources/de/k3b/geo/io/regressionTests/[https-mapservice-urls.xml](https://github.com/k3b/k3b-geoHelper/blob/master/k3b-geoHelper/src/test/resources/de/k3b/geo/io/regressionTests/https-mapservice-urls.xml) 

This way you can use [geo uris](data#geo) in xml.

Note: Since **"&"** has a special meaning in xml it must be escaped using **"& amp;"**

### <a name='infer'>infer=1 : (xml with geoUri only) try to infer lat,lon and name from description</a>
* [&lt;poi](data#poi) geoUri='geo:?d=Text containing (Name of the point) with a loc 179.345,-86.7890123' />

the uri parser can try to find [name](data#n) and [LatLon](data#ll) from other fields this way.

