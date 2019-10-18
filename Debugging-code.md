# Debugging code
For debugging, i386ide uses the Data Display Debugger by default.  
 
To debug the code, simply click on the `Debug` button in the toolbar, or use the `Ctrl + F5` shortcut, and the project files will be automatically compiled and linked and the created `.out` file will be opened in Data Display Debugger.

File created for the debugging will be compiled using the Compiler options specified for the project.  
Name of the file will be the same as the name of the project that is being debugged.

For more information about debugging with Data Display Debugger please visit the [official ddd site](https://www.gnu.org/software/ddd/).

## Manual debugging from the terminal
When manually debugging, you can use `ddd` or `gdb`.  
Just position yourself in the project folder by using the `cd` commands, and type the desired command in the build in terminal.