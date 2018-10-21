Welcome to the ICP3 wiki!

## **ICP3**

_name      : B.Kiran Rao_


_classId   : 3_


_emailId   : kbzcv@mail.umkc.edu_


_professor : Yuggyung Lee_


### **"MY TECHNICAL PARTNER VINEETHA GUMMADI OF CLASSID: '7' SHIFTED TO OTHER COURSE."**






**TASK 1**: The following screenshots shows that Keys were created in the Edamam and IBM Watson in order to use the API'S to get the text and voice outputs of total weight and no. of calories in a large apple.






![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP3/documentation/edamam%20key.png)






![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP3/documentation/watson%20text%20to%20speech%20key.png)





**TASK 2**: A source code is written in order to find the total number of calories and total weight of "search item"(ex:1 large apple) using the following API link and edamam keys.





https://api.edamam.com/api/nutrition-data?app_id=b14eeae1&app_key=dd733c0307965a1f70d18f6e4286026f&ingr=”1%20large%20apple”




This picture shows the code written in the API link


![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP3/documentation/api.png)


edamam
Application ID
3bab1f30


Application Keys
24eb1a91c1e3f6a231bb1fa81b304cba	



Source code is uploaded in to the newly created folder 'source'



The following picture shows the output of the total no. of calories present in 1 large apple and also the weight and it displays the health labels.




![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP3/documentation/text%20output.png)




**TASK 3**: The output text of the task 2 is converted into speech using the IBM watson keys and the following API.


https://stream.watsonplatform.net/text-to-speech/api/v1/synthesize?username=10ed22ca-cf32-427b-9534-61bd1b75ea79&password=tKMNAvR6OvCb&text=“1%20large%20apple”



"username": "10ed22ca-cf32-427b-9534-61bd1b75ea79",
"password": "tKMNAvR6OvCb"



The following screenshot shows the voice track of the output which is got in task 2.
The output voice will be in the following way.

### **"Total calories = 115**
### **Total Weight 223**
### **healthlabels are VEGAN,VEGETARIAN,PEANUT_FREE,TREE_NUT_FREE,ALCOHOL_FREE"**




https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP3/documentation/voice%20output.png
