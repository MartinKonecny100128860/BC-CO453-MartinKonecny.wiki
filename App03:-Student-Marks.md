# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
## Basic Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
## Advanced Features
4. Calculate and display the mean mark, the minimum mark and the maximum mark
5. Calculate and display a grade profile (the percentage of students obtaining each grade)     
## Outstanding Features
6. A Mobile phone version of the App which can save, open and edit the student and their marks
7. Add code to display the student grades as a pie chart.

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
*Screen shots to be inserted by the student, should include examples of each of the 3 output methods using a unique list of student names*

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test4-SM1-InputMarks.png)

*This screenshots shows the menu as well as the user assigning grades to each student*

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test4-SM2-OutputGrade.png)

*This screenshot shows the output of every students and the grade they received*

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test4-SM3-OutputStats.png)

*This screenshot shows the statistics for the grades*

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test4-SM4-OutputGP.png)

*This screenshot shows the grade profile of every grade achieved by student*

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test4-SM5-OutputMarks.png)

*This screenshot shows the mark of every student*

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test4-SM6-Exit.png)

*This screenshot shows the exit function to the main program*

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test4-SM7-Error1-UH.png)

*This screenshot shows the error message if the user selects option other than 1-6 in the student marks menu*

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test4-SM8-Error2-IM.png)

*This screenshot shows the error message if the user inputs higher number than 100 in the input marks function*

### Results of Unit Testing
![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/ConsoleAppTest3.png)
## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement - Function where the user is able to input new students and remove them.
2. Improvement - Web app - unfortunately I am unable to do so as I do not have database package due to visual studio error.
3. Improvement - Ability to edit student marks in case wrong mark was inputted. 
4. Improvement - Username / password for security reason, so that these marks can be inputted by the authorised staff and not just anyone. 
5. Improvement - Listing the outputs in order for example, listing the student names in alphabetical order, or outputting the grade from lowest to highest.