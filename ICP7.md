# ICP7

***

Kiran Rao Boinapally

ClassId: 3 ;  LabID: 9-1

Professor: Yuggyung Lee

MailID: kbzcv@mail.umkc.edu


***

Technical partner: Venkata Akhila krishna Atluri

ClassID: 1 ;  LabID: 9-1

MailID: vagq2@mail.umkc.edu

Wiki Link: https://github.com/akhilaatluri16/icp7/wiki

***
### Objective:
This documentation explains regarding the creation of an Ionic application where clients can save pictures to the Firebase database after registering and signing into the application and furthermore the client can see his/her pictures later when he needs it do as such.

### Features:
The application gives the client the options to login or register in the event if they haven't done as such. Login and registration utilizes Firebase database to ensure that client is utilizing an email address and secret key length is at least six characters. The Firebase database is utilized to store the pictures. The interface is straightforward and with clear enroll and login and camera buttons for the pictures.

1. The following snippet code shows that firebase Id and authentication are included in order to store the data in the 
   firebase using the google authentication.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP7/Documentation/1.firebase_authentaication%20keys.PNG)

2. In order to access the firebase, some authentication must be provided. Here we are enabling the google authentication.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP7/Documentation/2.firebase%20website%20console%20icp7.png)

3.Few data base rules must be changed like read and write as shown below.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP7/Documentation/3.databaseRules.JPG)

4.After writing all the code, it is executed by running the command as ionic serve, then it displays the login page in 
  some local host.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP7/Documentation/4.running%20the%20code.png)

5. The local host displays the following login page where the user can register and login into the site.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP7/Documentation/5.login%20page.png)

6. Here the login details are given which are very secure.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP7/Documentation/6.login%20entry%20details.png)

7. For the registered user, a user id will be created as shown in the following screenshot.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP7/Documentation/7.registered%20user%20id.png)

8. After signed into the page, a secure area is displayed where the user can take the pictures using the camera button 
   which is the top right. After taking the pictures, it is displayed in the following page as shown.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP7/Documentation/8.camera%20images.png)

9. Finally, the following screenshot shows the images link stored in the firebase account.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP7/Documentation/9.%20images%20stored%20into%20firebase.png)

### References:

https://umkc.box.com/s/mwu4c8u76x2oh811x40dtho4n8y9dll9

https://console.firebase.google.com/u/0/project/icp7-b1d7a/authentication/emails