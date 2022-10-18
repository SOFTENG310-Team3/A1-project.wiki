# Welcome to the SE310-team3 wiki!

## Initial release

### Team Members: 
 - Ou-An Chuang - ochu761 
 - Michael McCormack - mmcc944 
 - Samantha Mebius - samanthamebius 
 - Patrick Oliver - poli648 
 - Karan Thakur - ktha423
 - Jiazhi Zhou - jzho987

### Contributions

Contribution was split up into two groups. The task and rewards functionality. Members were as such

Task: Ou-An Chuang ochu761, Patrick Oliver poli648, Jiazhi Zhou jzho987\
Reward: Michael McCormack mmcc944, Samantha Mebius samanthamebius, Karan Thakur ktha423

 - Ou-An Chuang ochu761
    - Add task functionality
    - Main screen design
 - Michael McCormack mmcc944
    - List of achievements showing on rewards screen
    - Achievement done count
 - Samantha Mebius samanthamebius
    - Home screen design
    - Rewards screen design
    - Created achievement class
 - Patrick Oliver poli648
    - Add task pop up design 
    - Add task pop up functionality (not adding task)
 - Karan Thakur ktha423 
    - Rewards screen design
    - Home screen functionality
 - Jiazhi Zhou jzho987
    - Add task functionality
    - Add task pop up


## Release 1.0

### Team Members: 
 - Owen Eng - oeng099
 - Seaton Cousins-Baxter - scou766
 - Steven Cho - scho518
 - Wiktor Tumilowicz - WiktorTumilowicz

### Contributions

 - Owen Eng
    - Implemented editing tasks
    - Implemented sorting by category
    - Helped with achievement implementation
 - Seaton Cousins-Baxter
    - Implemented delete functionality
    - Miscellaneous bugfixing
 - Steven Cho
    - Miscellaneous refactoring
    - Pair-programming help
    - Wiki documentation
 - Wiktor Tumilowicz
    - Fixed dates bug
    - Implemented achievements

## Release 2.0

### Team Members: 
Same as above

### Contributions

 - Owen Eng - feature implementation - added sortByPriority and currentFilterTag implementation
 - Seaton Cousins-Baxter - bugfixing
 - Steven Cho - refactoring, wiki
 - Wiktor Tumilowicz - file structure refactoring, added task persistence, wiki

### File Structure Refactor explaination and justification.

When we first recieved this project we found it did not work in intellij and was IDE dependent. This was due to the file structure and the lack of good maven usage to mark directories as resources and including images & resources(fxml,css) inside of the source files which are designated for code.
In order to remedy this we sought out to restructure the project and sort the classes into useful packages. All classes were moved to appropriately named packages. A resource directory was marked in maven. All resource files were moved into sorted directories inside of the resource directory. And all references to resources(filepaths) were generified relative to the resources directory who's location is indicated by the maven pom.xml.

By doing this we improved the maintainability of the code as the code was no longer in a unmanaged state all inside the same directory. You can now easily navigate between classes and resources. Most importantly, the project is no longer IDE dependent and runs on all IDE's we have tested as filepaths are no longer specific to the project/IDE and are always relative to the resources folder as indicated by maven which leads to a more stable and reliable code base as file paths are now generified and you can predict where the files are intended to be instead of having long file paths beginning in multiple "../../" to go back a directory which is not easy to change. E.g. when the package is relocated this file path is not automatically changed.






