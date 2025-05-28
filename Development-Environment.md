## Software Installation
* Git (latest)
  * From a local terminal, execute `git -v` to determine if already available   
  * Downloads: https://git-scm.com/downloads
  * IMPORTANT: after installing all software tools, ask a programming mentor to help securely connect and configure the shared team GitHub account for your local development environment. After connecting the shared account via two-factor auth, you or the mentor will run these commands in a terminal to complete the configuration steps:
    * `git config --global user.name "Lady Cans"`
    * `git config --global user.email "frc2881@gmail.com"`
* Python 3.13.x (install or upgrade)
  * From a local terminal, execute `python -V` to determine if already available and at version 3.13.x
  * Downloads: https://www.python.org/downloads
  * After installation, executing `python -V` in a local terminal must return a `3.13.x` value in order to proceed. If a version of `3.12.x` or earlier is returned or `python` cannot be found, then troubleshooting and profile configuration updates with the help of a mentor should be done for the robot project tasks and scripts to execute correctly.
* Visual Studio Code (latest)
  * Downloads: https://code.visualstudio.com
  * _Note: this install is separate and standalone from the custom integrated version of VSCode that comes with WPILib tools_
  * Open VSCode and install the standard Python extensions: https://marketplace.visualstudio.com/items?itemName=ms-python.python
* Visual C++ Redistributable (latest, for Windows users only)
  * https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-microsoft-visual-c-redistributable-version
* PyCharm Community Edition (optional, latest)
  * Downloads: https://www.jetbrains.com/pycharm/download
  * _Note: VSCode is the standard IDE for FRC development with WPILib, but PyCharm works as an alternate option for programmers if desired_
* PathPlanner GUI (latest)
  * Downloads: https://pathplanner.dev/gui-getting-started.html

## Robot Project Setup, Testing & Deployment
* For Visual Studio Code users: 
  * Clone and open a robot project locally from within VSCode using the `Clone Repository` option from fresh VSCode instance
  * Open the Command Palette (Ctrl/Command-Shift-P) -> `Python: Create Environment` to create a local Python virtual environment (.venv) for the project using the installed Python 3.13.x interpreter
* For PyCharm Community Edition users: 
  * Clone and open a robot project locally from within PyCharm following the documented steps found at: https://www.jetbrains.com/help/pycharm/set-up-a-git-repository.html
  * Create a local Python virtual environment following the documented steps found at: https://www.jetbrains.com/help/pycharm/creating-virtual-environment.html _Note: configure the virtual environment directory path with `.venv` as the root (as opposed to `venv`) to maintain compatibility between PyCharm and Visual Studio Code environments when needed_
* After the Python virtual environment is created and ready in either Visual Studio Code or PyCharm, access and run the the install, build, and deployment tasks for the project as needed (Command Palette in Visual Studio Code - `Tasks: Run Task` and Run Configurations in PyCharm):
  * `Project: Init/Update Robot-Lib`
  * `Project: Install RobotPy`
  * `Project: Sync RobotPy`
  * `Project: Test Robot Code`
  * `Project: Simulate Robot Code`
  * `Project: Deploy Robot Code`
