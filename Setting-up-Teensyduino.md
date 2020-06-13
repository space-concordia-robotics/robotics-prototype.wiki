# Setting up Teensyduino

We are using a few Teensy 3.6 for our project.

You most likely want to install the Linux X86 64 bit download from [this page](https://www.pjrc.com/teensy/td_download.html)

Follow the steps on the page, once you are done. Open your `~/.bashrc` file and add this entry 

`export ARDUINO_PATH="PATH_TO_YOUR_ARDUINO_IDE_FOLDER"`

for example: `export ARDUINO_PATH="$HOME/arduino-1.8.12"`

Make sure you re-source the bashrc (or reopen the terminal) so you have your environment variables updated before building the C++.