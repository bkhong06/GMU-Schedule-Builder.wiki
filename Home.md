# System Overview

The GMU Schedule Maker helps students quickly build and experiment with class schedules without the complexity of Patriot Web. Students can easily add, and remove courses with just a single click, which are instantly shown in a timetable. Students can easily explore multiple schedule combinations to find the best one that works for them. Additionally, the timetable allows students to see not only class time blocks, but also exact meeting times and room numbers — a useful tool for students navigating the first week of classes. 

## System Sketch 

![System Sketch](https://github.com/user-attachments/assets/bbc5907c-2b53-497e-8f47-f82d1a4ce1ef)

Users can search for classes via a search bar. The search bar filters for classes that fit the students' search criteria (using the GMU Course List as the source of such information). Students can add any class from the filtered classes displayed. This adds a class into a schedule list, which is a table listing each class the student has, including important information such as instructor information, modality, etc. Students can easily delete classes using this schedule list. This schedule list is used by the time table to visually display the times of each class using time blocks on a weekly calendar. It changes whenever the schedule list is added to or deleted from. Students can interact with the timetable to export it. 

# Feature List
### 1. Course Search and Filtering
Students will search for courses via a search bar with either the course code (i.e. CS 112) or course name. Additional settings in the search bar can filter courses via meeting times, campus, modality (in-person, asynchronous, online). The filtered courses will be displayed in a table format below the search bar. 
### 2. Course Schedule List
Students can add courses from the results of the search filter with a single click. Students can also remove courses from the list with a single click. Courses are displayed in list format, with key information such as number of credits per course and total credits. The list can flag time conflicts and missing linked courses (i.e. missing lab). 
### 3. Course Timetable
The course listing is displayed on a large timetable. Each course block not only lists its course code but also the room number and exact start and end times. 
### 4. Schedule Export
Students will be able to export the schedule time table and list into a PDF.

# Feature 1: Course Search and Filtering Storyboards

### 1. User Story 1: “As a GMU student, I want to search for courses by typing either a course code or a course name so that I can find classes quickly without memorizing every course number."

![storyboard1](https://github.com/user-attachments/assets/ccc3dbac-55f4-44c3-b024-f717f85afa43)

### 2. User Story 2: “As a GMU student with a long commute, I want to easily filter courses by meeting times so that I can avoid early morning or late evening classes."

![Brainstorm Storyboard Whiteboard (1)](https://github.com/user-attachments/assets/83dbb76c-15d2-4454-9126-48d9e55ce2fe)

### 3. User Story 3: “As a GMU student who also works, I want to be able to filter my courses on specific days, so it doesn’t conflict with my work schedule.”

![Ariel storyboard](https://github.com/user-attachments/assets/4dd27f65-7664-4635-b75e-092af9ae2fae)

### 4. User Story 4: “As a GMU student who works part-time, I want to filter search results by modality (in-person, online, or asynchronous) so that I can find sections that fit around my work schedule, especially asynchronous ones.”

![storyboard_page-0001](https://github.com/user-attachments/assets/c72f41c7-d69a-44c6-9b4f-c41ebf412f77)

### 5. User Story 5: “As a GMU student who takes classes at multiple campuses, I want to filter courses by campus location so that I can plan a schedule where all my classes are at the same campus on the same day."

![Filter by Campus v3_page-0001](https://github.com/user-attachments/assets/146b46e0-8f58-49e2-859a-16d3ed5aa109)

# Use Cases

## Use Case Diagram

![UseCaseDiagram drawio 2 (2)_page-0001](https://github.com/user-attachments/assets/685ee6ef-5766-4d1c-b5c2-e5cc2bd7d6a9)

## Use Cases Description

* Use Case 1: Search For Course 
  * Students can search for course via abbreviated department number and course number (i.e. CS 110) or course title (Essentials of Computer Science)
  * Use Case 1a: Search for Course within specified time
    * Student can search for courses within a time period (e.g 9:00 AM to 12:00 PM)
  * Use Case 1b: Search for Course within specified days of the week
    * Student can search for courses that occur on specified days (e.g. courses that occur on both Mondays and Wednesdays) 
  * Use Case 1c: Search for Course with specified modality
    * Student can search for courses with classroom style (e.g. in-person, online, asynchronous) 
  * Use Case 1d: Search for Course with specified campus
    * Student can search for courses within a specific GMU campus (e.g. Fairfax, Arlington, Online, etc.) 
* Use Case 2: Edit Schedule
  * Student can change their planned schedules 
  * Use Case 2a: Add Course
    * Student can append a course to their schedule 
  * Use Case 2b: Remove Course
    * Student can delete a course from their schedule
* Use Case 3: Display Timetable
  * After student edits schedule, a time table is displayed that uses colored blocks to visually indicate when certain classes occur 
  * Time blocks indicate exact start and end times and room number 
* Use Case 4: Export Schedule as PDF
  * Exports a time table and a tabular listing of classes as a PDF to download 
* Use Case 5: Load course listing 
  * Data for all available courses for the term is extracted from the GMU Registrar
* Use Case 6: Edit course listing
  * System Administrators can modify the course listing (useful when courses haven't been loaded correctly from the registrar or a change has occurred) 
  * Use Case 6a: Remove Course
    * Deletes course entirely from course listing 
  * Use Case 6b: Add Course
    * Appends course to course listing 
  * Use Case 6c: Edit Course Information 
    * Modify information of a course (e.g. course title, meeting time, instructor, etc.) 
   