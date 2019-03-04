
  
                                         LAB ASSIGNMENT 4
				
LAB ID  : 9-1

NAME: ATLURI VENKATA AKHILA KRISHNA

CLASS ID: 1

UMKC MAIL ID: vagq2@mail.umkc.edu


NAME: KIRAN RAO BOINAPALLY

CLASS ID: 3

UMKC MAIL ID: kbzcv@mail.umkc.edu

                                        
                                           OBJECTIVE 

The soul objective of this Labassignment is to provide an overview on creating an Ionic FrameWork Application. This application is created using Brackets software which involves the home page having mashup with two web services. Also a mobile application is created with good UI . Test cases are created for the application.In this application a login and registration pages are also been included which we have already done in Inclass programming. The application is located to extract nearby restaurants from a particular location. Now using Google Co-ordinates are implemented by adding the Co-ordinates Cordova Plugin in the Ionic Frame Work Application.

                                       TASKS TO BE PERFORMED
1.To create a login and registration pages in brackets software.
2.To create a homepage having mashup with two webservices.
3.To write atleast three unit test cases related to this application
4. To provide a plugin to Ionic FrameWork Application using cordova plugin.
5. The application is to be deployed to the android device. 
6.Yslow is used to test the performance of all the web pages created.

                                           PROCEDURE
 1: Create an Ionic FrameWork Application.
An Ionic Framework Application is created using Brackets Software. A basic login page consisting of Login and Register buttons. On clicking Login, the application is navigated to home page. On clicking Register, the application opens a register page which takes the details of a new user.On launching the Application, the first screen is the login page

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/login%20page%20l4.png)

Fig: Login Page displayed after opening the application.

After entering the details the application get logged in.

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/login%20page%201%20l4.png)

Initially, any new user must register into the application by adding their email address and setting up a password. A user account is created for ‘akhilaatluri’. The username and password are set inbuilt in the application as “akhilaatluri” and “akhila”. On clicking Create Account, a new account is created

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/creating%20account%20l4.png)

Fig: Registration Page of the Web Application.

Entering the correct credentials, login will move to home page. If credentials are incorrect then a error message pops up showing ‘Invalid Credentials’. 

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/invalid%20details%20l4.png)

Fig: User Login into Web Application using Admin Credentials.

2. Home page should have a Mashup using at least Two Web Services
After successful login into the account, the web application asks for the permission to allow the location of the device.By allowing location services, the current location is tracked using Googles Maps location API. 

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/geo%20location%201l4.png)

After allowing location permission, the application navigates to the list of restaurants near by. The details of the restaurants like restaurant name and the distance from the current location are also given in the list. 

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/restauret%20details%20l4.png)

Fig : List of Near By Restaurants displayed through Web Application.

On selecting a restaurant, further details of the restaurant like Address with postal code, phone number are displayed.
Along with these, two options are displayed. ‘View photos’ shows the pictures of the food in the restaurant. By selecting ‘Get Directions’ gets the directions from the current location to the restaurant using Google Maps API. 

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/kfc%20l4.png)

Fig : Details of the selected restaurant from the List of near by restaurants

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/kfc%20pic%20l4.png)

Fig:Displaying photos of food from the restaurant.

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/satellitelocation.PNG)

Fig:Satellite View of the Current location in Google Maps.

TASK 3: Create a Mobile Application related to your project
Mobile Application is created for the Ionic Framework Application. The screenshots are given below for the mobile application which is run on a android emulator

login application in android:

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/1.loginl4.jpg)

registration page in android:

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/2.register%20(1).jpg)

regitering with login and password in android emulator

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/3.register_akhila.jpg)

Login gets failed if we enter incorrect credentials:

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/5.Login_fail.jpg)

Listing the near by restaurents:

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/restdetailsl4.jpg)

restaurent details:

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/7.Rest_details.jpg)

restaurent recipie pics:

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/8.Resto_pics%20(1).jpg)

map directions of the restaurent in android emulator

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/9.Resto_map1.jpg)

 4: Write at least 3 Unit Test Cases related to your application. The unit Test Cases are implemented manually and the results are shown in the tabular format provided below

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/Test%20cases%20(1).jpg)

5.Using YSlow Add-on in chrome, the web application got a Grade C.

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/yslow%20l4.png)

Fig :Testing the Application using YSlow Tool for login page

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/yslow3%20l4.png)

Fig . Testing the Application using YSlow Tool for geolocation page

![](https://github.com/https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab4/documentation/login%20page%20l4.png/yslow1%20l4.png)

Fig:Testing the Application using YSlow Tool for registration page

CONTRIBUTION:

ATLURI VENKATA AKHILA KRISHNA: 50%

KIRAN RAO BOINAPALLY : 50%

References:

Google Maps Documentation

Ionic Frame Work Documentation

Google Places API

Google Maps API








