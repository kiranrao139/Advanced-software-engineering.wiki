# Lab5 Assignment

***

Name : Boinapally Kiran Rao

ClassID : 3 ;     LabID : 9-1

UMKC mailID : kbzcv@mail.umkc.edu

***

Technical Partner : Atluri Venkata Akhila Krishna

ClassID : 1 ;    LabID : 9-1

UMKC MailID : vagq2@mail.umkc.edu

***

### Objective:

The objective of this documentation is to perform CRUD operations on Four square API-Web by enabling the options update and delete.

### CRUD Operation:

CRUD stands for create, read, update, and delete. These terms are the establishment for all associations with the database. A prologue to the MongoDB information demonstrate and questions and information controls. The center documentation of question and information control. FoursquareAPI is used in this application.

### Description:

This Application is utilized for seeking restaurants at a client provided area. The application gives the limited 5 eateries as indicated by chose interest(eg: Indian, Italian). The web application is made with the Four square API ,at whatever point the outcome is brought from the rest service the specific response jSON object will be embedded in to the DB to perfom additionally update and delete tasks.. 

### Outputs:

The following 	screenshot shows the main web application screen which is  FOOD FINDER .User can give his location and his interested food item then the it will be return to a http request to a rest service to get the accurate response. 

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab5/Documentation/1.Initial%20output%20page%20(2).png)

Once the client enters the search option for his area and his interested food item then the reslts come about eateries close by his location will be gotten through a rest service call. At that point the JSON object got as response will be saved as an accumulation in the mongo db to perform further activities.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab5/Documentation/2.output%20stored%20in%20mongoDB%20(2).png)

The  following screenshot shows the output got from for the search which is resulted from the rest service call of Four square API. It gives the list of five restaurants.


![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab5/Documentation/3.output%20of%20food%20finder%20(2).png)

Client has a choice to alter the response, related eateries names and can ready to erase the eatery from the mongo database. The web application permits to Update Venues and Delete Venues with the end goal that client can refresh a specific eatery name and can likewise erase the specific information from the DB. After effectively refreshes and                        
erases an affirmation will be shown on the screen.


The following screenshot shows the update operation on the specific given name of the restaurant with the new restaurant name.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab5/Documentation/4.update%20operation%20(2).png)

The following screenshot shows the successful updation of the restaurants name.


![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab5/Documentation/5.Succsefully%20updated%20(2).png)

Venue name is updated in the Mongo db collection. It changed to Ronzio Happy Weekend Pizza from Ronzio Happy Pizza.


![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab5/Documentation/6.updated%20in%20mongoDB%20(2).png)

The following screenshot shows the deleted operation, client can give the restaurant name to delete that particular venue from the collection of Mongodb. 


![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab5/Documentation/7.Delete%20operation%20(2).png)

The following screenshot shows the confirmation response that the venue is  Deleted successfully.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab5/Documentation/8.Successfully%20deleted%20(2).png)

The list of venues is updated in the MOngoDb collection. The updated venues given in the form of  JSON object to the MongoDb collection.


![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/LABs/Lab5/Documentation/9.updated%20in%20mongoDB%20(2).png)


### Contribution:

ATLURI VENKATA AKHILA KRISHNA: 50%

KIRAN RAO BOINAPALLY : 50%


### References :

https://developer.foursquare.com/docs/api/venues/details

https://mlab.com/login/?r=%2Fdatabases%2Fmongo#users


