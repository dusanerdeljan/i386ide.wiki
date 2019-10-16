# Basic editing
Code editing in i386ide was designed to be highly intuitive, and most of the basic features will hopefully feel familiar to most new users. Therefore we will highlight some interesting features that will improve your user experience.
## Save and Auto Save
Both manual and automatic saving is available in i386ide.

User can save the currently selected file manually by using a default shortcut `Ctrl+ S`.  
All files in the current Workspace can be saved manually by using a default shortcut `Ctrl + Shift + S`.  
In case there are any unsaved changes in the current workspace, user will be notified and asked if he wants to save or discard the changes when files are being closed.

Automatic backup save is created every 5 minutes by default.  
Backup save is also created at the same time the regular save is being performed.


## Crash detection for backup activation
If the program was closed abruptly because of power failure or some other cause, i386ide will be able to detect it.
In that case, next time the user starts the same workspace that was being used when the program was closed, he will be asked if he wants to restore backup of all the files in that workspace.
## Find and replace
User can quickly open a search widget by using a default hotkey `Ctrl + F`.  
Expression can then be interred in the `Find` field, and the matching results will be highlighted in the text in real time.  
It is possible to cycle through the matching results by pressing `Enter` by default.

To replace a word specified in the `Find` field, user should put a replacement word into the `Replace` field and hit `Enter` while the `Replace` field is in focus.  
All matching results can be replaced by clicking on the `Replace all` button.


## Indentation
By default, i386ide uses 4 spaces for indentation.  
Number of spaces used for indentation can be easily changed by selecting the desired indentation value in the bottom right corner of the program.