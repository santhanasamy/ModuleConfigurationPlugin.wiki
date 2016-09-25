# Medical Conference Manager (MCM)

##Overview
MCM is an android application, intended to manage medical conferences happening around the world. It will provide options to manager Conference information like add, remove and delete. Doctor's can express or suggest their interest to the MCM-Admin and Doctor's will receive the calendar invites from the MCM to participate in the upcoming conferences.   

## Android Specifications
* Compiled SDK Version - 23 (Marshmallow)
* Minimum android version - 16 (JellyBean)
* Target android version - 23

##External Libraries
* EventBus - To Communicate with the android components through events.
* 

##System Design
Application has the ability to act as an administrator and normal user based on the user credential.  
Entire application is divided into two sub modules.
* MedCore - Ui related implementation are placed under this module.
* MedService - Non-Ui related implementation like server interaction etc., are placed under this module.

In backend, [Firebase](https://console.firebase.google.com) is used to serve data to the application.

##Limitation & Known Issues
* Administrator and Normal user segregation in implemented based on the __username__, It should be implemented in the 
  server side to avoid malicious attacks. 
* As the system specification is not clear about the event duration and data, We didn't apply any constraint on the
  date input (From date and To date) fields in the Conference event creation screen.
* User credentials are not cached locally. Because of that event time If the app is closed or pressing back button will
  lead to the fresh launch. 
* Suggesting new topic is not implemented. 

##Note
Admin credentials (username : admin@gmail.com | password : admin123)

