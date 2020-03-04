## General Tips
Be sure that in all ros files (js or python or otherwise), custom messages or services or whatever else are referenced by the package they come from. For example, instead of `/rover_command` you should put `mcu_control/rover_command`.

## Bash Tips
You can find some tips in [this readme](https://github.com/space-concordia-robotics/robotics-prototype/tree/master/robot/rospackages/README.md) but I should be moving those sections of the readme to this file in the future.

## Python Tips
At the time of writing this, I have a collection of demo scripts hiding in the `mcu_control` package. This includes a subscriber, a publisher, a service, and some combinations thereof. It's useful because it's not always obvious how to implement multiple ROS features within the same Python script.

For client/service python scripts, be sure to `import *` because the callback function is held inside and has a wordy name that you might forget to import.
