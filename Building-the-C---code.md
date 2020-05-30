### Before building

Make sure that you have Teensyduino already set up as well as the ARDUINO_PATH configured in your bashrc. If you haven't take a look at [this page](https://github.com/space-concordia-robotics/robotics-prototype/wiki/Setting-up-Teensyduino)

## How it works

The main CMakeLists.txt file resides in a root directory, which will be robot/rover in this case. It compiles all the necessary source files into a few libraries. It recursively finds all the Arduino sketches from the root directory, and generates a CMakeLists.txt file for each sketch and runs it, using the CMakeTemplate.txt.in file, where the template take in a project name and used libraries.
Each sub-directory will contain a CMakeLists.txt file a build folder, with bin and lib folders in build, respectively containing the final .elf file for that specific Teensyduino project and a library created from the source codes in that sub-directory.

## Steps for building the C++

1. robotics-prototype/robot/rover
2. mkdir build
3. cd build
4. cmake ..
5. make