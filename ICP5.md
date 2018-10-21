# ICP5

***

**Kiran Rao Boinapally**

**ClassId: 3 ;  LabID: 9-1**

**Professor: Yuggyung Lee**

**MailID: kbzcv@mail.umkc.edu**


***

**Technical partner: Venkata Akhila krishna Atluri**

**ClassID: 1 ;  LabID: 9-1**

**MailID: vagq2@mail.umkc.edu**

wiki link: https://github.com/akhilaatluri16/icp5/wiki

***
### Objective:
 This documentation is about displaying the user's current location with a marker on a map using the googles map API. Now 
 a days there are many apps which provide the user's current location via google map api. Google map officially provide 
 the API to see the user current location in android app or anything. It is designed in the android studio and the output 
 will be displayed in the android mobile by enabling the googles maps and the usb debugging options in the mobile. 

**1**.  First, while creating a new project in the android studio, In "add an activity to mobile" Google maps activity should be 
    selected as shown in the below figure.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP5/documentation/1.add%20activity%20to%20mobile.png)

**2**.  After creating the project, using the selected line from the below picture(i.e., from google_maps_api.xml), google 
      api is created.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP5/documentation/2.link%20used%20to%20generate%20API.png)

This is the api manager which geneartes the google API key in the following manner as shown in the screenshot.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP5/documentation/3.API%20manager.png)

The following screenshot shows the generated google api key.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP5/documentation/4.google%20api.png)

**3.**  Replace the API key in YOUR_KEY_HERE place in the google_maps_api.xml as placed in the below screenshot.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP5/documentation/5.google_maps_api.png)

**4.**  Now the code is written in the mapsactivity.java as shown below and the source code is uploaded in the source folder of 
   the LAB5 repository.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP5/documentation/6.mapsactivity.java.png)

**5.**  Granted access to all the permissions like INTERNET, Access_fine_loaction, Access_network_state etc in the 
   androidmanifest.xml file as shown in the below screenshot.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP5/documentation/7.androidmanifest.png)


**6.**  Whenever your location changes, your marker should also shift. Therefore at that time
   onLocationChanged method will be called, and a current marker will be removed and new will be applied.

   mLastLocation = location;
   if (mCurrLocationMarker != null) {
   mCurrLocationMarker.remove();
   }
  

**7.**  Now on the Map, we want to add Marker to show the current location of the user. So that implementation will be done by 
   fetching the current Latitudes and Longitudes first. Later on, we will apply the marker corresponding to those 
   coordinates. Hence, obtaining the marker at your current location. For that, we will be creating an object of LatLng 
   (which is an immutable class representing a pair of latitude and longitude coordinates, stored as degrees). Later we 
   will apply marker on our Map, using the value in this object.


   LatLng latLng = new LatLng(location.getLatitude(), location.getLongitude());
   MarkerOptions markerOptions = new MarkerOptions();
   markerOptions.position(latLng);


**8.**  Now we have to apply some specific data on our marker. So we will apply all that in the title of that marker which can 
  be seen when the marker is clicked by the user. We will use Latitudes and Longitudes with Geocoder class to get 
  information regarding the current city, Country etc. LocationManager Class will provide us access to system location 
  services. Using which we can get geographical locations of our device. We will use a list to store our current location 
  details. And then using that value we according to our requirement can fetch State, Country name, Sub-Locality etc.


**9.**  Finally after running the application it executes as shown in the below screenshots. First, it shows the page showing 
   the options like take photo and Display Location. Here photos can be captured and uploaded.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP5/documentation/8.output1.jpg)

**10.**  The following pictures displays the location of the current loacation in the kansas city,MO,USA and it also gives the   
    Latitudes and longitudes values of the present location.


![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP5/documentation/9.output2.jpg)


![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP5/documentation/10.output3.jpg)


![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP5/documentation/11.output4.jpg)

### References:

https://developers.google.com/maps/documentation/android-api/current-place-tutorial