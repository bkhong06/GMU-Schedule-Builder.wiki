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

For Project Deliverable 03, we stuck to a simple HTML, CSS and JavaScript website. However, right after submitting the deliverable, we realized that putting the UI and business logic inside JavaScript file would make it much harder to manage our software's complexity and expand upon our code base. We also didn't have a database. Thus, we implemented a layered architecture. We used React to connect the UI to the business logic, and we used Firebase to connect the business logic to our database. 

## Technology Used

* HTML (Used for Layout)
* CSS (Used for Styling)
* TypeScript (Used for Business Logic)
* React (UI Framework)
* Firebase (Database)
* Vite (Build Tool) 

## Contributions and Design Decisions 

The work was divided across three different features. Originally, the following were separate functionalities combined into one massive feature as that was what the GTA suggested. However, since each component brought a clear value to the user, the professor said that it made more sense to delegate each component as a feature. Each feature generally had two people working on it simultaneously, with some exceptions with less complex features (i.e. Schedule List). 

The team leader, Bradley Khong, first came up with the high-level design of the project using a layered architecture. The App class acts as a bridge, connecting UI-focused classes to business logic-oriented classes like CourseSchedule. CourseSchedule then connects to the database, Firebase, for long-term persistence. The UI is primarily split between the SideBar and MainContent. MainContent can render either a calendar view or a list view.

### Architecture Diagram

<img width="455" height="445" alt="ArchitectureHighLevel drawio" src="https://github.com/user-attachments/assets/1483c16a-fe1e-4c47-adca-62dc0d63f341" />

### High-level Class Diagram

<img width="835" height="797" alt="HighLevelUML drawio" src="https://github.com/user-attachments/assets/a883204d-8a23-4af7-a6ee-5ca1012618a9" />

### View Switch Sequence Diagram

<img width="764" height="776" alt="SwitchViews drawio" src="https://github.com/user-attachments/assets/04a481a2-c974-453b-a37e-c9d630acc8fc" />

### Feature 1: Enhanced Search Bar

Main Authors: Bradley Khong (50%) and Iliess El Kasbi (50%)

Bradley came up and implemented the UI of the enhanced search bar, including the course cards and the filter dropdown as well as setting up the database for the master course list. Illiess worked on implementing the filtering logic. The primary files involved are App.tsx, FilterDropdown.tsx, and Sidebar.tsx. 

<img width="755" height="1017" alt="EnhancedSearchBar drawio" src="https://github.com/user-attachments/assets/7f40c5d4-4794-4636-8adb-1f2f36512226" />

<img width="525" height="456" alt="SearchSequeunceDiagram drawio" src="https://github.com/user-attachments/assets/b116eb1d-ab97-4881-965f-5039220a0aec" />

<img width="675" height="466" alt="FilterDropDownSequence drawio" src="https://github.com/user-attachments/assets/b752685a-c691-41f5-93e1-cb8fa9e391fd" />

### Feature 2: Course List

Main Author: Ariel Zurita (100%) 

Ariel worked on implementing how the user would add and remove courses to and from a schedule in CourseSchedule.tsx, and display the schedule as a detailed list in CourseListView.tsx. Ariel also worked on saving the users' schedule to a database. 

<img width="785" height="698" alt="ScheduleList drawio" src="https://github.com/user-attachments/assets/1d8802de-b548-44a5-a2e0-1757956dab91" />

<img width="845" height="446" alt="AddSequenceDiagram drawio" src="https://github.com/user-attachments/assets/00c1bc79-77bb-4e1d-bd93-20776c9e2873" />

<img width="805" height="436" alt="RemoveSequenceDiagram drawio" src="https://github.com/user-attachments/assets/5e57ce55-8999-4b1c-b6db-0f658bd4c26a" />

### Timetable

Main Authors: Rayan Qadri (50%) and Evan Reardon (50%)

Evan worked on the logistics of adding and removing courses to and from the timetable. Rayan worked on implementing the UI for displaying courses on the time blocks. The primary file is ScheduleCalendar.tsx. 

<img width="805" height="777" alt="Timetable drawio" src="https://github.com/user-attachments/assets/a9b67e4d-ce45-4a8f-9b6d-d43d86a32640" />

<img width="845" height="446" alt="AddSequenceDiagram-Page-2 drawio" src="https://github.com/user-attachments/assets/14363429-812a-4689-a027-64cf40b400f5" />

<img width="805" height="436" alt="RemoveSequenceDiagram-Page-2 drawio" src="https://github.com/user-attachments/assets/c6f7d6cb-ab1b-4422-8a57-a4c40a46b443" />

## Software Reuse

We did not reuse any outside software. 