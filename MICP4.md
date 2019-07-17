Mobile ICP4

Task 1: Modify MyMapsActivity in source code to display current location with a marker

We accomplished this task by modifying the function onLocationChanged where we created a new LatLng instance and added a marker to its location. 

Task 2: Create another activity and use another android feature.

We created a new activity called GalleryActivity and used the launchImagePicker function to display photos stored on the android device.

Task 3: Implement ability to search the map and create a second marker. Then draw a line between the two markers.

We added an EditText field and a button in the activity_my_maps.xml file. We also added an onMapSearch function that creates a new instance of Geocoder. It creates a new instance of LatLng as before and adds a marker with its coordinates. It then creates an instance of Polyline and inputs the coordinates from the myCurrLocationMarker and the dest marker to draw a red line between the markers.
