The project team has three members:

* Xie, Tian Cheng  class ID:33
* Acsenvil, Alex    class ID:1
* Burton, Matthew E class ID:5


***

***
## Report Content
1. Introduction
1. Objectives
1. Approaches/Methods
1. Workflow
1. Deployment
1. Evaluation & Discussion
1. Related work
<br><br>

## Introduction 
In this Final report, we are showing our idea of making a Scavenger Hunt Game with image recognition API and some basic mobile application features.

1.Service: The hardware we use in this project is the camera, which can capture the photo
2.API: Microsoft Azure Image Processing API which is using deep learning models as the core technology
3.Storage: Use either firebase as the authentication
4.Layout:Use grid and Image Layout for showing the prediction result of the api.
5.UI/UX Design: A Simple but diligent UI for the app.
<br><br>

## Objectives
In this final project, we designed to create a game for scavenger hunt which is a hot activity for those ice breakings. It is easy to process, whenever everyone is holding their phones and finding that common stuff in their daily life. Like their cups, shoes, etc. After collecting all those required images, the guys will win the game with a winning message.

&ensp;&ensp; * Firebase Authentication <br> 
&ensp;&ensp; * Android local storage record the score <br>
&ensp;&ensp; * Camera and Image recognition API <br>
<br><br><br>

## Approaches/Methods 
### Snip of codes for the task
<br>

### The main activities of the app
* Main activities overview
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/6.png?raw=true)

### Initialize the game page
* Showing the required stuff, marking the found stuff 

<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/7.png?raw=true)

### Result comparing
* Recognize the picture which the user took
* Compare the result with the label

<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/8.png?raw=true)

### Customize the api part to get the desired result

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/9.png?raw=true)

### Error handling and processing the comparison
* Store the result of the comparison into the local data storage
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/10.png?raw=true)

* Show the result of winning when someone collects all the required items
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/11.png?raw=true)

## Android Application deployment screenshot

<br>

* Login Page, to get access to the service

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/5.jpeg?raw=true)

### The Gaming interface (UI)
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/4.jpeg?raw=true)

* Showing the running of the game
* When the user found a spoon!
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/1.jpeg?raw=true)


* Showing the running of the game
* When the api is thinking if it is a cup
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/2.jpeg?raw=true)

<br><br>

* The cup is found, but there is no guitar in the label so it will not return any score back.
<br>

![](https://github.com/a190884810/WEB-MOBILE/blob/master/image/3.jpeg?raw=true)

<br><br>


## Evaluation & Contribution
* When anything connects to an image processing issue, it would be buggy :(
* For some devices, the API will block the user by no reason.

<br><br>

### Contribution
* Matt is mainly working on the API deployment (main part).
* Tian is mainly working on the Login, firebase, UI features and some other issues.

<br><br><br>

## Related work
* Github link: https://github.com/a190884810/CS490_WebMobileProg/tree/master/FinalProject_ScavengerHunt
* Video link： https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=33d6af68-d46c-4e55-9fde-aa4d00337615
