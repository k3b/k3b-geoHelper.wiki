# Android Geo aware apps

This page lists android apps that support **geografic coordinates** (a.k.a. geo-uri-s). 

* **geo-clients** can ask other android service apps to view/send geo data by sending VIEW or SEND with a geo-uri
* **geo-services** can respond to geo-uri-s send by a geo-client.

##geo-clients##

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

##geo-services##

A Geo-Service receives a geografic coordinate from a Geo-Clientto and does something with it.

* [OsmAnd](https://github.com/osmandapp/Osmand) navigation app: display a map near the selected coordinate.
  * support to view geo: and http-online-mapservices (i.e. http://maps.google.com)
* Google Maps app: display a map near the selected coordinate.
  * support to view geo: and http-online-mapservices (i.e. http://maps.google.com)
* [LocationMapViewer](https://github.com/k3b/LocationMapViewer) show map near selected geo-uri (using [k3b-geoHelper lib](https://github.com/k3b/k3b-geoHelper/)).
  * support pick geo:
  * [planed feature #10: support to view http-online-mapservices (i.e. http://maps.google.com)](https://github.com/k3b/LocationMapViewer/issues/10)
* [A Photo Map](https://github.com/k3b/APhotoManager) show a map with markers for local photos near the geo-uri(using [k3b-geoHelper lib](https://github.com/k3b/k3b-geoHelper/)).
  * support pick geo:
  * [planed feature #58: support to view http-online-mapservices (i.e. http://maps.google.com)](https://github.com/k3b/APhotoManager/issues/58)
* [wikijourney](https://github.com/wikijourney/wikijourney_app) show Wikipedia- and Wikivoyage-articles near selected geo-uri(using [k3b-geoHelper lib](https://github.com/k3b/k3b-geoHelper/)).

# How to implement

## Usecase: GEOClientActivity wants to show some info in a map

![Android-View-geo-Workflow](Android-View-geo-Workflow.png)

* (1) GEOClientActivity creates and sends an android ACTION_VIEW intent with coordinate in geo: format.
* (2) Android checks the manifests which apps-activities want "ACTION_VIEW" with uri-schema "geo:" and presents an Activity chooser with all capable apps-activities.
* Lets assume that the user chooses to view the item in GEOServiceActivity.
* Android creates GEOServiceActivity 
* (3) In GEOServiceActivity.onCreate() 
  * the intenet is retrieved 
  * the intenet-s geo-uri is parsed 
  * and processed (i.e. displayed in a map)

GEOClientActivity .java : wants to "view geo"


	import de.k3b.geo.io.GeoUri;
	import de.k3b.geo.api.GeoPointDto;
	
	public class GEOClientActivity extends Activity {
	    ...
		private void onButtonClick[] {
			double lat = 52.1;
			double lon = 9.2;

			// no need for  de.k3b.geo-lib for simple request:
			String uriGeoSimple = String.format(Locale.ENGLISH, "geo:%f,%f", lat, lon);

			String uriGoogleMaps = String.format(Locale.ENGLISH, "http://maps.google.com/maps?q=loc:%f,%f", lat, lon);

			// use de.k3b.geo.io.GeoUri for more complex parameters
			GeoUri formater = new GeoUri(GeoUri.OPT_DEFAULT);
			GeoPointDto geo = new GeoPointDto()
				.setLatitude(52.1)
				.setLongitude(9.2)
				.setName("My geo point");
				.setZoomMin(14);
			String geoUri = formater.toUriString(geo);

			// (1) GEOClientActivity creates and sends an android ACTION_VIEW intent 
                        // with coordinate
			Intent intent = new Intent(Intent.ACTION_VIEW, Uri.parse(geoUri));
			startActivity(intent);
		}
	]

(2) AndroidManifest.xml tells android that GEOServiceActivity whants to process "view geo:"

	<?xml version="1.0" encoding="utf-8"?>
	<manifest ...>
		<application ... >
			<activity android:name=".GEOServiceActivity" ... >
				<intent-filter>
					<!-- (2) GEOServiceActivity wants to process "android.intent.action.VIEW" -->
					<action android:name="android.intent.action.VIEW" />
					<category android:name="android.intent.category.DEFAULT" />
					<category android:name="android.intent.category.BROWSABLE" />

					<!-- (2) GEOServiceActivity wants to process any mime type "*/*" -->
					<data android:mimeType="*/*" />
					
					<!-- (2) GEOServiceActivity wants to process uri schema "geo:" -->
					<data android:scheme="geo" />
				</intent-filter>
				</intent-filter>
			</activity>
		</application>
	</manifest>

(3) GEOServiceActivity.java in onCreate() geo data is retrieved and processed


	import de.k3b.geo.io.GeoUri;
	import de.k3b.geo.api.GeoPointDto;

	public class GEOServiceActivity extends Activity {
			...
		@Override
		protected void onCreate(Bundle savedInstanceState){
			super.onCreate(savedInstanceState);
			setContentView(R.layout.activity_gallery); 
			
			// (3) get geo-uri
			final Intent intent = getIntent();
			Uri uri = intent.getData();
			if (uri != null) {
				// (3) parse and process geo-uri
				GeoUri parser = new GeoUri(GeoUri.OPT_DEFAULT);
				IGeoPointInfo geo = parser.fromUri(uri.toString());
				if (geo != null) {
					// (3) process geo-data
					System.out.print(String.format("got lat=%f lon=%f", geo.getLatitude(),geo.getLongitude()));
				} // null means no geo data found
			}
		}
	}
	

![Android-Pick-geo-Workflow](Android-Pick-geo-Workflow.png)
