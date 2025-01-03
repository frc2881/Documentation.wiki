## Software Installation
* Git (latest)
  * From a local terminal, execute `git -v` to determine if already available   
  * Downloads: https://git-scm.com/downloads
* Python 3.13.x (install or upgrade)
  * From a local terminal, execute `python -V` to determine if already available and at version 3.13.x
  * Downloads: https://www.python.org/downloads
* Visual Studio Code (latest)
  * Downloads: https://code.visualstudio.com
  * _Note: this install is separate and standalone from the custom integrated version of VSCode that comes with WPILib tools_
  * Open VSCode and install the standard Python extensions: https://marketplace.visualstudio.com/items?itemName=ms-python.python
  * IMPORTANT: ask a programming mentor to help configure the shared team GitHub account for your local development environment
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
* After the Python virtual environment is created and ready in either Visual Studio Code or PyCharm, access and run the the install, build, and deployment tasks for the project as needed (Command Palette in Visual Studio Code and Run Configurations in PyCharm):
  * `Project: Init/Update Robot-Lib`
  * `Project: Install RobotPy`
  * `Project: Sync RobotPy`
  * `Project: Test Robot Code`
  * `Project: Simulate Robot Code`
  * `Project: Deploy Robot Code`

## Programming Resources
* RobotPy: https://robotpy.readthedocs.io/en/stable/index.html
* WPILib: https://docs.wpilib.org/en/stable/
* REV: https://docs.revrobotics.com/brushless/revlib/revlib-overview
* PathPlanner: https://pathplanner.dev/home.html
* PhotonVision: https://docs.photonvision.org/en/latest/