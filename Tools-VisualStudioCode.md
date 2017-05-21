## Visual Studio Code

The following steps configure Visual Studio code for a development environment.  These instructions were written on Linux but equally apply to Windows and MacOS.  The following uses the Tutorial as the solution to be compiled:

1. Download and install [Visual Studio Code](https://code.visualstudio.com/).
2. Start Visual Studio Code and install the C# extension by completing the following:

  * Select the Extensions button on the left tool bar.
  * Install the following C# Microsoft Extension:

![image](./img/tools/VisualStudioCodeExtension.png)
  
  
3. Open the tutorial solution folder (the directory containing the WebApiHost.sln file) by selecting [File | Open Folder] menu option.
4. Once the project is open, it is useful to hide folders and files that are not needed during mainstream development.  Complete the following:
  * Select [File | Preferences | Settings ]
  * On the left file "files.exclude" and select copy.
  * The default settings will be copied to the right panel for editing.
  * Add two lines to hide the bin and obj folders:

  ![image](./img/tools/ExcludeFiles.png)
  
 5.  Next complete the following task to allow compiling, debugging, and running from Visual Studio Code.
  * Select F1 and select ".NET Restore Packages" task.  This will take a minute to run for the first time.  You will see packages being installed required by the IDE for debugging on your specific operating system.  On Linux, the following will be shown in the Output window:

  ![image](./img/tools/VisualStudioCodeRestore.png)

  * Next you will see Visual Studio Code asking if you would like to add files needed to build and debug the solution.

  ![image](./img/tools/VisualStudioCodeBuildDebugAssets.png)

  Select yes and a launch.json and tasks.json file will be created within the .vscode folder.  These files contain commands to instruct Visual Studio Code on how to launch the executable project and tasks required to build and test the solution.  The build task is as follows:
  
   ![image](./img/tools/VisualStudioCodeBuildTask.png)
  
  * Compile the application by entering Ctrl-Shift-B.  This will build the solution by running the build task specific within the tasks.json file.
  * To debug the application, set a break point and select the Debugger button on the left tool bar.  Lastly, select the run button on the upper tool bar to start the debugger:

  ![image](./img/tools/VisualStudioCodeDebugger.png)