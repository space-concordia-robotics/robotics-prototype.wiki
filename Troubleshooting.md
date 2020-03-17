# ModuleNotFoundError
This issue with module imports via `pytest` was the motivating factor to change the project directory structure. For this technique to work, the 'source' code must live inside (nested) a main directory (usually named the same as project directory name or other suitable representative identifier such as **robot** in this case). The `src` subdirectory was renamed because it made no sense when importing a package module by name like `import src.basestation.Motor`, which has no meaning/place in a module semantic context (`import robot.basestation.Motor` is much more appropriate). Most Python projects do not use a `src` directory unless it's for storing their source code that eventually gets compiled to binary (i.e. such as `.c`, `.h`, etc.. files). Also, `base-station` was renamed to `basestation` because Python no-likey dashes in import statements.

# You're having problems with missing packages or submodules
If you're in a branch that isn't `master`, use `git submodule update --init --recursive` and you should get any missing dependencies. I tried using `git clone --recursive https://github.com/space-concordia-robotics/robotics-prototype ~/Programming/robotics-prototype` but it didn't work since it apparently only affected master.

# catkin_make finishes at 4%
If this occurs, try deleting the `/build` and `/devel` folders in `rospackages` and running `catkin_make` again. 

# Other Odroid and/or Linux Problems
You may find some tips in [this document in our drive](https://docs.google.com/document/d/1NzqXeH9-eMnYNLk0CuVVRzMLUpEWq5FQw6b3NXmXChs/edit#heading=h.ulkmepf43lsv)