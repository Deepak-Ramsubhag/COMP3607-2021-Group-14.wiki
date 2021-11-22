## Class Diagram
[ ![classdiagram](https://github.com/Deepak-Ramsubhag/COMP3607-2021-Group-14/blob/main/Project%20diagrams/Class%20diagram%20-%20Project.png) ](https://github.com/Deepak-Ramsubhag/COMP3607-2021-Group-14/blob/main/Project%20diagrams/Class%20diagram%20-%20Project.png)
***

## Design Patterns
Two design patterns were used in this project:<br/>
### Strategy design pattern<br/>

The strategy design pattern was utilized as different variants of algorithms were required to rename a PDF file based on its original format.<br/><br/>
Thus, there is a RenamingStrategy interface and two classes implement this interface, BasicRenamingStrategy and HardRenamingStrategy.<br/><br/>
The FileRenamer class has a renaming strategy and sets the strategy to be used based on the format of the current file being renamed.<br/><br/>
Benefits of the strategy design pattern include:
* The formation of families with related algorithms
* It serves as alternative to subclassing
* The strategies eliminate conditional statements
* A choice of implementations are available

<br/>The diagram below isolates the strategy design pattern from the class diagram.<br/>
 
![strategy](https://github.com/Deepak-Ramsubhag/COMP3607-2021-Group-14/blob/main/Project%20diagrams/Strategy%20design%20pattern.png)
<br/>
***
<br/>



### Iterator design pattern<br/>
<br/>
<br/>




Conformance to SOLID