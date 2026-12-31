# Student-Result-Management-System
The Student Result Management System is a desktop-based application developed using Python, Flask, SQLite, HTML and CSS. It helps manage student details, subjects, marks and examination results. The admin can manage student records and enter marks, while students can view their marks, percentage and result status.

## Team Members
- Pawar Tanvi
- Kumbhar Sakshi
- Pawar Sarika
- Mane Shivani
- Mohite Pooja

## Tools & Technologies
- Python
- Flask
- SQLite
- HTML
- CSS
- Visual Studio Code

## Features of Student Result Management System

- Login and Authentication: Provides secure login facilities for students, teachers, and administrators.
- Student Information Management: Stores and manages student details such as name, roll number, class, department, and enrollment number.
- Marks Entry: Allows teachers to enter and update students' marks for different subjects.
- Result Calculation: Automatically calculates total marks, percentage, grades, and pass/fail status.
- Result Publication: Allows administrators to publish examination results online.
- Result Checking: Students can log in and view their examination results anytime.
- Result Download and Print: Allows students to download and print their mark sheets or result reports.
- Search and Filter: Provides options to search results using roll number, student name, class, or examination.
- Report Generation: Generates result reports for individual students, classes, and departments.
- Result Correction: Allows authorized staff to correct errors in marks and update results.
- Data Security: Protects student information and examination results from unauthorized access.
- Admin Dashboard: Provides administrators with a dashboard to manage students, teachers, subjects, marks, and results.

## User Stories

- Us1: As an admin, I want to log in securely so that I can access and manage the system.
- Us2: As an admin, I want to add, update, and delete student records so that student information remains accurate.
- Us3: As an admin, I want to publish examination results so that students can view their results online.
- Us4: As a student, I want to log in using my username and password so that I can access my account.
- Us5: As a student, I want to view my examination results online so that I do not need to visit the college.
- Us6: As a teacher, I want to log in to the system so that I can manage students' marks.
- Us7: As a teacher, I want to enter subject-wise marks so that students' examination performance can be recorded.
- Us8: As a teacher, I want to update incorrect marks so that student results remain accurate.

## Acceptance Criteria 

User Story 1: Student Login
- Given: The student has a registered account.
- When: The student enters a valid username and password.
- Then: The system should allow the student to log in successfully.

User Story 2: View Result
- Given: The examination result has been published.
- When: The student enters their roll number or opens the result section.
- Then: The system should display the student's marks, grades, and percentage.

User story 3: Download Marksheet
- Given: The student has logged into the system.
- When: The student clicks on the download option.
- Then: The system should download the student's mark sheet.

User Story 4: Invalid Login
- Given: The student enters incorrect login details.
- When: The student clicks on the login button.
- Then: The system should display an error message.
  
User Story 5: Add Student
- Given: The admin has logged into the system.
- When: The admin enters new student details and clicks on the save button.
- Then: The system should save the student information successfully.

User Story 6: Update Student Details
- Given: Student information already exists in the system.
- When: The admin updates the student details.
-Then: The system should save the updated information.

User Story 7: Delete Student 
- Given: A student record exists in the system.
- When: The admin selects the delete option.
- Then: The system should remove the selected student record after confirmation.

User Story 8:Publish Result
- Given: The examination results have been entered and verified.
- When: The admin clicks on the publish result button.
- Then: The system should make the results available to students.
  
User Story 9: Enter Marks
- Given: The teacher has logged into the system.
- When: The teacher enters students' subject-wise marks.
- Then: The system should save the entered marks successfully.

User Story 10: Update Marks
- Given: Student marks are already stored in the system.
- When: The teacher corrects and updates the marks.
- Then: The system should save the corrected marks.
  
User Story 11:View Student Performance
- Given: Student examination marks are available.
- When: The teacher opens the student performance section.
- Then: The system should display students' marks and grades.
  
User Story 12:Marks Validation
- Given: The teacher is entering examination marks.
- When: The teacher enters marks greater than the maximum marks or less than zero.
- Then: The system should display an error message and reject the invalid marks.
  
