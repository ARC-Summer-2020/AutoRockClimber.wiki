Please note that the setup.py file already exists, and if it is not at your root of Visual Studio Code AND the root is not AutoRockClimber it will not work.

Steps:
1. Setup a virtual environment by typing in the vsc integrated terminal **python -m venv arcvenv**
2. Activate the virtual environment in the terminal with **source ./arcvenv/bin/activate (Linux, macOS) or ./arcvenv/Scripts/activate (Windows)**
3. Bundle it all in a package with **pip install -e .**
Every time you open the project you will have to activate the virtual environment and if it shows (arcvenv) on the left it is on. Then whenever you make a new file or folder you will have to bundle it all together again with step 3.
If there are additional errors with specific folders/files, adding __init__.py will help python find that folder.

Visit [this stack overflow answer](https://stackoverflow.com/questions/6323860/sibling-package-imports/50193944#50193944) for more information