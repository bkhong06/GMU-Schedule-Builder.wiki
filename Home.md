# System Overview

The GMU Schedule Planner helps students quickly build and experiment with class schedules without the complexity of Patriot Web. Students can easily add, and remove courses with just a single click, which are instantly shown in a timetable. Students can easily explore multiple schedule combinations to find the best one that works for them. Additionally, the timetable allows students to see not only class time blocks, but also exact meeting times and room numbers — a useful tool for students navigating the first week of classes. 

## System Sketch 

![System Sketch (1)](https://github.com/user-attachments/assets/14fe4d5a-20e7-48e2-a5ae-f8eb6d30d909)

Users can search for classes via a search bar. The search bar filters for classes that fit the students' search criteria (using the GMU Course List as the source of such information). Students can add any class from the filtered classes displayed. This adds a class into a schedule list, which is a table listing each class the student has, including important information such as instructor information, modality, etc. Students can easily delete classes using this schedule list. This schedule list is used by the time table to visually display the times of each class using time blocks on a weekly calendar. It changes whenever the schedule list is added to or deleted from. 

# Feature List
### 1. Course Planner 

The course planning tool allows GMU students to build a schedule that fit their personal and academic needs. Students search for courses via a search bar with either the course code (i.e. CS 310) or course name (i.e Data Structures). Below the search bar, cards are displayed showing each class that match the search criteria as well as other important information (instructor, times, modality, and campus). A filter tab can be used to further refine results to fit a students' time and location constraints. Students add course from that card, which are instantly added to a timetable. The timetable allows students to notice any time conflicts, large/small gaps between classes, and adjust according to their needs. Each block in the time table shows the class name, exact start and end times and meeting location, making it useful for those navigating classes during the first few weeks. Students can also view their classes in a list format, allowing students to view more detailed information about their added classes not listed in the time table, such as number of credits, section number, and special course notes. 

### 2. Course Loader and Manager 

Administrators will be able to load in the courses from the GMU course registrar. Once they are loaded in, administrators can add and delete courses as well as modify course attributes. Administrators can ensure that course information is correct and up-to-date, so students' planned schedules are accurate. 

# Consolidated Storyboard for Feature 1: Course Planning

![Consolidated Storyboard (8)](https://github.com/user-attachments/assets/25e60b9e-b154-4ae5-862f-110d8bbd4746)

# Use Cases

## Use Case Diagram

![UseCaseDiagram (1)](https://github.com/user-attachments/assets/f26bc0c6-72b9-45ec-9f43-205f2f4bde6e)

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
* Use Case 3: View Timetable
  * After student edits schedule, a time table is displayed that uses colored blocks to visually indicate when certain classes occur 
  * Time blocks indicate exact start and end times and room number 
* Use Case 4: Load course listing 
  * Data for all available courses for the term is extracted from the GMU Registrar
* Use Case 5: Edit course listing
  * System Administrators can modify the course listing (useful when courses haven't been loaded correctly from the registrar or a change has occurred) 
  * Use Case 5a: Remove Course
    * Deletes course entirely from course listing 
  * Use Case 5b: Add Course
    * Appends course to course listing 
  * Use Case 5c: Edit Course Information 
    * Modify information of a course (e.g. course title, meeting time, instructor, etc.)  

# Revised Use Case Diagram Sprint 1

![UseCaseDiagram](https://github.com/user-attachments/assets/2ae8f3d8-dee0-4bb0-8a7a-29d30e10bc5f)

For our use case diagram, we added an enable list view use case. We decided this because users can add asynchronous courses to their schedule; however, asynchronous courses cannot be viewed on the timetable, which makes it hard to confirm if they have been added and remove them. It also provides extra value by allowing users to see more detailed information. This is discussed in Feature 1: https://github.com/bkhong06/GMU-Schedule-Builder/issues/1#issue-4050244034. We also added a generalization arrow to connect load courses to the edit course use case, as it is a specific case of editing courses. We wanted to clearly indicate that the system admin can choose to load in courses. This is discussed in Feature 2: https://github.com/bkhong06/GMU-Schedule-Builder/issues/27#issue-4202166862. 

# Challenges Faced 

The main challenge we faced was ensuring our GUI fit a variety of screens, especially if it was on a mobile device. We couldn't figure out a way to fit both the calendar and the search feature on the same screen without one covering the other up. We also had trouble implementing the logic for the meeting time filter. By allowing our users to type the time, it resulted in a bunch of edge cases that were difficult to keep track of (whether the user entered valid time, whether the time range is valid, etc.). It also made making errors from the standpoint of the user easier.

# Implementation Summary

The implementation consists of three main files: index.html, styles.css and script.js. index.html outlined the main structure of the website. styles.css set up the overall presentation (layout, colors, font, etc.). script.js implemented the logic for the search/filtering and timetable.  

# Project Deliverable 04 Sections

## Change Log

For Project Deliverable 03, we stuck to a simple HTML, CSS and JavaScript website. However, right after submitting the deliverable, we realized that putting the UI and business logic inside JavaScript file would make it much harder to manage our software's complexity and expand upon our code base. We also didn't have a database, so user data wouldn't persist. Thus, we implemented a layered architecture. We used React to connect the UI to the business logic, and we used Firebase to connect the business logic to our database. We separated the code into smaller portions that separated the UI from the business logic. Furthermore, also right after submitting Project Deliverable 03, we noticed that there were structures that grouped related data together. We figured that by switching to TypeScript, we could have an easier way to define these structures while also making it much easier to catch type errors and refactor our code overall. To accommodate this change, we changed the extension of each .js file to a .ts or .tsx, added types as necessary in existing code, and added a custom types file called types.ts to contain special structures. 

## Technology Used

* HTML (Used for Layout)
* CSS (Used for Styling)
* TypeScript (Used for Business Logic)
* React (UI Framework)
* Firebase (Database)
* Vite (Build Tool) 

## Contributions and Design Decisions 

The work was divided across three different features. Originally, the following were separate functionalities combined into one massive feature as that was what the GTA suggested. However, since each component brought a clear value to the user, the professor said that it made more sense to delegate each component as a feature. The three features are as follows: the enhanced search bar, the course list, and the time table. 

To evenly divide the work, we first delegated one person to work on each feature. The remaining team members then would work on bits and pieces across the entire code. For instance, the team leader (Bradley Khong) would primarily work refactoring the code to fit a layered architecture and connecting the code to a database. The other team member, Evan, would help with the logic for particularly tricky areas of each feature, such as detecting time conflicts and converting text-based meetings times to minute-based values that could be used in a timetable. 

Contributions are summarized below.

| Team Member | Component | Files | Contribution | Diagrams | Approved By |
|---|---|---|---|---|---|
| Bradley Khong | Enhanced Search (20%)<br>Course List (20%)<br>Timetable (20%) | App.tsx<br>MainContent.tsx<br>Sidebar.tsx<br>CourseListView.tsx<br>ScheduleCalendar.tsx<br>CourseSchedule.tsx | Transitioned Project Deliverable 03’s code to a layered architecture, using React as the UI framework and Firebase as the database:<br>- Convert existing UI elements into React Components.<br>- Refactored others' code by ensuring business logic and UI in separate files, connected via React.<br>- Set up Firestore as primary database.<br>Implemented logic for switching between views. | 1. [Architectural View](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/ArchitectureHighLevel.drawio.png)<br>2. [Conceptual Class Diagram](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/ConceptualClassSystemOverview.drawio.png)<br>3. [High-Level Class Diagram](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/HighLevelUML.drawio.png)<br>4. [View Switch Sequence Diagram](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/SwitchViews.drawio.png) | Illies El Kasbi |
| Illies El Kasbi | Enhanced Search (60%) | Sidebar.tsx<br>FilterDropDown.tsx<br>CourseCard.tsx | Implemented search and filtering logic. | 1. [Conceptual Class Diagram](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/ConceptualClassEnhancedSearchBar.drawio.png)<br>2. [Enhanced Search Bar UML Diagram](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/EnhancedSearchBar.drawio.png)<br>3. [Search Sequence Diagram](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/SearchSequenceDiagram.drawio.png)<br>4. [Filter Drop Diagram](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/FilterDropDownSequence.drawio.png) | Rayan Qadri |
| Rayan Qadri | Course List (60%) | CourseListView.tsx<br>CourseSchedule.tsx | Implemented logic for adding and removing courses to a Course List. | 1. [Conceptual Class Diagram](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/ConceptualClassScheduleList.drawio.png)<br>2. [Schedule List Diagram](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/ScheduleList.drawio.png)<br>3. [Add Diagram](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/AddSequenceDiagram.drawio.png)<br>4. [Remove Diagram](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/RemoveSequenceDiagram.drawio.png) | Ariel Zurita |
| Ariel Zurita | Timetable (60%) | ScheduleCalendar.tsx<br>CourseSchedule.tsx | Implemented logic for displaying a schedule of courses on a timetable. | 1. [Conceptual Class Diagram](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/ConceptualClassTimetable.drawio.png)<br>2. [Calendar Diagram](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/Timetable.drawio.png)<br>3. [Add Diagram](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/AddSequenceDiagram-Page-2.drawio.png)<br>4. [Remove Diagram](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/RemoveSequenceDiagram-Page-2.drawio.png) | Evan Reardon |
| Evan Reardon | Enhanced Search (20%)<br>Course List (20%)<br>Timetable (20%) | App.tsx<br>CourseSchedule.tsx | Aided in coming up with the logic for search filters, detecting time conflicts, and converting text-based times into minute-based values.<br>Implemented logic for loading in users’ courses when the app starts. | 1. [Filter Data Flow Diagram](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/FilterDataFlowDiagram.drawio.png)<br>2. [Time Conflict Diagram](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/ConflictDetectionAlgorithm.drawio.png)<br>3. [Parse Time Diagram](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/ParseTimeLogic.drawio.png)<br>4. [Initialize App Diagram](https://github.com/bkhong06/GMU-Schedule-Builder/blob/main/diagrams/StartUpSequenceDiagram.drawio.png) | Bradley Khong |

## Software Reuse

We did not reuse any outside software. 