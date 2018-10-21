# ICP6

***

**Kiran Rao Boinapally**

**ClassId: 3 ;  LabID: 9-1**

**Professor: Yuggyung Lee**

**MailID: kbzcv@mail.umkc.edu**


***

**Technical partner: Venkata Akhila krishna Atluri**

**ClassID: 1 ;  LabID: 9-1**

**MailID: vagq2@mail.umkc.edu**

## Wiki Link: https://github.com/akhilaatluri16/icp6/wiki

***
### Objective:
This documentation describes how a simple ionic application is created using the ionic templates [tabs, sidemenu]. A Login Page with [ username, password] fields and [login] button will be created. In addition to that, a register Page with [Username, first name, Last name, Password, Confirm password] fields and [Register] button will also be created. The application can be deployed to android device / web / ionic lab .

### Features:
The output of this documentation gives a login page with username and password and also the registration page with firstname and last name,username,emailid,password,confirmpassword.

### step 1:
Initially, we need to specify a path for storing all the data(source code etc.) regarding the ionic application. So a folder to be created in the specified path. Next, a balnkpage is to be created in the specified path by using the command prompt.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP6/documentation/1.blankpage%20created.png)

Here we must login to the ionicframework using the EmailId and password. But  before that we should register in the ionicframework website.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP6/documentation/2.email%20signin.png)

### Step 2:
Home page of this application should contain two buttons as SignIn and Register. By writing the following code , the two buttons are created.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP6/documentation/3.homepage.html.png)

Including homepage typescript file by giving limitations:

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP6/documentation/4.homepage.ts.png)

### Step 3:

Now for creating a login page a command is written in the command prompt as "ionic page g login". Now html,ts and css files are created in the name of login. We need to write the html code for login page by including username and password. In addition to this, code is written to display the SignIn button.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP6/documentation/5.login.html.png)

Including login typescript file by giving limitations.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP6/documentation/6.login.ts.png)

### Step 4:
A register page is also to be created by using the command prompt by typing the command as "ionic page g register". Now html,ts and css files are created in the name of register. Register page contains the textbox for giving username,firstname,lastname,emailid,password and confirm password. In addition to this, code is written to display the Register button. The following screenshot displays the html code for registration.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP6/documentation/7.register%20page.html.png)

Including register typescript file by giving limitations:

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP6/documentation/8.register.ts.png)

### Step 5:
The following picture shows the registration page where the user needs to give the username, firstname, lastname, EmailID, password, confirmpassword details. If the password is not matching while confirming the password, it gives the error.
 
![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP6/documentation/11.register%20page.png)

After clicking on the Register button, it gives the response as registrartion success as shown in the below screenshot.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP6/documentation/12.registration%20success.png)

### Step 6:
This screenshot shows the final output login page. It asks to enter the username and password. If those are matching with the registered details, it shows as in the following screenshots as login success.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP6/documentation/9.output%20login%20page.png)

If the login details are incorrect, it gives the response as error.

![](https://github.com/kiranrao139/Advanced-software-engineering/blob/master/ICPs/ICP6/documentation/10.output%20login%20error.png)

### References:

https://www.youtube.com/watch?v=vPOF_DJJeF0

https://ionicframework.com/docs/intro/tutorial/







