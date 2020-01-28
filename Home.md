# Locker App

Embarking on a journey to develop an iOS app that may get me to the Netherlands!

### Description

This is a document containing details about the my development process.

### Motivation

By delivering only the app and source code, it's quite hard to understand why some decisions were made. Here you may find your answers. I don't give guarantees though.​ :laughing: 

It is also a good chance to show my writing skills, right? 

#### Defining the initial requiriments

The test is about creating a UI with its respectives states for the use cases below:

- create users
- create doors
- set authorization for the doors
- unlock door
- events

It would be also interest to be able to see different UI states. For that we can also add a new requirement:

- view state manipulation

### Cases study
The requirements is all we have, so the visuals are also on us. So because of that and this being a test, we need to develop an app that is *simple* and *easy* to use, but it should also look good to eyes, right? Oh, it also needs to have that *native* large titled look that is awesome.

 Oh, it is aso important to search the web for similar ideas to understand better how the app requeriments would be in a screen.

- Smart Home App Concept by Jess Tan, https://www.behance.net/gallery/80461613/Smart-Home-Concept-UIUX-Case-Study

- Smart Lock App by Pradeep Kumar, https://www.behance.net/gallery/74915405/Smart-Lock

- Sharelock App by inFullMobile team, https://www.behance.net/gallery/60971817/Sharelock-Unlock-your-doors-without-keys

- Smartlock App by Angad Berar, https://www.behance.net/gallery/66671475/Smart-Lock-App

## Design

To design the app like that, some points were kept in mind:

- The app should look as *native* as possible
- Reusable components will decrease development time
- The test focus is on the user interface

### Initial
It looks good, but it has some complex behaviour we may not have time to implement.

![initial](/Users/matheus/Documents/images/initial.jpg)

### Final
It is simple and easy, but not so much *native*. The final result looks more like this, but it's not exactly like it.
![final](/Users/matheus/Documents/images/final.jpg)



## The project

Okay! Now that we have some screens, we can start to think about the project. 

So because we want to make our project simple, we're doing two things:

- Our user interface will simulate requests to a fake server that will take two seconds to answer every request and 
- *It will receive fixed jsons from requests because, well, it's a fake server (and writing the server behaviour would be costly)*
- Also, don't forget that one of the requeriments that we added was to provide the app tester a way to select all the app states.



### Technical Details

#### Architecture

We developed four scenes using the Clean Swift by Raymond Law.

**Fun fact:** by the time I writing this, I realized I forgot one of the app screens. The events screen. Let's get back to worker ops... work.

#### Template from cookiescutter

To quick start our project, we used a great iOS template project from [here](https://github.com/pgorzelany/iOS-project-template).

#### Rbenv and Bundler

To make sure we're running "on the same environment" we're expliciting gems our project depends on the Gemfile and also the supported ruby version.

#### Quick and Nimble Snapshots

Unfortunately, it wasn't possible to implement this due to time issues. It would be great to show it working for this project. I'm using it [here](https://github.com/matheusvds/Weather-App) if you really want to see this (old project though).

#### Jazzy

To help with documentation generation. There's a script to generate the docs:
```
$ sh generate-docs.sh
```

### Reusability

Taking a look at the project scenes, you'll realize there are three scenes:

- **Unlock**: will search for nearest door and unlock it.
-  **List**: will display a list for a generic type Item. It was used to present the **Doors**, **Users** and **Events** tabs.
- **Detail**: will show the details of a specific Item. It was used to present the door credentials or the user credentials.



## The App

Here are some screens of the app:

<img src="images/splash.png"  style="zoom:25%;" /> | <img src="images/searchingDoor.png"  style="zoom:25%;" /> | <img src="images/unlock.png"  style="zoom:25%;" /> <img src="images/doors.png"  style="zoom:25%;" /> | <img src="images/credentials.png"  style="zoom:25%;" /> | <img src="images/users.png"  style="zoom:25%;" />  <img src="images/events.png"  style="zoom:25%;" /> | <img src="images/mockTable1.png"  style="zoom:25%;" /> | <img src="images/mockTable2.png"  style="zoom:25%;" />

Now let me take you through the last two screens. It is a table that allow us to input the current state of the server and it also has some sections in it. 

- **fetchDoors**: relates to the Unlock scene. It's the service that is called when searching for the nearst door.
- **unlockDoor**: relates to the service called when pressing the unlock button.
- **Doors**: 
  - List Doors: the initial request when loading the screen.
  - List Empty: forces an empty state.
  - List Error: forces an error for the list.
  - Remove Door/User Success: When swiping to remove, you call this request.
  - Fetch Door/User Credentials: When selecting a door, before presenting it, we fetch the door's credentials with a list of users with access to that door.
  - Fetch Door/User Credentials Empty: same as last item, but the list will come empty, forcing an empty state in the presented screen.
- **Events**: relates to the events screen. These are the three possible states it.
- **Save Credentials**: When selecting a door, the credentials for that door will be shown. So when the save button is pressed, this service is called.

**Tip**: Take a look at the video provided if you found this confusing.

## The Demo

So because videos normally have big sizes, I'm uploading it in my private Google Driver.  You can check it out  on [this link](https://drive.google.com/open?id=1vtIhyDPgk-7c0W_Qrh4FCMM8STK_91u8).