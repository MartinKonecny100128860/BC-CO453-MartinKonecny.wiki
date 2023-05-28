# App06: Rock-Paper-Scissors Game     
## Description
[RPS Game Pre-Lesson Video: Explaining the Game Logic (Console Version)](https://www.youtube.com/watch?v=PK9niCjEwIc&ab_channel=DerekPeacock)    
[Help on a Windows Forms version of the RPS Game](https://github.com/BNU-CO453/ConsoleApps15/wiki/WinForms-R-P-S-Game)      
[Haroon's RPS Game in Windows Forms](https://youtu.be/r95zK4-208Y)
  
If you are unable for any reason to be able to compile and run MonoGame projects, this is an alternative application.    
This application can be:-
1. Console Application (C#/Java) ✅
2. Windows Forms Desktop Application. ❎
3. ASP.NET Web Forms Applications. ❎
4. ASP.NET Web Application (MVC, Razor or Blazor) ❎
5. Xamarin Forms Application. ❎     
6. Java Desktop Application ❎   
 
Rock paper scissors is a hand game usually played between two people, in which each player simultaneously forms one of three shapes with an outstretched hand. These shapes are "rock", "paper", and "scissors".

[C# Graphical User Interface Tutorial](http://csharp.net-informations.com/gui/gui_tutorial.htm)
## Basic Features
The application should:
1. Display a suitable application heading ✅
2. Allow the player to enter their name and how many rounds make up one game ✅
3. Let the player select between Rock, Paper and Scissors ✅
4. Randomly selects between Rock, Paper and Scissors ✅
5. Update the game score at the end of each round. ✅

## Advanced Features
6. Display who the winner is at the end of a game. ✅
7. Ask the player at the end of a game if they want to play again. ✅
8. Restart the game if required. ❌

## Outstanding Features
9. High Score Table ❌
10. Two Human Player Version ❌
      
## Game Use Case Diagram (20 Marks)
![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/App06-UseCase.png)
## Use Case Descriptions (20 Marks)
![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/App06UseDesc.png)

Description: This game is an C# console app rock paper scissor game in which the user can play against computer.

Attributes:
playerName: Stands for the name the player decides to input in the game when asked
yourScore: Stores the players score after each round
npcScore: Stores the NPC’s (computers) score after each round

## Game Class Diagram (20 marks)
![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/UseCaseapp06.png)
## Game Testing
### Screen Shots (20 Marks)
![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/App06_%20Screenshots_1-2.png)

Screenshot 1 shows me the player winning a game against the computer.

Screenshot 2 shows me the player loosing against the computer.

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/App06_%20Screenshots_3-4.png)

Screenshot 3 shows the middle of the game it shows what selection I've made and what selection the computer made

Screenshot 4 shows the me winning the previous game and selecting to play the game again without shutting the app. It also shows computer winning 1 round and me having tie with computer the next round. 

### Game Walkthrough (20 Marks awarded in Testing)
![](https://www.youtube.com/watch?v=G2IF3qC9zHE)

[![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Thumbnail-App06.png)](https://www.youtube.com/watch?v=G2IF3qC9zHE)

***Please click on the above thumbnail to watch a video of me losing the game and winning the game.***

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Web front end would be great and more interactive
2. Two human version would be huge improvement due to the fact that the game is boring with computer
3. Highest score based on round won to make the game more challenging for each player
4. In the game files given to me I have noticed method which draws rock, paper and scissor images using symbols having that in the console version would be phenomenal
5. A function that would allow the player to restart the game if they want at the end of each round

### Issues and How They Were Tackled 
Due to MonoGame not functioning properly on my Visual Studio I have decided to develop RPS Game. 

### Improvements Which Were Implemented
The user can either play again or exit the application at the end of the game