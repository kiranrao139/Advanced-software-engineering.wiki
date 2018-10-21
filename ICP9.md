# ICP9

***

Kiran Rao Boinapally

ClassId: 3 ;  LabID: 9-1

Professor: Yuggyung Lee

MailID: kbzcv@mail.umkc.edu


***

Technical partner: Venkata Akhila krishna Atluri

ClassID: 1 ;  LabID: 9-1

MailID: vagq2@mail.umkc.edu

Wiki Link: https://github.com/akhilaatluri16/icp9/wiki

***
### Objective:

The main objective of this documentation is to Create a web application that saves user information using a Mongo Database and allows users to search for user information using a phone number.

### Features:

This application gives the client an interface to enter their data to store in the database. The client has the choice to look for a client's data utilizing a telephone number. It can be entered and presented, the client data is shown in the console.

### Steps:

I downloaded the source code and made changes in the code in order to meet the objective. I went about changing the sign up view so that it asked the user for the correct information. First I added the editText field for the user ID.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP9/documentation/useridHTML.JPG)

Then I added the editText fields for the phone number and city.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP9/documentation/phoneCityHTML.JPG)

The following screenshot shows that a new data base is created. I made the ng-submit the searchData() function. This function will be defined later in the insert.js file.To run this application we need to sign up with mlab.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP9/documentation/adding%20newdatabase%20icp9.png)

Then I created the database and a collection called users using my userid and password.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP9/documentation/creating%20datbaseicp9.png)

With that added the rest of the pre-existing code should work. Next was the searching by phone number functionality. I created a searchData function in the index.js file. This function works similarily to the inputData function. It gets the input and places it inside a json object. Then it sends search to the 8081 port that the mongo.js file is monitoring. Then if we run the insert.js code ,we can see the output in insert window.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP9/documentation/inserting%20data%20icp9.png)

By adding the phone number the output in the insertion window.The document can be seen on the mLab website.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP9/documentation/phone%20number%20icp9.png)

The output in the console window for searching the data. 

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP9/documentation/consilen%20phnum%20icp9.png)

The console window with mail id.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP9/documentation/console%20output.png)


