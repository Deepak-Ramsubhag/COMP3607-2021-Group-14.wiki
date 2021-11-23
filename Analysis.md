
## Major requirements
The application is able to:
* locate zero or more PDF files to be renamed in a particular directory.
* locate and extract relevant data from a myElearning CSV file.
* rename one or more PDF submission files based on a particular naming convention.
* produce a list of missing submission files based on a CSV file.

***

## Use Cases
### Use Case 1:<br/>
49 valid pdf files with the basic naming convention and a valid CSV with the 49 corresponding students are placed in the filesToRename folder. The main class of the project is run and nested folder named RenamedFiles is created and all the files placed in the filesToRename folder is renamed to the specified naming convention that myElearning requires. There are 49 renamed files, 0 flagged submissions and 0 students with missing submissions. The Missing Submissions CSV has no students in it. All the renamed files are then retrieved.
 
Corresponding test case ...

 place a zipped folder named sample3 case_iii containing a nested folder with the same name. This folder contains 49 pdf files with 30 being valid of the basic naming convention as well as a CSV file with 49 names. After running the main class of the project, a nested folder named RenamedFiles is created and all the files placed in the filesToRename folder will be renamed to the specified naming convention that myElearning requires. There are 30 renamed files, 19 flagged submissions and 19 students with missing submissions. The Missing Submissions CSV will have the 19 students  who did not submit an assignment. This highlights how the application is able to handle any invalid files as well as correctly identify the students who did not submit an assignment. It is recommended that the user retrieves all renamed files and checks all files that were invalid as well as check the list of missing submissions.
 
Corresponding test case ...

In the third use case, we will place a zipped folder named mixedSample containing a nested folder with the same name. This folder contains 49 valid pdf files with 15 having the basic naming convention, 15 needing no renaming  and 19 with little information. This folder also contains a CSV file with 49 names. After running the main class of the project, a nested folder named RenamedFiles is created and all the files placed in the filesToRename folder will be renamed to the specified naming convention that myElearning requires. There are 49 renamed files, 0 flagged submissions and 0 students with missing submissions. This use case highlights how the application is able to rename any file of any name type whether it be basic, medium or hard difficulty. It is recommended that the user retrieves all renamed files.
***

 ### Target students