# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
## Basic Features
1. Output and display an application heading ✅
2. Input a single mark for each of at least 10 students ✅
3. Display a list of the students together with their mark and their grade ✅
## Advanced Features
4. Calculate and display the mean mark, the minimum mark and the maximum mark ✅
5. Calculate and display a grade profile (the percentage of students obtaining each grade) ✅     
## Outstanding Features
6. A Mobile phone version of the App which can save, open and edit the student and their marks ✅
7. Add code to display the student grades as a pie chart. ✅

[Adding Student Marks in a Web Page](https://www.youtube.com/watch?v=c5IdbdZGIbg&ab_channel=DerekPeacock)     

[Adding a Google Chart to the Web Version](https://github.com/BNU-CO453/ConsoleApps15/wiki/Adding-Google-Charts)

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram
![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/App03ActivityDiagram.png)
### UML: Class Diagram 
![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/App03ClassDiagram.png)
## Testing

### Console Screen Shot

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/SM-SS1-3.png)

Screenshot 1 - Option 1 prompts the user to enter a mark between 0-100 to each student. The mark is then stored and displayed with the next student name displaying underneath the previous one. Once all 10 students have a mark assigned the user is able to select from a menu of different options.

Screenshot 2 - Option 2 displays all 10 students alongside the grade they have achieved & how many marks they have out of 100. Once displayed the user is able to select from a menu of different options.

Screenshot 3 - Option 3 displays all the statistics regarding the marks of the students, it shows the mean / average mark, lowest mark and highest mark. Once stats are displayed the user is able to select from a menu of different options.

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/SM-SS4-6.png)

Screenshot 4 -  Option 4 displays the student grade profile, it shows the % and No. of students that achieved a certain grade. All 5 Grades are displayed. Once the grade profile is displayed the user is able to select from a menu of different options.

Screenshot 5 - Option 5 just displays the user’s input from option one which is all 10 students with the marks they achieved. Once the marks are displayed the user is able to select from a menu of different options.

Screenshot 6 - Option 6 exits the app, it takes the user back to the main program from which the user can select between 4 different apps. 

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/SM-ErrorMessages.png)

Screenshot 7 - This screenshots shows an error message if the user inputs any number other than 1-6 in the main menu section of the app. The user is then prompted to try again.

Screenshot 8 - This screenshots shows another error message if the user inputs a number over 100 in the “Input Marks” option. The user is then prompted to try again.

[![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Thumbnail-App01.png)](https://www.youtube.com/watch?v=iCrUSPf37Ms)
***YouTube video I created which is showcasing the application and its features.***


![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/App03-Create.png)

Web version which allows the user to add a new student and their mark. The app automatically calculates the students grade.

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/App03-Delete.png)

Web version - the user is able to delete the student from the database.

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/App03-Edit.png)

Web version - User is able to edit student mark and update the database.

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Analyse.png)

Web version - User is able to view extra stats and pie chart

### Results of Unit Testing
![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/ConsoleAppTest3.png)
## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement - Function where the user is able to input new students and remove them.
2. Improvement - Ability to edit student marks in case wrong mark was inputted. 
3. Improvement - Username / password for security reason, so that these marks can be inputted by the authorised staff and not just anyone. 
4. Improvement - Listing the outputs in order for example, listing the student names in alphabetical order, or outputting the grade from lowest to highest.
5. Improvement - Web app - unfortunately I am unable to do so as I do not have database package due to visual studio error. *THIS WAS FIXED IN MAY 2023 USING BRAND NEW COMPUTER, THE ERROR WAS WITH VISUAL STUDIO AND FIREWALL*

  5.1 - Improvement to web user interface. Make the site look more interactive. 

### Issues and how they were tackled 
The web version of this application did not work. I have spent 5 weeks trying to fix it. I have tried deleting and re-installing visual studio, I have downloaded many different packages. I have also deleted and created "WebApps" project numerous times. 
10 days before the deadline I discovered that the issue was with my computer not giving visual studio access permissions hence why the database did not work.
This issue was fixed by me created new repository on a different computer. To view Student Marks Web Version source code visit this link. (https://github.com/MartinKonecny100128860/ConsoleAppsWebOnly/tree/master/WebApps) 

### Improvements Which Were Implemented
None