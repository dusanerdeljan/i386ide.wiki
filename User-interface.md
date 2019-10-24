# User Interface


On the one hand, the default interface in i386ide was made with the idea to be helpful and welcoming for the people who have just started programming in Assembly language.  
We tried to pick the most useful tools that a beginner will need, and make those tools available from the get-go.

On the other hand, the whole interface is a collection of widgets that the user can individually move, show or hide.  
This creates a highly customizable interface, that experienced users can tune to their liking.  

# Basic Layout

The basic layout that you encounter when you start the application should feel familiar and intuitive, and consist of the following elements:
* `Menu bar` at the top with drop-down menu's.
* `Toolbar` just below the menu bar.
* `Project explorer` on the left side
* `Code editor` in the center.
* `Instructions widget` on the right that can be used to search up any instruction.
* `ASCII table` just below the instructions widget.
* Fully integrated `Terminal` at the bottom.
* `Status bar` just below the terminal.

## Menu bar
The menu bar is located at the top of the application window. It contains the `File`, `Edit`, `View` and `Help` drop-down menu's.  

### File drop-down menu
Here you can find the following functionalities:  
* `Quick assembly project`(activated via `Ctrl + P`)
* `New workspace` (activated via `Ctrl + N`)
* `Open workspace` (activated via `Ctrl + O`)
* `Switch workspace` (activated via `Ctrl + W`)
* `Save workspace` (activated via `Ctrl + Shift + S`)
* `Save file`  (activated via `Ctrl + S`)

#### Quick assembly project (activated via `Ctrl + P`)
Activating this option will prompt you to enter the name of the project, and then the project and the file with the same name will be created and instantly opened in the `Code editor`.
#### New workspace (activated via `Ctrl + N`)
This option will prompt you to choose a location for a new workspace, and if the location is valid, it will then create and open a new empty workspace.

#### Open workspace (activated via `Ctrl + O`)
When activated, you will be prompted to choose the location of the workspace you want to open.  
There are a few cases depending on what folder you chose.

If a folder with an existing .metadata file is chosen (indicating it is a Workspace folder), that .metadata file will be loaded and the workspace with all the projects tied to it will be opened.

Alternatively, if the folder you chose does not contain a .metadata file, then a new empty workspace will be created at that location.

#### Switch workspace (activated via `Ctrl + W`)

Switch workspace action work similarly to the `Open Workspace` action in that you are prompted to choose a location of the workspace you want to switch to.

If it is a folder with an existing .metadata file, then that workspace and all the project tied to it will be opened.

Otherwise if the folder doesn't contain a .metadata file, then a new empty workspace will be created at that location.

#### Save workspace (activated via `Ctrl + Shift + S`)
Using this option will allow you to save all the changes you have made to you files in the editor.

#### Save file  (activated via `Ctrl + S`)
This option will save the file whose tab is currently active.
