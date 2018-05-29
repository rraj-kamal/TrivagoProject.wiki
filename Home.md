# Welcome to the TrivagoProject wiki!

To run the test, user needs to open the Project in IDE, then rightclick the TestDriver file > Run as > TestNG.



**Limitations of this framework**

_Maintaining objects in the repository_

As of now, property file is used to maintain the objects. There are limitations in keeping it. As user needs to change an identification property, code-level update is required. Also this makes the code less robust.

_Hurdles in Reporting Events_

COde-reusability is not achieved yet in reporting. The user needs to add three lines of code for reporting an event. This actually increases the size of code and it will be difficult to the person who is using it.

**Future Enhancements**

_Object Repository Improvements_

As of now, a property file is used to maintain the objects. This will be replaced by a different approach where the repository can hold two or more object repository parameters so that if one parameter got changed or updated, the framework will check for the next one stored in the repo for the match. As a result, the robustness of the code will be increased.

Eg : @FindBy(ID = 'button', class = 'start-new', name = 'New')

_Reporting improvements_
In the current framework, the user needs to add the code for reporting the test status with proper comments. This will be replaced by a reusable method where the user needs to pass three parameters - test status, test name, description.

Eg : reportEvent("Pass","Navigation","User successfully navigated");