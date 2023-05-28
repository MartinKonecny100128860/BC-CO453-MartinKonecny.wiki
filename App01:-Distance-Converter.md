# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer. ✅
2. Input any valid distance measured in miles ✅
3. Convert that distance into feet ✅
4. Output the equivalent distance in feet ✅
5. Input a distance in feet and convert it to miles ✅    
6. Input a distance in miles and convert it to metres ✅    

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

 7. Prompt the user to select which unit to convert from (Miles, Feet or Metres) ✅
 8. Prompt the user to select which unit to convert to (Miles, feet or Metres) ✅
 9. Convert the from distance entered into the to distance using the selected units. ✅
10. Output the distance in the to distance units. ✅    
11. Output an error message when an invalid distance is entered ✅
12. Output an error message when an invalid unit choice is entered ✅

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

13. A Mobile Phone App version of the distance converter ✅

14. A console version that offers a choice of at least 6 different units of length ❌ 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram
![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/CO453App1-ActivityDiagram.png)

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/CO453MilesToFeet.png)
### Class Diagram
![ClassDiagram](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/App01_Classes.png)

## Required Screen Shots
### Screen Shot 1 
Sample conversion of of the three distance units

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/DistanceFeet.png)

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/DistanceMeters.png)

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/DistanceMiles.png)

### Screen Shot 2 & Screen Shot 3

Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.
Entering an invalid distance. 

This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/DistanceError.png)

The screenshot on the left prompts the user to select one of three options, if the user inputs anything other than 1, 2 or 3 an error message will appear

The screenshot on the right prompts the user to input the distance value, if the user inputs letters or negative numbers an error message will appear

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/DistanceNewFeature.png)

This screenshots shows a new feature I have added which prompts the user weather they want to convert again or exit to main menu.

### Screen Shot 4
![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/DistanceC..png)

The feature doesn't work due to an error with my visual studio. Each time the user clicks on calculate the page refreshes without result.


[![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Thumbnail-App01.png)](https://youtu.be/maZ-uCAM1jg)
*YouTube video showcasing all the features.*


## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/ConsoleAppTest1.png)

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 | 10560 | All good |
| 02 | Feet to Miles | feet = 10560 | 2.0 | 2.0 | All good |
| 03 | Miles to Metres | metres = 2.0 | 3218.69 | 3218.69 | All good |
| 04 | Metres to Miles | metres = 3218.69 | 2.0 | 2.0 | All good |
| 05 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 | All good |
| 06 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0 | All good |
| 07 | Miles to Feet | miles = 1.0 | 5280 | 5280 | All good |
| 08 | Feet to Miles | feet = 5280 | 1.0 | 1.0 | All good |
| 09 | Miles to Metres | metres = 1.0 | 1609.34 | 1609.34 | All good |
| 10 | Metres to Miles | metres = 1609.34 | 1.0 | 1.0 | All good |
| 11 | Metres to Feet | metres = 1.0 | 3.28084 | 3.28084 | All good |
| 12 | Feet to Metres | feet = 3.28084 | 1.0 | 1.0 | All good |
### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat| ok | All good |
| 02 | Invalid distance | miles = -50 | Error Message & repeat | ok | All good |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | ok | All good |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement - Extra units such as Kilometres, inches and yards could be added to this Distance Converter App which would make the app better in many different aspects such as usability. 

2. Limitation - This app is fully functioning when being "ran" using visual studio, the limitation here is the UI. Some users might struggle to read the letters since I selected magenta font colour, the font it self is quiet small as well.

3. Improvement - This app could heavily benefit from fully working web front-end, the current web front end is NOT working due to visual studio error where some packages are apparently missing.

4. Improvement - Further input validation for instance if the user selects to convert from feet to feet they should get an error message. 

5. Extension - Multi-Language extension, the app could be in top 3 most spoken languages to ensure everyone can use it.

### Issues and How They Were Tackled 
The only issue I had was with the web version. For some odd reason I could not get it working. According to my research the issue was with visual studio 2022.

### Improvements Which Were Implemented
I have added a function which lets the user make a selection after conversion is complete. The user can either convert again or exit back to main console app selection.


