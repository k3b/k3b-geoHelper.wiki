# History of k3b-geoHelper

## v1.1.12 (released 2023-03-20)

* Added support for wikidata

## v1.1.10

* Bugfix: #7: "geo:0,0?q=Testgasse 13, 12345 Testhausen" resulted in geo:13,12345

## v1.1.9

* Added support for fuzzy geo uri-s (without lat/lon but with Search expression)

## v1.1.8

* Bugfix npe

## v1.1.7

* #4: kml-import: Add symbol-support (<IconStyle><href>... + <Placemark><styleUrl>)
* gpx-import: added Symbol (<sym>...</sym>)
* wikipedia-import: added Description (<extract>...</extract>)
* poi-import: description can be either  <poi d='...' /> or <poi><d>...</d></üoi>
* #5: added support for export to kml/kml.zip/kmz/gpx/gpx.zip/gpz/poi/poz file format. (kmz=kml in zip, gpz=gpx in zip)
* #6: Sub-Project geo to wikipedia kml 

## v1.1.5

* [#2 parse http(s) urls of maps.google.com, Openstreetmap and other mapproviders](https://github.com/k3b/k3b-geoHelper/issues/3)

## v1.1.4

* minimal android geo consuming demo-project available at https://github.com/k3b/k3b-geoHelper/tree/master/demo-geoHelper
* geo testclient available at https://github.com/k3b/k3b-geoHelper/tree/master/geo-testgui
* Versioon v1.1.14 available for `build.gradle` on `jcenter` and `mavencentral` via 

	dependencies {
		compile 'com.github.k3b:k3b-geoHelper:v1.1.4'
	}

## v1.1.3

* Added support for wikimedia-web-apis of wikipedia and wikivoyage

## v1.1.2

* Changed Licence from gpl v3+ to Apache 2.0

## v1.1.1

* Seperate Standalone lib

## [v0.3.3.150506](https://github.com/k3b/LocationMapViewer/releases/tag/v0.3.3.150506)

* geo-uri support
* file support gpx und kml
* parse different flavours of ISO_8601 Date Formats
* The Lib is a local sub project for https://github.com/k3b/LocationMapViewer/ and https://github.com/k3b/APhotoManager
* Licence gpl v3+
