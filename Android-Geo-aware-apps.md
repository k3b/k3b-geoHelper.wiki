# Android Geo aware apps

This page lists android apps that support geo-uri-s. There are

* **geo-clients** can ask other android service apps to view/send geo data by sending VIEW or SEND with a geo-uri
* **geo-services** can respond to geo-uri-s send by a geo-client.

##geo-clients##

* [OsmAnd](https://github.com/osmandapp/Osmand) navigation app
  * long-pressing in the map will create a marker. 
  * select the newly created marker
  * press the share symbol. 
  * Select "geo:"
  * => a list of geo-apps is shown
* [c:geo](http://www.cgeo.org/) geo caching app
  * open a geo-cache
  * select menu navigate
  * select other external app
  * => a list of geo-apps is shown
* [A Photo Manager/Map](https://github.com/k3b/APhotoManager) a gallery for local photos
  * (multi-)select a photo in gallery / image-detail or mapview
  * Select Menu "More ..."
  * Select "View in external geo app"
  * => a list of geo-apps is shown

##geo-services##

* [OsmAnd](https://github.com/osmandapp/Osmand) navigation app
* Google Maps app
* [LocationMapViewer](https://github.com/k3b/LocationMapViewer) show map near selected geo-uri (using [k3b-geoHelper lib](https://github.com/k3b/k3b-geoHelper/)).
* [A Photo Map](https://github.com/k3b/APhotoManager) show a map with markers for local photos near the geo-uri(using [k3b-geoHelper lib](https://github.com/k3b/k3b-geoHelper/)).
* [wikijourney](https://github.com/wikijourney/wikijourney_app) show Wikipedia- and Wikivoyage-articles near selected geo-uri(using [k3b-geoHelper lib](https://github.com/k3b/k3b-geoHelper/)).

