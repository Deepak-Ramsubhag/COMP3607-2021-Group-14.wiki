## Class Diagram
[ ![classdiagram](https://github.com/Deepak-Ramsubhag/COMP3607-2021-Group-14/blob/main/Project%20diagrams/Class%20diagram%20-%20Project.png) ](https://github.com/Deepak-Ramsubhag/COMP3607-2021-Group-14/blob/main/Project%20diagrams/Class%20diagram%20-%20Project.png)
***

## Design Patterns
Two design patterns were used in this project:<br/>
### Strategy design pattern<br/>

The strategy design pattern was utilized as different variants of algorithms were required to rename a PDF file based on its original format.<br/><br/>

Thus, there is a [RenamingStrategy](https://deepak-ramsubhag.github.io/COMP3607-2021-Group-14/comp3607_group_14/RenamingStrategy.html) interface and two classes implement this interface, [BasicRenamingStrategy](https://deepak-ramsubhag.github.io/COMP3607-2021-Group-14/comp3607_group_14/BasicRenamingStrategy.html) and [HardRenamingStrategy](https://deepak-ramsubhag.github.io/COMP3607-2021-Group-14/comp3607_group_14/HardRenamingStrategy.html).<br/><br/>


The [FileRenamer](https://deepak-ramsubhag.github.io/COMP3607-2021-Group-14/comp3607_group_14/FileRenamer.html) class has a renaming strategy and sets the strategy to be used based on the format of the current file being renamed.<br/><br/>

Benefits of the strategy design pattern include:
* This pattern utilizes the open/closed SOLID principle.
* The formation of families with related algorithms.
* It serves as alternative to subclassing.
* The strategies eliminate conditional statements.
* A choice of implementations are available.

<br/>The diagram below isolates the strategy design pattern from the class diagram.<br/>
 
![strategy](https://github.com/Deepak-Ramsubhag/COMP3607-2021-Group-14/blob/main/Project%20diagrams/Strategy%20design%20pattern.png)
<br/>
***

### Iterator design pattern<br/>

The iterator design pattern was utilized as multiple traversals would happen across [StudentData](https://deepak-ramsubhag.github.io/COMP3607-2021-Group-14/comp3607_group_14/StudentData.html) elements and a uniform traversal interface was beneficial.<br/><br/>

There is an [Iterator](https://deepak-ramsubhag.github.io/COMP3607-2021-Group-14/comp3607_group_14/Iterator.html) interface which is implemented by the StudentDataIterator class. There is also an Aggregate interface which is implemented by the [StudentDataCollection](https://deepak-ramsubhag.github.io/COMP3607-2021-Group-14/comp3607_group_14/StudentDataCollection.html) class. This class creates and instantiates the private StudentDataIterator class.<br/><br/>

The [StudentDataCollection](https://deepak-ramsubhag.github.io/COMP3607-2021-Group-14/comp3607_group_14/StudentDataCollection.html) class is utilized by the [FileRenamer](https://deepak-ramsubhag.github.io/COMP3607-2021-Group-14/comp3607_group_14/FileRenamer.html) and the [MissingSubmission](https://deepak-ramsubhag.github.io/COMP3607-2021-Group-14/comp3607_group_14/MissingSubmissions.html) classes.<br/>
<br/>

Benefits of the iterator design pattern include:
* The iterator design pattern uses Single Responsibility and Open/Closed SOLID principles.
* Code is much more reasonable without the need for loop syntax across sections of the codebase.
* There can be parallel iteration iteration over the same collection as each iterator object contains its own iteration state.

<br/>The diagram below isolates the iterator design pattern from the class diagram.<br/>

![iterator](https://github.com/Deepak-Ramsubhag/COMP3607-2021-Group-14/blob/main/Project%20diagrams/Iterator%20design%20pattern.png)


***
## Conformance to SOLID Principles
For this project, SOLID principles have been followed where possible. The use of design patterns has aided greatly in this. The strategy design pattern has enforced the Open/Closed principle  where as the iterator design pattern supports the Single Responsibility and Open/Closed principles.

***


## Javadoc
[Javadoc](https://deepak-ramsubhag.github.io/COMP3607-2021-Group-14/comp3607_group_14/package-summary.html)