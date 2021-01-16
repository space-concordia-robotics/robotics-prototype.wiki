# General Overview
We use AUnit (https://github.com/bxparks/AUnit) to create unit tests. The unit tests can be compiled into hex files which can then be uploaded to the Teensy board, although support for that hasn't been added yet. Instead to run the unit tests we use UnixHostDuino, which emulates certain Arduino functions and features(they can be found here https://github.com/bxparks/UnixHostDuino). This means that we can only simulate a certain subset of the code. To fully unit test every part of the code, we would need to upload it (this type of thing is more suited for integration tests with the rover). To just emulate the tests, it's recommended to just test C++ friendly code or at most using the list of features/functions from before.

# Creating a test
## Test source
Create a `tests` directory in a project (like `science/tests`). Now you need to create the test file, here is a template you can use. Note the use of a setup() and loop(), we need these since we are cross-compiling to Teensy. 
```#include "AUnit.h"
test(correct) {
        int x = 1;
        assertEqual(x, 1);
}
void setup() {
}

void loop() {
    aunit::TestRunner::run();
}  
```

## CMake
In the same directory, create a CMakeLists.txt file, and here is a template, just copy paste it. All you need to change is the project name, but it needs to be the same as the source file (so if you create `ScienceTests.cpp`, it needs to be `project(ScienceTests)`).

```cmake_minimum_required(VERSION 3.10.2)

project("Replace this with source file name")

file(MAKE_DIRECTORY build/obj)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/build/bin)

get_filename_component(PARENT_DIR ${CMAKE_CURRENT_SOURCE_DIR} DIRECTORY)
file(GLOB TEST_SOURCE *.cpp)
add_executable(${PROJECT_NAME} ${TEST_SOURCE})
target_compile_options(${PROJECT_NAME} PUBLIC ${ARM_GXX_FLAGS})
target_include_directories(${PROJECT_NAME} PUBLIC ${PARENT_DIR}/include)
set_target_properties(${PROJECT_NAME} PROPERTIES
LINKER_LANGUAGE C 
LINK_FLAGS ${ARM_GCC_LINKER_FLAGS}
)

target_link_libraries( ${PROJECT_NAME}
${project_sources}
AUNIT
teensycore
-lm
) 
```
At this point, you should be able to build the tests just like building the C++ code (check the wiki if you ain't sure how to do that). In some time later where we have easy access to the rover for integration tests, the test targets that were built will be directly uploaded to the Teensys
  
## Makefile 
After building the tests using CMake, now we need to emulate them, this can also be fed to a Travis build. Always in the same directory, just create `Makefile` (no extension needed). You need to set the `APP_NAME` to the same project name used in the CMakeLists.txt file from before, `SRC_INCLUDE_DIRS` for additional include directories if you're including a header, and `SRC_FILES` for any .cpp files that the test needs (so if you had a `../src/bar.cpp` , `SRC_FILES := ../src/bar.cpp`). All the paths are relative to the current directory  

```
APP_NAME := ScienceTests

UNIXHOSTDUINO_PATH := ~/Arduino/libraries/UnixHostDuino

#Location of header files needed by the tests, can be empty 
SRC_INCLUDE_DIRS:= ../include

#Addtional .cpp files that are needed by the tests, can be empty
SRC_FILES := 


include $(UNIXHOSTDUINO_PATH)/UnixHostDuino.mk
$(APP_NAME).exe : $(APP_NAME).out
	./$(APP_NAME).out
```
### Running the test
Make Still in the same directory, just do `make`, which will create a `*.out` file. You can just run this by doing `./*.out`. The test should run. You can do `make clean` to clean up the test directory (although you will need to re-build the C++ code before being to run tests)

### For CLion users
You can just create a new Makefile configuration, in `Makefile` set the full path to the makefile, and `Targets` set to `APP_NAME.exe` (whatever you called APP_NAME). Lastly you just need to set `Working directory` to the `tests` directory, and you should be able to run the test with the little green arrow thing.
  