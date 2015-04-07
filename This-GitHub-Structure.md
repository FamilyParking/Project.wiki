In order to test and use each feature of our familyparking, you just have to download the whole project from github. Here you will find everything you need.
# Project
This is the root folder of the project. 
## Android
In this folder you can find everything you need to compile a working version of familyparking. Be careful: you can change everything, but the api structure is quite rigid. You are allowed to use our API, but the server will reject any type of request sospicius or malformed with a 500 error.
FamilyParking has been realized with Android Studio. For any problem, first of all check if you updated everything to the last version available.
FamilyParking is quite smart: we worked a lot in order to optimize the battery drain. Be careful while working on services: if not optimized quite well, they will drain your battery in hours.
## Documentation
Here you can find a lot of informations on familyparking, from the origin of the app, what problem we're trying to solve and many other informations, also on the team. If you can't find an information that you need in this folder, you just have to write an email at info@familyparking.it . We will give you an answer, or at least a feedback, in 48 hours.
## Server
In this folder you can find the complete implementation of familyparking backend. It's quite pure python, working on appengine and using noSQL. Give a look at Parky :dancer: 
## iOS
Here you will find the complete source of the app written in Swift. It's compatible with every iOS version higher then 8. You can compile it with XCode 6. You can test the complete app in the simulator, obviously without the ibeacon association. As for Android, be careful while working with the API.  