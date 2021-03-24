# Description
---------------------------------------------------------------------------------------------------------------------------------------------------------

## 1. UML Activity Diagram
### The activity of the class.
![Avtivity_UML](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Stduent_Application/Activity_UML_diagram.jpg)

## 2. UML Class Diagram
The UML diagram of the class
![UML Diagram](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Stduent_Application/UML_Diagram_Student_Grade.png)

## 3. Console Testing: Screen Shots
### Page Heading and the Menu
![Page Heading](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Dispaly_Heading.png)
### Student Successfully added to the list.
![Student_add](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Stduent_Application/Student_Successfully_Added.png)
### Duplicate Student addition to the List error
![Duplicate_error](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Stduent_Application/Duplicate_Id_Exception.png)
### When a user uses an invalid key that is not represent the command the error message appears.
![User_Invalid_Command](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Stduent_Application/Invalid_Choice_select.png)
### The Grade profile of the Grades as how many students allocated to which grade.
![Grade_Profile](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Stduent_Application/Grade_Profile.png)
### The Mean, Maximum and Minimum of the student list.
![Mean, Max and Min](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Stduent_Application/Mean_Max_and_Minimum_Mark.png)
### Print all student on the list.
![Print_All](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Stduent_Application/Print_All_Students.png)


## 4. Unit Testing
## 5. Web App Screen Shots 
### Main Page
![Main Page](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Stduent_Application/web_Application/Main_Page.png)
### Create the student object
![Create Student object](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Stduent_Application/web_Application/Web_App_Create.png)
### Delete the Student Object
![Delete The Student Object](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Stduent_Application/web_Application/Web_App_Delete.png)
### Details of student object
![Details of the Student](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Stduent_Application/web_Application/Web_App_Details.png)
###  Edit the Student Object
![Edit the student](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Stduent_Application/web_Application/Web_App_Edit.png)
### Print all students in the data
![Print all](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/Stduent_Application/web_Application/Web_App_Print_all.png)
## 6. Testing: Black Box 
### 6(a). Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Student id | id = 28 | 28 | 28 | ok |
| 02 | student id | id = 59| 59 |  59|ok |
| 03 | Student id | 60 | 60 | 60  | ok|
| 04 | Student Name | Name = "Yamin Hassan" | "Yamin Hassan" | "Yamin Hassan"| ok |
| 05 | Student Name | Name = "John Pine" | "John Pine" |  "John Pine"| ok|
| 06 | Student Name  | Name = "Johny Bravo"| "Johny Bravo" | "Johny Bravo" | ok|
| 07 | Student Mark | Mark = 58 |  58 | 58| ok|
| 08 | Student Mark | Mark = 55 | 55 | 55 | ok|
| 09 | Student Mark | Mark =85 | 85|85  | ok|
| 10 | Studennt Grade| Grade = C | C | C | ok|
| 11 | Studennt Grade | Grade = C | Grade = C | Grade = C | ok|
| 12 | Studennt Grade | Grade = A | Grade = A| Grade = A|ok |
### 6(b). Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid choice | choice = 7 | Error Message| Please enter a from the choice below | The choice is 1 to 4 | 
| 02 | Invalid Choice | choice = 5 | Error Message | Please enter a from the choice below | The choice is 1 to 4 | 
| 03 | Invalid choice | choice = 10 | Error Message |Please enter a from the choice below | The choice is 1 to 4 | 
| 03 | Duplicate data | id = 28 | Error Message | please enter unique Id | The program identifies the duplicate entry|

## 7. Evaluation
1. The Application potentially can add more Classes and form a real-life interaction.
2. The console Application cannot store data, but if it can there can be a class the can analyze the data.
