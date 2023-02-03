# Android Geo aware apps

This page lists android apps that support **geografic coordinates** (a.k.a. geo-uri-s). 

* **geo-clients** can ask other android service apps to view/send geo data by sending VIEW or SEND with a geo-uri
* **geo-services** can respond to geo-uri-s send by a geo-client.

## geo-clients ##

A Geo-Client can select a geografic coordinate  and ask a Geo-Service to do something with it.

* [OsmAnd](https://github.com/osmandapp/Osmand) navigation app: select a coordinate in the map and share/view it.
  * long-press in the map will create a marker. 
  * select the newly created marker
  * press the share symbol. 
  * Select "geo:"
  * => a list of geo-apps is shown
* [c:geo](http://www.cgeo.org/) geo caching app: select a geo-cache and share/view what is close to it.
  * open a geo-cache
  * select menu navigate
  * select other external app
  * => a list of geo-apps is shown
* [A Photo Manager/Map](https://github.com/k3b/APhotoManager) a gallery for local photos: Select a photo with exif-geo infos and share/view what is close to it.
  * (multi-)select a photo in gallery / image-detail or mapview
  * Select Menu "More ..."
  * Select "View in external geo app"
  * => a list of geo-apps is shown
* [Acastus Photon](https://github.com/gjedeer/Acastus) translates a postal adress to a geographic cordinate that can be shown in a map.
* [LocationShare](https://github.com/pR0Ps/LocationShare) share your current location.
* [OpenLinkWith](https://github.com/tasomaniac/OpenLinkWith) Open the current webpage in a browser in another app! Translates for example google maps https urls to geo: urls
* [AndroidGeo2ArticlesMap show wikipedia articles in map](https://github.com/k3b/AndroidGeo2ArticlesMap): Find articles from wikipedia/wikivoyage near given geographic location to be displayed in an interactive map through a generated kmz file that can be displayed via [LocationMapViewer](https://github.com/k3b/LocationMapViewer)

## geo-services ##

A Geo-Service receives a geografic coordinate from a Geo-Client and does something with it.

* [OsmAnd](https://github.com/osmandapp/Osmand) navigation app: display a map near the selected coordinate.
  * support to view geo: and http-online-mapservices (i.e. http://maps.google.com)
* [c:geo](http://www.cgeo.org/) geo caching app: 
  * create a Waypoint or a user defined cache location
  * show geocaches nearby
* Google Maps app: display a map near the selected coordinate.
  * support to view geo: and http-online-mapservices (i.e. http://maps.google.com)
* [LocationMapViewer](https://github.com/k3b/LocationMapViewer) show map near selected geo-uri (using [k3b-geoHelper lib](https://github.com/k3b/k3b-geoHelper/)).
  * support pick geo:
  * [#10: support to view http-online-mapservices (i.e. http://maps.google.com)](https://github.com/k3b/LocationMapViewer/issues/10)
* [A Photo Map](https://github.com/k3b/APhotoManager) show a map with markers for local photos near the geo-uri(using [k3b-geoHelper lib](https://github.com/k3b/k3b-geoHelper/)).
  * support pick geo:
  * [#58: support to view http-online-mapservices (i.e. http://maps.google.com)](https://github.com/k3b/APhotoManager/issues/58)
* [wikijourney](https://github.com/wikijourney/wikijourney_app) show Wikipedia- and Wikivoyage-articles near selected geo-uri(using [k3b-geoHelper lib](https://github.com/k3b/k3b-geoHelper/)).
* [Acastus Photon](https://github.com/gjedeer/Acastus) translates a postal adress to a geographic cordinate that can be shown in a map.
  * [Feature#2: Also works as a geo-picker](https://github.com/gjedeer/Acastus/issues/2)

----

Other geo-related apps (Thanks to [StickyDigit](https://github.com/StickyDigit) for contributing)

## These are available at  [IzzyOnDroid F-Droid repo](https://apt.izzysoft.de/fdroid)

[Mock my GPS](https://github.com/warren-bank/Android-Mock-Location)
A mock GPS provider with bookmarks and a trip simulator.

[OSMin](https://github.com/janbar/osmin)
A navigation app with offline maps.

## These are from [F-Droid](f-droid.org)

[GMaps WV](https://gitlab.com/divested-mobile/maps) 
A restricted WebView wrapper for accessing the web version of Google Maps.

[My Position](https://github.com/gjedeer/mylocation)
Location sharing app with multiple output formats.

[GPSTest](https://github.com/barbeau/gpstest)
A fairly comprehensive GPS toolkit.

[StreetComplete](https://github.com/streetcomplete/StreetComplete)
A very user friendly way to contribute to OpenStreetMap.

[Vespucchi](https://github.com/MarcusWolschon/osmeditor4android)
A very comprehensive OpenStreetMap editor.

[Trail Sense](https://github.com/kylecorry31/Trail-Sense)
Use your phone's sensors to assist with wilderness treks or survival situations.
Can receive 'view' intent to lay down a beacon in the app.
