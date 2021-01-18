Custom images are made to backup certain configuration states of the Odroid image we are using during development and for prod. This is useful for when something goes wrong and the easiest solution is to re-flash and image, and also just to keep snapshots of the OS as we make changes to it and it evolves.

We presently have 3 eMMC cards (1 x 8GB, 2 x 16GB). The 16GB version will be the one maintained going forward, since having more storage is only helpful. In our initial experience with the 8GB we ran into issues since with the ubuntuMATE OS, the ROS full desktop install, along with our repository and dependencies it comes a bit too close (enough to 8 GB) for comfort.

To find all the custom images follow [this link](https://drive.google.com/drive/u/1/folders/17An9xUkBo8dGS8PoY54tsNWucJLyBDJC) to the corresponding google drive folder.

### Creating backup images

Important: if you are to create a back up with this method, realize that this will be a bit-for-bit copy, you will need at least 16GB (or whatever the size of the card is) free in the destination you are copying to.

Example:
Use the following command, where the part after the `if` is your  memory card and and the part after the of is the name of your new backup image (must end with `.img`).

`sudo dd if=/dev/sdb of=backup.img bs=4M status=progress`

This will create the new .img back up in the same folder you run the command from.

To make sure how to find the port for your memory card by using `lsblk` command.

You will want to then compress the img file with `xz -v {name-of-file.img}`. This can take a long time (2-3 times as long as the `dd` command above). Then you will have the compressed version (ending with .xz).
Next create the corresponding md5sum file: `md5sum {name-of-file.img.xz} > {name-of-file.img.xz.md5sum}` and you will have your md5sum shortly.

### Flashing images
To flash an image from your memory card, first decompress the archive of the image. Check if you have xz-utils installed: `unxz --version`. If not install it with: `sudo apt-get install xz-utils`.

Extract the compressed image with `unxz -v backup.xz`. The .xz will not be preserved after the process is complete. If this is the only .xz version you have, you might want to back it up before decompressing it. Warning: make sure you have enough space from the folder you run this command in.

Now, using reverse the order of the arguments above: 
`dd if=backup.img of=/dev/sdb`. Be careful because at this point you are overwriting all existing data on your card.

### UbuntuMateDev8GB-0.img/UbuntuMateDev16GB-0.img

The following changes were made to the default ubuntuMATE 16.04 image from hardkernel for odroid xu4:

- [Autologin enabled](https://ubuntu-mate.community/t/auto-login-to-the-desktop/60)
- Install `curl` and `git` with `apt-get`
- Clone this `robotics-prototype` repo to `~/Programming` folder
- Install `nvm v0.33.11`, `node v10.13.0` (LTS) by `wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash` , and `nvm install node v10.13.0`, respectively
- Setup systemd service called `ip-emailer` to run `runEmailer.sh` ([how to setup a startup service with systemd](https://gist.github.com/pdp7/d4770a6ba17e666848796bf5cfd0caee))
- Add configuration files `.bash_aliases` and `.nanorc`

### UbuntuMateProd16GB-0.img

The following changes were made to ubuntuMateDev16GB-0.img:

- Terminator terminal installed, launcher shortcut added to desktop
- Nano editor set as default for git editor
- Two ethernet connections configured: `WiredConnection1` for regular router connections and `RoverOBC` for connecting to RocketM900 router with a static IP of 192.168.1.30
- Added service to configure ethernet connections on startup before the ip-emailer service
- ROS Kinetic Kame installed with Quick installation technique in section 3.1.2 of ROS Robot Programming book [Google drive link](https://drive.google.com/open?id=16MvvwVgYyD37FkS3CHOlw4eIOHHHqeAi), if you do not have access to the space google drive then you can download it [here](https://community.robotsource.org/t/download-the-ros-robot-programming-book-for-free/51). You can also find the same steps mentioned in the setup section of the README for the [ROS Blink LED demo](https://github.com/space-concordia-robotics/robotics-prototype/tree/master/robot/demos/RosArduinoBlinkLed#Setup).
- Minor updates to `~/.bash_aliases`
- Add startup service for launching main roslaunch `rover.launch` file with all necessary nodes which runs after IP-emailer service
- Installed mpjpg-streamer for testing with `start_stream.sh` in `rover` folder
- Configured odroid to run as rosmaster since can't start nodes on boot up otherwise
- IP emailer does not run if `RoverOBC` connection chosen

### UbuntuMateProd16GB-1.img
- Added 4 ROS services to run server nodes on startup: `ping_acknowledgment`, `mux_selector`, `serial_cmd`, and `odroid_rx` (however the `odroid_rx` implementation ended up too hacky so it was not added to the startup procedure)
- A UDP python server side file waiting for incoming arm control commands was added in the home folder, which was tested with the radios and works!
- Every time a terminal is opened, the virtualenv is activated. This may pose some problems as certain dependencies here and there require to be run as python2 (for instance), and when the virtualenv is activated `python` becomes interpreted as `python3` rather than the usual `python2`. Be wary of this.

### UbuntuMateProd16GB-2.img
- New keyboard shortcut `Alt + t` opens terminator in maximised view, this makes it easier to work with the odroid as we can rely less on using the mouse while working with it
- Bash aliases updated
- Integration changes to accommodate for usb hub (see issue [118](https://github.com/space-concordia-robotics/robotics-prototype/issues/118) for details)
- The repo is set to branch master on commit [a83b80470eabaa168c3127974b537dfed66dc8a5](https://github.com/space-concordia-robotics/robotics-prototype/tree/a83b80470eabaa168c3127974b537dfed66dc8a5), with unstaged changes that were added for debugging purposes in the RoverNode.py (but they do not affect anything so it is safe to `git reset --hard` and `git pull`)

### UbuntuMateProd16GB-3.img
- Post ERC 2019 state of things, repo set to commit [aea008e6b1e52bacc20530af08b2602bbae36d85](https://github.com/space-concordia-robotics/robotics-prototype/tree/aea008e6b1e52bacc20530af08b2602bbae36d85) on branch `science-page-86`
- PDS integration added
- New bash aliases created on both rover/basestation sides
- `version.txt` file added in home folder for brief comments on the current version of the image