# Description
_____________________________________________________________________________________________________________________________________________________
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example, it will convert a distance measured in miles into the same distance measured in feet.

## 1. UML Activity Diagram
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Uml_activity_distanceConverter.png)

## 2. UML Class Diagram
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Uml_App1.png)
## 3. Console Testing: Screen Shots
![screen Testing](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Image_1_Distance_converter.png)

![screen Testing](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Image_2_Distance_converter.png)

![screen Testing](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Image_3_Distance_converter.png)

![screen Testing](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Image_4_Distance_converter.png)

![screen Testing](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Image_5_Distance_converter.png)

![screen Testing](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Image_6_Distance_converter.png)

![screen Testing](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Image_7_Distance_converter.png)

![screen Testing](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Image_8_Distance_converter.png)

![screen Testing](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Image_9_Distance_converter.png)

![screen Testing](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Image_10_Distance_converter.png)

![screen Testing](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Image_11_Distance_converter.png)

## 4. Unit Testing
![Unit Test: Distance Converter](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Unit_Test_Distance_Converter.png)

## 5. Web App Screen Shots 
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/DistanceConverter_page.png)

## 6. Testing: Black Box 
# Testing: Black Box 
## 6(a). Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280 | ok |
| 02 | Miles to Feet | miles = 2.0 | 10560 |  10560|ok |
| 03 | Feet to Miles | feet = 5280 | 1.0 | 5280 | ok|
| 04 | Feet to Miles | feet = 10560 | 2.0 | 2.0 | ok |
| 05 | Miles to Metres | miles = 1.0 | 1609.34 |  1609.34| ok|
| 06 | Miles to Metres | miles = 2.0 | 3218.69 | 3218.69 | ok|
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 1.0 | ok|
| 08 | Miles to Metres | metres = 3218.69 | 2.0 | 2.0 | ok|
| 09 | Metres to Feet | metres = 1.0 | 3.28|3.28  | ok|
| 10 | Metres to Feet | metres = 2.0 | 6.56 | 6.56 | ok|
| 11 | Feet to Metres | feet = 3.28 | 1.0 | 1.0 | ok|
| 12 | Feet to Metres | feet = 6.56 | 2.0 | 6.56 |ok |

## 6 (b) Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Please enter a number | please type in a number | | 
| 02 | Invalid unit | choice = 55 | Error Message | please type in a number |please type in a number |
| 03 | Invalid number | choice = "miles" | Error Message | please type in a number | |

## 7. Evaluation
1. There are limitations because of the decimal places and it can be rectified by more unit testings.
2. The web app can also have a graphic view as it will help visualise the data.
3. The Bmi application can have more options for the different ethnicities as their limitations.