# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children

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

*Please replace this example console screen shot*    

![Underweight 1](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test3-BMI1-Underweight.png)

*Metric Calculation*

![Underweight 1](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test3-BMI1.1-Underweight.png) 

*Imperial Calculation*

![Underweight 1](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test3-BMI2-Normal.png) 
 
*Metric* 

![Underweight 1](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test3-BMI2.1-Normal.png) 

*Imperial*

![Underweight 1](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test3-BMI3-Overweight.png)  

*metric*

![Underweight 1](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test3-BMI3.1-Overweight.png) 

*imperial*

![Underweight 1](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test3-BMI4-Obese1.png)  
   
![Underweight 1](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test3-BMI4.1-Obese1.png) 

![Underweight 1](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test3-BMI5-Obese2.png) 

![Underweight 1](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test3-BMI5.1-Obese2.png)  
  
![Underweight 1](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test3-BMI6-Obese3.png)

![Underweight 1](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/Test3-BMI6.1-Obese3.png)

![Underweight 1](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/BMI-Error1.png)  

![Underweight 1](https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/BMI-Error2.png)      

### Web Screen Shots 
*Please replace or remove these web example screen shots*  
  
<img src="https://github.com/MartinKonecny100128860/BC-CO453-MartinKonecny/blob/master/ConsoleAppProject/Images/BMI-Web-SS-Imperial.png" width="1200" />    
    
    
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
5. Limitation - Currently this app doesn't have a function / method that would return the user back to "select metric / imperial" units instead as soon as the user gets their bmi the app shuts down.