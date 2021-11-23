
## Major requirements
The application is able to:
* locate zero or more PDF files to be renamed in a particular directory.
* locate and extract relevant data from a myElearning CSV file.
* rename one or more PDF submission files based on a particular naming convention.
* produce a list of missing submission files based on a CSV file.
* handle zipped folders.
* utilize OS independent path handling.

***

## Use Cases
### Use Case 1:<br/>

Use Case: Rename basic valid files<br/><br/>
Actors: Lecturer<br/><br/>
49 valid pdf files with the basic naming convention and a valid CSV with the 49 corresponding students are placed in the filesToRename folder. The main class of the project is run and nested folder named RenamedFiles is created and all the files placed in the filesToRename folder is renamed to the specified naming convention that myElearning requires. There are 49 renamed files, 0 flagged submissions and 0 students with missing submissions. The Missing Submissions CSV has no students in it. All the renamed files are then retrieved by the lecturer.

***

### Use Case 2:<br/>

Use Case: Rename basic, valid and invalid files<br/><br/>
Actors: Lecturer<br/><br/>

A zipped folder named sample3 case_iii containing a nested folder with the same name is placed in the filesToRename folder. This folder contains 49 pdf files with 30 being valid of the basic naming convention as well as a CSV file with 49 names. The main class of the project is run and a nested folder named RenamedFiles is created and all the valid files placed in the filesToRename folder is renamed to the specified naming convention that myElearning requires. There are 30 renamed files, 19 flagged submissions and 19 students with missing submissions. The Missing Submissions CSV has the 19 students  who did not submit an assignment. The lecturer retrieves all renamed files and checks all files that were invalid as well as check the list of missing submissions.
 

***

### Use Case 3:<br/>

Use Case: Rename valid files of different formats<br/><br/>
Actors: Lecturer<br/><br/>
A zipped folder named mixedSample containing a nested folder with the same name is placed in the filesToRename folder. This folder contains 49 valid pdf files with 15 having the basic naming convention, 15 needing no renaming  and 19 with some sort of information on a student. This folder also contains a CSV file with 49 names. The main class of the project is run and a nested folder named RenamedFiles is created. All the files placed in the filesToRename folder is renamed to the specified naming convention that myElearning requires. There are 49 renamed files, 0 flagged submissions and 0 students with missing submissions. The lecturer retrieves all renamed files which were renamed from differentformats.
***

 ### Target users
Lecturers/tutors that use myElearning who have to handle large amount of submission files can greatly benefit from this project allowing them to operate with greater efficiency.