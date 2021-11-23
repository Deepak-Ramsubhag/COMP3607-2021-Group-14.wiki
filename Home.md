# Introduction

Welcome to the COMP3607-2021-Group-14 wiki!

As students of the University of the West Indies who are enrolled in the Computer Science course, Object Oriented Programming II, our team has been tasked with designing a solution to assist with the renaming of files. 

## Members
* Kershawn Edwards
* Brandon Mohammed
* Jiles Ramjattan
* Deepak Ramsubhag

***

## Project Scope
### Purpose
This project seeks to automate the renaming process of assignment marked up files using the
appropriate naming conventions with minimal user input. This would assist in avoiding the
tedious task of renaming hundreds of individual assignments as well as ensuring that all marked
documents follow the same naming convention. It also assesses which students have made not
submissions. This allows lecturers/tutors to manage student submission files in an efficient manner.
<br/><br/>

The project will utilize a CSV (Comma Separated Value) file to get data required for the
renaming of assignment files, assessing which student submitted assignments as well as data
to assist in locating the file to be renamed. The program would create a folder nested in the
main directory and then proceed to rename the file and write it to that directory.
<br/><br/>

**Success criteria:**<br/>
Each assignment file is copied from the ‘filesToRename’ folder and is renamed to the specified
naming convention and is placed in the nested folder, ‘renamedFiles’. The program should also
create a list of Students who did not submit an assignment.<br/><br/>

**Constraints:**<br/>
The CSV file obtained from myelearning must abide by a strict format.<br/><br/>

**Risks:**<br/>
Requirements change: Code may need to be refactored for new naming convention changes.<br/><br/>

**Assumptions:**<br/>
* The original assignment files will not be deleted in the ‘filesToRename’ folder.
* The CSV file contains the correct data on each student for the corresponding assignment files.
* Any zipped folders should contain a nested folder of the same name with all the relevant files.
