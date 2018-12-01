# Welcome to Student Record Keeping System!
## Introduction
#### This is Student record keeping system where user need to register the account and to reach the records needs to login as well.If user is not logged then user won't be able to perform any task.
#### Users are able to manipulate the data in following way
* #### View Student Records
* #### Add New Student
* #### Delete Existing Student
* #### Update a Student


## Login
#### User needs to provide the User Id and the correct password in order to login to the system. If the username or the password in not correct the permission to use the application will be denied
![](https://github.com/NoumanZafar/Mean_Application/blob/master/src/assets/ApplicationScreenShots/Login.PNG)
#### If user enters the wrong details the this message is displayed using Angular Material.
![](https://github.com/NoumanZafar/Mean_Application/blob/master/src/assets/ApplicationScreenShots/wrongDetails.PNG)
#### Or if user try to got to pages manually bay adding the URL this message would be displayed 
![](https://github.com/NoumanZafar/Mean_Application/blob/master/src/assets/ApplicationScreenShots/NotvalidUser.PNG)
#### And if user enter the correct details then the message is displayed using the user name.And brought to the records page where all the records can be seen.
![](https://github.com/NoumanZafar/Mean_Application/blob/master/src/assets/ApplicationScreenShots/UserLoggedIn.PNG)

## Registration
#### To register the user User-Id and password is required. Once the user is registered user will be redirected to the login page.
![](https://github.com/NoumanZafar/Mean_Application/blob/master/src/assets/ApplicationScreenShots/registerUser.PNG)


## Records View
#### In this page records can be seen by the logged in user. And user now be able to manipulate the records by using different tools. and there are different ways to see the records e.g Few records per page, Sort the records by any column displayed, or search for the specific record.
![](https://github.com/NoumanZafar/Mean_Application/blob/master/src/assets/ApplicationScreenShots/recordsViewPage.PNG)
#### Records can be seen using pagination and sorting in a different perspective.
![](https://github.com/NoumanZafar/Mean_Application/blob/master/src/assets/ApplicationScreenShots/paginationAndSorting.PNG)
#### Records can be searched by using a search bar where user just type the keywords and matching records will be displayed.
![](https://github.com/NoumanZafar/Mean_Application/blob/master/src/assets/ApplicationScreenShots/searchBar.PNG)


## Create New Record
#### New record can be created simply by navigating to the create student page and enter the details.
![](https://github.com/NoumanZafar/Mean_Application/blob/master/src/assets/ApplicationScreenShots/createNew.PNG)
#### Few fields are mandatory to be filled if these fields are not populated save button won't be activated, means record can't be added.
![](https://github.com/NoumanZafar/Mean_Application/blob/master/src/assets/ApplicationScreenShots/inputValidation.PNG)
#### If all the requirements are fulfilled then the record is added in the system and the message is displayed.Using the student Id
![](https://github.com/NoumanZafar/Mean_Application/blob/master/src/assets/ApplicationScreenShots/studentAddes.PNG)


## Edit Record
#### To edit or update the existing record in the table just click the respective edit button and user will be navigated to the Edit page where user can manipulate the details and save them back to the database.
![](https://github.com/NoumanZafar/Mean_Application/blob/master/src/assets/ApplicationScreenShots/editPage.PNG)

#### Once the details are updated update message will be displayed.
![](https://github.com/NoumanZafar/Mean_Application/blob/master/src/assets/ApplicationScreenShots/detailsUpdated.PNG)
  