# Android Geo aware apps

This page lists android apps that support **geografic coordinates** (a.k.a. [geo-uri-s](https://github.com/k3b/k3b-geoHelper/wiki/data#geo)). 

* **[Geo-Clients](https://github.com/k3b/k3b-geoHelper/wiki/Android-Geo-aware-apps#Geo-Clients)** can ask other android service apps to view/send geo data by sending VIEW or SEND with a [geo-uri](https://github.com/k3b/k3b-geoHelper/wiki/data#geo)
* **[Geo-Services](https://github.com/k3b/k3b-geoHelper/wiki/Android-Geo-aware-apps#Geo-Services)** can respond to [geo-uri-s](https://github.com/k3b/k3b-geoHelper/wiki/data#geo) send by a geo-client.
* **[Other-geo-related-apps](https://github.com/k3b/k3b-geoHelper/wiki/Android-Geo-aware-apps#Other-geo-related-apps)**

## Geo-Clients ##

A Geo-Client can select a geografic coordinate  and ask a Geo-Service to do something with it.

* [OsmAnd](https://github.com/osmandapp/Osmand) navigation app: select a coordinate in the map and share/view it. 
  * long-press in the map will create a marker. 
  * select the newly created marker
  * press the share symbol. 
  * Select "geo:"
  * => a list of geo-apps is shown
  * [Download](https://f-droid.org/en/packages/net.osmand.plus/) Version 4.5.10(451003), 139MB , Lastupdate 9/2023, Requires Android-6ff
* [c:geo](http://www.cgeo.org/) geo caching app: select a geo-cache and share/view what is close to it.
  * open a geo-cache
  * select menu navigate
  * select other external app
  * => a list of geo-apps is shown
  * [Download](https://apt.izzysoft.de/fdroid/index/apk/cgeo.geocaching) (2023.11.13(20231113), 13.4MB, 11/2023)
* [A Photo Manager/Map](https://github.com/k3b/APhotoManager) a gallery for local photos: Select a photo with exif-geo infos and share/view what is close to it.
  * (multi-)select a photo in gallery / image-detail or mapview
  * Select Menu "More ..."
  * Select "View in external geo app"
  * => a list of geo-apps is shown
  * [Download](https://f-droid.org/en/packages/de.k3b.android.androFotoFinder/) (0.8.3.200315(47), 1.4MB, 3/2020, Android4-Android9, Not compatible with Android-10ff)
* [✉➡🌍 Acastus Photon](https://github.com/gjedeer/Acastus) translates a postal adress to a geographic cordinate that can be shown in a map.
  * [Download](https://f-droid.org/en/packages/name.gdr.acastus_photon) Version 1.28(28), 22MB, Lastupdate 9/2023, Requires Android-4.4ff
* [LocationShare](https://github.com/pR0Ps/LocationShare) share your current location.
  * [Download](https://f-droid.org/en/packages/ca.cmetcalfe.locationshare/) (1.4.2(9), 3/2022, 1.2 MB, Android-4ff)
* [My Location](https://github.com/mirfatif/MyLocation) 
  * [Download](https://f-droid.org/en/packages/com.mirfatif.mylocation) (1.0.4(104), 1.9MB 9/2021 Android-5ff)
* [OpenLinkWith](https://github.com/tasomaniac/OpenLinkWith) Open the current webpage in a browser in another app! Translates for example google maps https urls to geo: urls
* [AndroidGeo2ArticlesMap show wikipedia articles in map](https://github.com/k3b/AndroidGeo2ArticlesMap): Find articles from wikipedia/wikivoyage near given 
  geographic location to be displayed in an interactive map through a generated [kmz](https://github.com/k3b/k3b-geoHelper/wiki/data#kml) file.
  * Result can be displayed in any [kmz](https://github.com/k3b/k3b-geoHelper/wiki/data#kml)-map viewer (i.e. [LocationMapViewer](https://github.com/k3b/LocationMapViewer), [Organic Maps](https://github.com/organicmaps/organicmaps), [MAPS.ME](https://github.com/mapsme/omim) )
  * [Download](https://f-droid.org/en/packages/de.k3b.android.geo2articlesmap/) (v1.6(6), 0.2MB, 4/2023, Android-4.4ff)

## geo-services ##

A Geo-Service receives a geografic coordinate from a Geo-Client and does something with it.

* [OsmAnd](https://github.com/osmandapp/Osmand) navigation app: display a map near the selected coordinate.
  * [Download](https://f-droid.org/en/packages/net.osmand.plus/) Version 4.5.10(451003), 139MB , Lastupdate 9/2023, Requires Android-6ff
  * support to view geo: and http-online-mapservices (i.e. http://maps.google.com)
* [c:geo](http://www.cgeo.org/) geo caching app: 
  * create a Waypoint or a user defined cache location
  * show geocaches nearby
* Google Maps app: display a map near the selected coordinate.
  * support to view geo: and http-online-mapservices (i.e. http://maps.google.com)
* [LocationMapViewer](https://github.com/k3b/LocationMapViewer) show map near selected [geo-uri](https://github.com/k3b/k3b-geoHelper/wiki/data#geo) (using [k3b-geoHelper lib](https://github.com/k3b/k3b-geoHelper/)).
  * [Download](https://f-droid.org/en/packages/de.k3b.android.locationMapViewer/) (0.3.8.210702(10), 0.5 MB / 7/2021 Android-4.1ff)
  * support pick geo:
    * [#10: support to view http-online-mapservices (i.e. http://maps.google.com)](https://github.com/k3b/LocationMapViewer/issues/10)
  * display [gpx](https://github.com/k3b/k3b-geoHelper/wiki/data#gpx)/[kml/kmz](https://github.com/k3b/k3b-geoHelper/wiki/data#kml) files (i.e. from [AndroidGeo2ArticlesMap Show wikipedia articles in map](https://github.com/k3b/AndroidGeo2ArticlesMap))
    )
* [A Photo Map](https://github.com/k3b/APhotoManager) show a map with markers for local photos near the [geo-uri](https://github.com/k3b/k3b-geoHelper/wiki/data#geo)(using [k3b-geoHelper lib](https://github.com/k3b/k3b-geoHelper/)).
  * support pick geo:
    * [#58: support to view http-online-mapservices (i.e. http://maps.google.com)](https://github.com/k3b/APhotoManager/issues/58)
  * [Download](https://f-droid.org/en/packages/de.k3b.android.androFotoFinder/) (0.8.3.200315(47), 1.4MB, 3/2020, Android4-Android9, Not compatible with Android-10ff)
* [wikijourney](https://github.com/wikijourney/wikijourney_app) show Wikipedia- and Wikivoyage-articles near selected [geo-uri](https://github.com/k3b/k3b-geoHelper/wiki/data#geo)(using [k3b-geoHelper lib](https://github.com/k3b/k3b-geoHelper/)).
* [✉➡🌍 Acastus Photon](https://github.com/gjedeer/Acastus) translates a postal adress to a geographic cordinate that can be shown in a map.
  * [Feature#2: Also works as a geo-picker](https://github.com/gjedeer/Acastus/issues/2)
  * [Download](https://f-droid.org/en/packages/name.gdr.acastus_photon) Version 1.28(28), 22MB, Lastupdate 9/2023, Requires Android-4.4ff

----

## Other-geo-related-apps ##

Other geo-related apps (Thanks to [StickyDigit](https://github.com/StickyDigit) for contributing)

### These are available at  [IzzyOnDroid F-Droid repo](https://apt.izzysoft.de/fdroid)

[Mock my GPS](https://github.com/warren-bank/Android-Mock-Location)
A mock GPS provider with bookmarks and a trip simulator.

[OSMin](https://github.com/janbar/osmin)
A navigation app with offline maps.

### These are from [F-Droid](https://f-droid.org)

[Organic Maps](https://github.com/organicmaps/organicmaps) Offline maps app for travelers, tourists, hikers, and cyclists based on crowd-sourced OpenStreetMap data
* can display [kmz](https://github.com/k3b/k3b-geoHelper/wiki/data#kml)-map-data from [AndroidGeo2ArticlesMap Show wikipedia articles in map](https://github.com/k3b/AndroidGeo2ArticlesMap)
* [Download](https://f-droid.org/en/packages/app.organicmaps) (2023.09.22-27-FDroid(23092227), 58MB, 9/2023, Android-5ff)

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
