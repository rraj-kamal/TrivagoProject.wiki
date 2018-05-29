# Welcome to the TrivagoProject wiki!

**Limitations of this framework**

_* Maintaining objects in the repository_

As of now, property file is used to maintain the objects. 

_* Ease of Reporting_

**## Future Enhancements**

_Object Repository Improvements_

As of now, a property file is used to maintain the objects. This will be replaced by a different approach where the repository can hold two or more object repository parameters so that if one parameter got changed or updated, the framework will check for the next one stored in the repo for the match. As a result, the robustness of the code will be increased.

_Reporting improvements_
In the current framework, the user needs to add the code for reporting the test status with proper comments. This will be replaced by a reusable method where the user needs to pass three parameters - test status, test name, description.

Eg : reportEvent("Pass","Navigation","User successfully navigated");