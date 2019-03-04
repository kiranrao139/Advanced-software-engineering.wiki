# Lab3 

***


Name : Atluri Venkata Akhila Krishna

ClassID : 1 ;    LabID : 9-1

UMKC MailID : vagq2@mail.umkc.edu

***


Technical Partner: Boinapally Kiran Rao

ClassID : 3 ;     LabID : 9-1

UMKC mailID : kbzcv@mail.umkc.edu

***


### Introduction:
In this application user is going to login through facebook,and also register if he/she dont have an account.After logging in, the user can log out or click the Google Vision button to request camera permissions and use their camera to read various texts and also can access through gallery in our system.


### Objective:
To create a  application that  must have a sign up and login activities. Successful login must take the user to the application main activity.a)OAuth Login:As part of login activity implement any of the OAuth 2.0 service provided by the Social Network Service Provider like Facebook, Gmail, Twitter etc. other than the one implemented in  any authentication service from Firebase2.The main aim of this tutorial is to develop an android application with using API (Provides by Clarifai And bestbuy API’s ) in Android studio platform. This application includes functionalities like user can capture the image or can access through the gallery. Once the image is captured the  API results the probability of predicted concept via image recognition. The highly rated predicted concept is re rooted to best buy API to get the store names available.This also includes machinelearning Api and firebase cloud service and Using a smart phone hardware feature (Ex: Sensors/Camera/Media/Connectivity/Maps etc.

### Steps:

1.First we need to generate facebook api key for oauth login and later we need to add that key in login.activity folder.In order for the user to request the Google Vision from the LoginActivity class, a button with a new Intent must be made and as well as a new activity (GoogleVisionActivity).

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/facebook%20key%20gen..png)

we need to generate keystool in command promt by typing the following command keytool -exportcert -alias androiddebugkey -keystore ~/.android/debug.keystore | "C:\openssl\bin\openssl.exe" sha1 -binary | "C:\openssl\bin\openssl.exe" base64

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/keytool%20generation.png)
 
Within activity_main.xml we need to introduce a button for the user to click to navigate them to the Google Vision functionality. Between the Sign Out button and the Change Password Button, introduce the following code:

<Button
    android:id="@+id/google_vision"
    style="?android:textAppearanceSmall"
    android:layout_width="300dp"
    android:layout_height="wrap_content"
    android:text="Google Vision"
    android:textStyle="bold"
    app:layout_constraintBottom_toTopOf="@+id/sign_out"
    app:layout_constraintStart_toStartOf="@+id/sign_out" />
Within MainActivity.java in the onCreate() method, introduce the following code:

// Google API Call

btnGoogleVision.setOnClickListener(new View.OnClickListener() {
        @Override
        public void onClick(View v) {
            startActivity(new Intent( MainActivity.this, GoogleVisionActivity.class));
        }
});
This will navigate the user to the GoogleVisionActivity class that will be made later.

The GoogleVisionActivity class is made using an empty activity. This will create the GoogleVisionActivity.java file and its accompanied activity_google_vision.xml layout file.

Now after making all the above changes,we need to run the emulator to login through facebook.Once the emulator starts it asks for gmail login:

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/gmail%20sign1.png)

we need to enter the login and password in order to register in the phone:

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/gmail%20sign2.png)

After giving the login details and accepting the policies and agreements the page displays like this:

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/fb%20login.png)

Enter the login and password details of facebook:

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/fblogin%202.png)

Now after logging into the facebook, the projectname lab3 is displayed at the top of the page:

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/logged%20in.png)

Now we can login out from the activity and the page displays aas below:

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/log%20out.png)

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/logging%20out.png)

We can  provide an validation like logged out succesfully when arelogging out of the activity:

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/to%20login%20succesfully.png) 

2.We can use any Machine Learning API of our choice. An Android application is created using GOOGLE MAPS API, which displays the current location of the address and displays the image uploaded or captured at that point of time.On launching the Application, the first screen is the login page which is displayed below.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/4.LoginPage.png)

Initially, any new user must register into the application by adding their email address, full name of the user and setting up a password.Entering the correct credentials, login will move to home page, where the current location address is displayed along with the image inserted.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/5.RegistrationPage.png)

Entering the correct credentials, login will move to home page, where the current location address is displayed along with the image inserted.A new user ADMIN is created for the Application.
The screenshot is provided below:

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/6.AdminRegistration.png)

The image can be uploaded into the application by either capturing the image at that point or by uploading the image from the Photo Library.Entering the correct credentials, login will move to home page, where the current location address is displayed along with the image inserted.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/1.PNG)

By clicking GET MY ADDRESS, current address is displayed using the GOOGLE MAPS LOCATION API.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/2.png)

After successful registering into the application, user is redirected to login page to login into the app with the registered credentials.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/3.png)

Now the account is logged in with Admin credentials, the home page for My Location Application is displayed. The current location is displayed with image uploaded and address using GOOGLE MAPS API.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/5.PNG)

3.We can use any of Firebase cloud services like Real-time storage .In this we add this in build gradle of app

implementation 'com.google.firebase:firebase-database:11.8.0' and write the code in firebaseactivity.java.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/storage1.png)

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/storage%202.png)

The code snippets to be written in firebase activity.java is as below:

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/storage%20code%201.PNG)






5.In the activity_google_vision.xml file, we need to introduce the following code within the CoordinatorLayout tag:

<SurfaceView
        android:id="@+id/surface_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

<TextView
        android:id="@+id/text_view"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="No Text"
        android:textColor="@android:color/white"
        android:textSize="20sp"
        app:layout_anchor="@+id/surface_view"
        app:layout_anchorGravity="bottom|center" />
 
The Surface View tag is responsible for outputting the camera view and the TextView tag is responsible for outputting the text the GoogleVision API will identify on the lower left of the screen. Now with the layout complete, the GoogleVision Activity.java file needs to be changed.In this modules we can make the connectivity by using sensors or camera or maps connectivity.We can upload the picture by taking the selfie or taking any object picture by adding two buttons capture and signup.I just changed the background took a selfie of me by using the same code.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab3/Documentation/Capture.PNG)

References:

https://youtu.be/mapLbSKNc6I

https://firebase.google.com/docs/android/setup?authuser=0

https://firebase.google.com/docs/auth/android/facebook-login?authuser=0

https://www.youtube.com/watch?v=xoTKpstv9f0

contribution:

akhila atluri:50%

kiran rao:50%






