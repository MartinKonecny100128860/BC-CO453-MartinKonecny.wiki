# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application ✅
2. Prompts the use to enter their weight and height. ✅
3. Calculates and displays their BMI value. ✅
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below ✅

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units ✅      
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.✅
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02 ✅
8. Displays a message explaining to BAME groups their extra risks. ✅
9. Outputs error message when an invalid number is entered ✅
10. Outputs an error message when an invalid choice is entered ✅

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator ✅
12. Adding adjustments for BAME, and Children ❌

## Design
### UML Activity Diagram
![Activity Diagram](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/CO453App2-ActivityDiagram.png)
### UML Class Diagram
![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/App02.png)
## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/BMI-SS-1-2.png)  

Screenshot 1 - Once the user starts the main program the user will then select BMI Calculator App and will be prompted with a selection between Metric and Imperial

Screenshot 2 - On this screenshot the user is able to input their height and weight in *metric units* (Centimetres and Kilograms.)
Once the user inputs their values in the app will display the result with their index and a BMI which is rounded from the index as well as the category they are in i.e underweight, normal range, overweight, obese etc.) 
Bame and Health messages are also displayed under the actual BMI. 

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/BMI-SS-3-4.png)  

*NEEDS FIXING WRONG SCREENSHOT*

Screenshot 3 - On this screenshot the user is able to input their height and weight in *imperial units* (Feet, Inches, Stones & Pounds.)
Once the user inputs their values in the app will display the result with their index and a BMI which is rounded from the index as well as the category they are in i.e underweight, normal range, overweight, obese etc). 
Bame and Health messages are also displayed under the actual BMI.

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/BMI-Error.png)

Screenshot 5 -This screenshot shows an error message. If the user inputs any other choice than 1 and 2 an error message will appear and the user will be prompted to make a selection again.

Screenshot 6 - This screenshot shows another error message. Once the user makes selection between metric and imperial units they will be prompted to enter their height and weight, if the user inputs anything other than numbers an error (i.e. letters, symbols and negative numbers) message will appear and the user will be prompted to try again

![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/BMINewfeatureSS.png)

Due to finishing all apps with a lot of time left I have decided to implement this feature on all the apps. This feature prompts the user weather they want to calculate their bmi again or exit to main menu.


[![](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Thumbnail-App01.png)](https://youtu.be/L1mTDIXmPcQ)
***YouTube video I created which is showcasing the application and its features***
### Web Screen Shots 
  
<img src="https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/BMI-Web-SS-Imperial.png" width="1200" /> 

This web screenshot shows my web front end, the first image from the left shows the main menu / index page where the user is able to select an app by clicking on the button. Middle image shows the user inputting their height and weight. Third image from the right shows another page displaying the bmi as well as the health / bame message.   
    
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
![Underweight 1](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/ConsoleAppTest2BMI.png)  

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Extension - A better BMI Option for children, toddlers and pregnant women
2. Improvement - A better web experience with more messages and perhaps some factual information about health categories depending on a country.
3. Improvement - This app could use some sort of database which would store users BMI over time to see if the user is getting healthier
4. Improvement - This app could have an option to go back if the user accidently mistyped their height/weight
5. Improvement - This application could be refactored further to improve the code quality.

### Issues and how they were tackled 
There were no issues with this application. 

### Improvements Which Were Implemented
After user gets their result I have added a function which allows the user to select to either calculate bmi again or exit to console app menu.