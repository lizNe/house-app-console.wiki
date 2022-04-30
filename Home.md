# Welcome to the Housing Agent App Wiki

<img src="https://user-images.githubusercontent.com/78036222/166122147-22f6b124-558a-4e6d-b300-821f57b6ae8b.gif" align="right" height="320"/>

## What is this app About ? ##
This Housing app is a small interactive house agenting program that allows users to create and store mulitple houses and properties in the system. The user can choose from the option menu to add, delete, update, search, archive and list all houses currently stored in the system if any. The houses/properties will be displayed to the user on the screen in a friendly, readable format. These properties/houses will have a save and load option
for the user to successfully save all houses and safely load these properties after the application has been closed. This Housing Agent App is a convienient way to store and keep all possible houses and properties just like a housing agents application would involve when storing houses in a letting agents database.

<br>
<br>

## Purpose of Notes App ##
The purpose of this app to use the CRUD system along with additional functionality, persistence, utility Classes, dependencies, testing and plugins to show our capability in using these appraoches, for a better understanding of how to create our own functional application and to successfully use appropiate dependencies, plugins, code coverage,  Scanner utils and Loggers in order to successfully complete this project.All of this program is written in the programming language Kotlin using Gradle building tools and testing will be carried out on the entire program using assertations and annonations to ensure there is no bugs or errors in our coding of the app throughout.

<img src="https://user-images.githubusercontent.com/78036222/166122246-b6dd1080-f9e2-441e-a0ba-477349447215.gif" width="400"/>
<img src="https://user-images.githubusercontent.com/78036222/166122433-e04824ec-06ec-41b5-9897-80777a2c10b4.gif" align="right" width="400" height="220"/> 

<br>
<br>
<h2>
  Application
</h2>
Once the program starts the user is introduced to a skelton menu as shown below and can choose any of the 10 options listed to start using the Housing Agent App. When option 2 is selected <em> List All Houses </em> a Sub-Menu appears with 3 more options: 

- List All Houses()
- List All Sold Houses()
- List All unSold Houses()

  <h2 align="center">
  Skeleton Menu and Sub-Menu for List All Houses 
</h2>                                                             
  <img src="https://user-images.githubusercontent.com/78036222/166113812-9a5e3aa9-1f22-46d6-9d25-7e4cc7c7793b.jpg" height="350" width="380" align="left"/><img src="https://user-images.githubusercontent.com/78036222/166114316-b01bca95-4904-4c96-95f4-de411d9458ba.jpg" height="350" width="380" align="right"/> 
  <br>
  <br>
  <br>
  <br>
  <br>
  <br>
  <br>
  <br>
  <br>
  <br>
  <br>
  <br>
  <br>
  <br>
  <br>
  <br>
  <br>
  
Each houses will contain various fields such as: 
 
 ```kotlin
    var houseCategory: String,
    var houseCost: Double,
    var houseLocation: String,
    var isAvailableFrom: String,
    var isSold: Boolean,
    var numberOfBedrooms: Int,
    var numberOfBathrooms: Double,
    var houseSqFoot: Int
 
 ```
 
 ## Features
- Using CRUD to create, read, update and delete notes that are stored in the program
- A utility package containing a Scanner class is used to read user input rather than import java Scanner 
- Throw and catches are used to catch an error and return a message without allowing the program to completely crash
- A Kotlin-Logger is added to the program to allow for logger information to be log onto the screen.
- JUnit testing of all features in v2.0.
- Persistence such as XML and JSON have been added to load and save files
- KDoc and Dokka for documenting Kotlin code
- Jacoco Code coverage
- Ktlint for coding style and code analysis 
- Jar/Jar with Dependencies




