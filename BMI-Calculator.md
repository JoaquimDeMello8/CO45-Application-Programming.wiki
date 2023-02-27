# Description
This application is a BMI calculator which calculates your BMI and outputs which weight class you belong in

# Design
## UML Activity Diagram
<img width="993" alt="image" src="https://user-images.githubusercontent.com/114756165/221620173-2e1b0b2c-3791-44dc-8876-1754ce03a583.png">

## UML Class Diagram
<img width="514" alt="image" src="https://user-images.githubusercontent.com/114756165/221657780-dd673bc6-e439-483b-8b43-9635208ed1cc.png">


# Testing
## Console Screen Shots
### Screen Shot 1
A screen shot of the code working by using metric units
<img width="982" alt="image" src="https://user-images.githubusercontent.com/114756165/221623737-57efabc2-7d47-4ab1-adf0-f988d929ea5c.png">

### Screen Shot 2
A screen shot of the code working by using imperial units
<img width="980" alt="image" src="https://user-images.githubusercontent.com/114756165/221624910-a649265a-743f-48ca-9ab7-bffb05976c60.png">

### Screen Shot 3
A screen shot of the user entering invalid measurements 
<img width="998" alt="image" src="https://user-images.githubusercontent.com/114756165/221658343-b0937422-c51f-434b-aec1-ae54e35599f9.png">

## BMI Chart Used
![image](https://user-images.githubusercontent.com/114756165/221658659-d7edf753-3c9a-40d2-b037-9cf92fb3f65d.png)

## Black Box Tests
### Metric Tests (kg, m)
|Test No|Proposed Test|Data Entered|Expected Result|Actual Result|
|-------|-------------|------------|---------------|-------------|
|01 |Underweight|1.8 (h) 50(w)|< 18.5 BMI|15.43 BMI|
|02 |Normal|1.75(h) 70(w)|< 25 BMI|22.86 BMI|
|03 |Overweight|1.6(h) 75(w)|< 30 BMI|29.30 BMI|
|04 |Obese I|1.75(h) 93(w)|< 35 BMI|30.37 BMI|
|05 |Obese II|1.5(h) 80(w)|< 40 BMI|35.56 BMI|
|06 |Obese III|1.65(h) 110(w)|40+ BMI|40.40 BMI

### Imperial Tests (lb, in)
|Test No|Proposed Test|Data Entered|Expected Result|Actual Result|
|-------|-------------|------------|---------------|-------------|
|01 |Underweight| 80(h) 130(w)|< 18.5 BMI|14.28 BMI|
|02 |Normal|75(h) 150(w)|< 25 BMI|18.75 BMI|
|03 |Overweight|65(h) 165(w)|< 30 BMI|27.46 BMI|
|04 |Obese I|60(h) 170(w)|< 35 BMI|33.20 BMI|
|05 |Obese II|57(h) 180(w)|< 40 BMI|38.95 BMI|
|06 |Obese III|55(h) 190(w)|40+ BMI|44.16 BMI

## Evaluation
### Improvements, extensions and limitations of my code
1. To save existing calculations
2. To make a graphical interface
3. An option to calculate BMI focused on children
4. To make my code more efficient
5. To offer this application to the public by hosting it on a web page