# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

[2022 Example of Partial Refactor](https://github.com/BNU-CO453/ConsoleAppAnswer)    
[Friday 24/03 2023 Example Refactor](https://github.com/BNU-CO453/FridayApps/tree/13Clock)    


You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Basic Features
The application must be re-factored to use inheritance in order to avoid unecessary code duplication as shown in the class diagram.

The user can:-
1. Add a message Post to the list of posts. ✅
2. Add a photo or image Post to the list of posts. ✅
3. Display all the posts with likes ✅
4. Use inheritance for all posts ✅
## Advanced Features
5. Display all the posts of a particular author ✅
6. Remove a particular post. ✅
7. Add comments to a particular post. ✅
8. Like and unlike a particular post. ✅
## Outstanding Features
9. Web Version or Web Front End ❌
10. Save posts in a database ❌
## Design
### UML: Use Case Diagram 
*to be replaced by the student*      
![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/App04Diagram.png)

### UML: Class Diagram
*to be replaced by the student*      
![Class Diagram](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/App04_Classes.png)

## Testing
![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/SN-Output.png)

Screenshot 1 - shows the running of the code, one the user makes a selection form the main menu. All the choices will be displayed.

Screenshot 2 - An error message, if the user selects a number other than 1 - 9 an error message will appear and the user will be prompted to try again. 


![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/SN-Message-Pic.png)

Screenshot 3 - Post a message function the user is prompted to insert their username and input their message they want to post. Once a message is posted a heading will be displayed informing the user the message was posted. The user can then select from another option. 

Screenshot 4 - Post an image function the user is prompted to insert their username, image file name and input the caption for the image they want to post. Once the image is posted a heading will be displayed informing the user the image was posted. The user can then select from another option. 


![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/SN-Remove-RemoveError.png)

Screenshot 5 - Removing a post function. The user is prompted to input an ID of the post they wish to remove, once they do that the post will be removed.

Screenshot 6 - an error message will appear if the user inputs an ID which does not exist. The user will be prompted to start again. 


![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/DisplayAllAuthor.png)

Screenshot 7 - Displays all posts which were posted on social network app. 

Screenshot 8 - The user can input the name of the author they wish to display all posts by. 


![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Comment.png)

Screenshot 9 & 10 - Add a comment to an existing post. The user is prompted to input their username, followed by their comment. Once complete, all comments will get displayed and the user can select another option. 


![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/SNLike.png)

Screenshot 11 - The user is prompted to input an ID of a post they wish to like, once done the post will be liked.

[![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Thumbnail-App01.png)](https://youtu.be/DrXAEGsuHaA)
***YouTube video I created which is showcasing the application and its features.***

### Black Box Testing
*NONE / UNNECESSARY*


## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement - Be able to send videos in mp4 format
2. Improvement - Ability to create and customize profile (i.e. add bio or change profile / header pictures)
3. Improvement - Ability to start live stream video
4. Improvement - Web front end for the better user experience
5. Improvement - Ability to create a group chat between multiple users

### Issues and How They Were Tackled 
No issues when developing this app

### Improvements Which Were Implemented
None