Use Case Diagram:

[UseCaseDiagram.drawio (2).pdf](https://github.com/user-attachments/files/25863498/UseCaseDiagram.drawio.2.pdf)

* Use Case 1: Search For Course 
  * Students can search for course via abbreviated department number and course number (i.e. CS 110) or course title (Essentials of Computer Science)
  * Course Listing comes from the GMU Registrar 
  * Use Case 1a: Search for Course within specified time
    * Student can search for courses within a time period (e.g 9:00 AM to 12:00 PM)
  * Use Case 1b: Search for Course with specified modality
    * Student can search for courses with classroom style (e.g. in-person, online, asynchronous) 
  * Use Case 1c: Search for Course within specified days of the week
    * Student can search for courses that occur on specified days (e.g. courses that occur on both Mondays and Wednesdays) 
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
   