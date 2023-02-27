Welcome to my Distance Converter Page
# Description 
This application is a distance converter where you can choose the from/to measurement with a choice of 6 units and the program will output the conversion
# Design
## UML Activity Diagram
<img width="993" alt="image" src="https://user-images.githubusercontent.com/114756165/221046766-1166c767-c3bb-4a9a-9086-2ce27c76fea4.png">

## UML Class Diagram
<img width="211" alt="image" src="https://user-images.githubusercontent.com/114756165/221669381-3864e0af-b79a-479b-a97f-6172f120754a.png">

# Required Screen Shots
## Screen Shot 1
A screen shot of the code working with correct conversions

<img width="728" alt="image" src="https://user-images.githubusercontent.com/114756165/221368869-2dea7c41-d377-477b-a212-394f7556be62.png">

## Screen Shot 2
A screen shot of invalid choice of distance

<img width="277" alt="image" src="https://user-images.githubusercontent.com/114756165/221369280-8bc4fa9a-6dfc-4b01-9bfd-c5438031ff46.png">

## Screen Shot 3
A screen shot of invalid choice of unit distance

<img width="619" alt="image" src="https://user-images.githubusercontent.com/114756165/221369371-61daaf76-dedb-4289-9276-76ff5869087a.png">

## Screen Shot 4
A screen shot of outstanding features

<img width="612" alt="image" src="https://user-images.githubusercontent.com/114756165/221369485-519dbb98-640a-43a6-9277-90b98734a846.png">

# Blackbox Testing
## Valid Blackbox Testing

|  Test No  |    Proposed Test     |    Data Entered   |   Expected Result   |    Actual Result    |
|-----------|----------------------|-------------------|---------------------|---------------------|
|    01     |  Miles to Feet| 1 | 5280 | < |
|    02     |  Miles to Metres| 1 | 1609.34 |  < |
|    03     |  Miles to Inches| 1 | 63360 |  < |
|    04     |  Miles to Kilometres| 1 | 1.60934 |  < |
|    05     |  Miles to Centimetres| 1 | 160934 |  < |
|    06     |  Feet to Miles| 1 | 0.000189394 |  < |
|    07     |  Feet to Metres| 1 | 0.3048 |  < |
|    08     |  Feet to Inches| 1 | 12 |  < |
|    09     |  Feet to Kilometres| 1 | 0.0003048 |  < |
|    10     |  Feet to Centimetres| 1 | 30.48 |  < |
|    11     |  Metres to Miles| 1 | 0.000621371 |  < |
|    12     |  Metres to Feet| 1 | 3.28084 |  < |
|    13     |  Metres to Inches| 1 | 39.3701 |  < |
|    14     |  Metres to Kilometres| 1 | 0.001 |  < |
|    15     |  Metres to Centimetres| 1 | 100 |  < |
|    16     |  Inches to Miles| 1 | 0.00001578282 |  < |
|    17     |  Inches to Feet| 1 | 0.0833333 |  < |
|    18     |  Inches to Metres| 1 | 0.0254 |  < |
|    19     |  Inches to Kilometres| 1 | 0.00002540005 |  < |
|    20     |  Inches to Centimetres| 1 | 2.54 |  < |
|    21     |  Kilometres to Miles| 1 | 0.621371 |  < |
|    22     |  Kilometres to Feet| 1 | 3280.84 |  < |
|    23     |  Kilometres to Metres| 1 | 1000 |  < |
|    24     |  Kilometres to Inches| 1 | 39370.1 |  < |
|    25     |  Kilometres to Centimetres| 1 | 100000 |  < |
|    26     |  Centimetres to Miles| 1 | 0.00000621504 |  < |
|    27     |  Centimetres to Feet| 1 | 0.0328084 |  < |
|    28     |  Centimetres to Metres| 1 | 0.01 |  < |
|    29     |  Centimetres to Inches| 1 | 0.393701 |  < |
|    30     |  Centimetres to Kilometres| 1 | 0.00001 |  < |


## Invalid Blackbox Testing
|  Test No  |    Proposed Test     |    Data Entered   |   Expected Result   |    Actual Result    |
|-----------|----------------------|-------------------|---------------------|---------------------|
|    01     |  Invalid distance | 5y | Error message | Error message |
|    02     |  Invalid distance choice | 9 | Error message |  Error Message |

# Evaluation
## Improvements, extensions and limitations of my code
1. Make my code shorter and more efficient
2. Be able to save conversions
3. Be able to do more than one conversion in the running code
4. To create a graphical user interface for my conversion
5. Hosting a web page for people to use my conversion application