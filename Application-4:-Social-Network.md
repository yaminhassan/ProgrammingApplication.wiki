# Description
_________________________________________________________________________________________________________________________________________________________

## 1. UML Activity Diagram
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/SocialMedia_Activity_Uml.png)

## 2. UML Class Diagram
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/SocialMedia_UML.png)
## 3. Console Testing: Screen Shots
### 3.1 Criteria No 1: Add message To the List
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No_1_Add%20Message%20Post.png)
### 3.2 Criteris No 2: Add Photo To the List.
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No_2_Add%20Photo%20Post.png)
### 3.3 Criteria 3: Display all Post Photo and Messgaes (1-5)
### 1
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No__3_Display_all_Posts(1-5).png)
### 2
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No__3_Display_all_Posts(2-5).png)
### 3
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No__3_Display_all_Posts(3-5).png)
### 4
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No__3_Display_all_Posts(4-5).png)
### 5
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No__3_Display_all_Posts(5-5).png)
### Criteria No 4 Display Post By User Name.
### a. Display by username Message post
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No_4_Display_By_User(1-2).png)
### b. Display by User photo Post
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No_4_Display_By_User(2-2).png)
### Criteria No 5:Display Post By day and time.
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No_5_Display_By_DateAndTime(2-2).png)
### Criteria No 6: Find Post By Id:
### Find by Message Id
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No__6_Find_By_Messageid(1-2).png)
### Find by Photo Id.
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No__6_Find_By_Photoid(2-2).png)
### Criteria No 7: Remove Selected Posts.
### Remove Message Posts.
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No__7_Remove_Message(1-2).png)
### Remove Photo Posts.
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No__7_Remove_Photo(2-2).png)
### Criteria no 9: Add comments to Posts.
### Add comments to Message post.
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No___8_AddComment_Message(1-2).png)
### Add Comments to Photo Posts.
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No___8_AddComment_Photo(2-2).png)
### Criteria No 9: Like and un Like Posts.
### Like Message Post.
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No___9_Like_Message(1-4).png)
### UnLike the Message Post.
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No___9_UnLike_Message(2-4).png)
### Like Photo Post.
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No___9_Like_Photo(3-4).png)
### Unlike Photo Post.
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/Critaria_No___9_UnLike_Photo(4-4).png)

## 4. Unit Testing


## 5. Web App Screen Shots 
### Home Page
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/WebPage-Home.png)
### Create Photo Post
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/WebPage-Create_Photopost.png)
### Display all posts
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/All-Posts.png)
### Create Message Post
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/WebPage-Post_Messagepost.png)
### Delete Posts
![](https://github.com/yaminhassan/ProgrammingApplication/blob/master/ConsoleAppProject/Images/SocialMedia-Application/WebPage-Delete_Post.png)
## 6. Testing: Black Box 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Message Post | Author: Yamin Hassan, Message: " The greatest glory..." | Message Post added | Message Post added | The post generate auto-generated id and add the message post |
| 02 | Add Photo Post  | Author: James John, File Name: image.jpg, Caption: My first photo| Photo Post added |  Photo Post added|The photo post added to the list |
| 03 | Display All Posts | Input: 5 | All 20 Posts Display | All 20 Posts displayed on the screen | Successful|
| 04 | Display by UserName | Input : 3 | Display Post by Author | Displayed all authors with ids  | Successful|
| 05 | Display by Date | Input: 2 | Display Posts by Time | Displayed all Posted by date  | Successful|
| 06 | Find Message Post By Id | Input: 11, Input Id = 1 | Find the Id | Find Id and displayed on-screen  | Sucessful|
| 06(a) | Find Photo Post By Id | Input: 11, Input Id = 10  | Find the id| Find the id 10 and Displayed on screen  | Sucessful|
| 07 | Remove Message Post  | Input: 4, Input Id = 1  | Remove id 1 from the list  | Id 1 Removed from the list  | Successful|
| 07(a) | Remove Photo Post  | Input: 4, Input Id = 10  | Remove id 10 from the list  | Id 10 Removed from the list  | Successful|
| 08 | Comment on the Message Post | Input: 1, Input Id = 2, Input = It is my first comment.. | Post comment on post | The comment Posted on the post  | Successful|
| 08(a) | Comment on the Photo Post | Input: 1, Input Id = 15, Input = Nice Photo! | Post comment on post | The comment Posted on the post  | Successful|
| 09 | Like the Message Post | Input: 9 input id = 2 | Liked the id 2 | Id 2 liked   | Successful|
| 09(a) | UnLike the Message Post | Input: 10 input id = 2 | UnLiked the id 2 | Id 2 Unliked   | Successful|
| 09(b)| Like the Message Post | Input: 9 input id = 15 | Liked the id 15 | Id 15 liked   | Successful|
| 09(c) | UnLike the Message Post | Input: 10 input id = 15 | UnLiked the id 15 | Id 15 Unliked   | Successful|
### 6(a). Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Message Post | Author: Yamin Hassan, Message: " The greatest glory..." | Message Post added | Message Post added | The post generate auto-generated id and add the message post |
| 02 | Add Photo Post  | Author: James John, File Name: image.jpg, Caption: My first photo| Photo Post added |  Photo Post added|The photo post added to the list |
### 6(b). Invalid Data
| 02 | Choose Menu  | 15| Error Message |  Please select from one of the options above| un successful |
## 7. Evaluation
a. The application is a prototype, and potentially can be extended to a full-scale website.

