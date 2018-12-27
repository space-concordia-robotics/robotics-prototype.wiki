Custom images are made to backup certain configuration states of the odroid image we are using during development and for prod. This is useful for when something goes wrong and the easiest solution is to reflash and image, and also just to keep snapshots of the OS as we make changes to it and it evolves.

Even though we presently have 2 eMMC cards (8GB/16GB), the 16GB will be the image that will be mainly upgraded since for competition we would rather use more storage space if we can.

To find all the custom images follow [this link](https://drive.google.com/drive/u/1/folders/17An9xUkBo8dGS8PoY54tsNWucJLyBDJC) to the corresponding google drive folder.

### UbuntuMateDev8GB-0.img/UbuntuMateDev16GB-0.img

The following changes were made to the default ubuntuMATE 16.04 image from hardkernel for odroid xu4:

- [Autologin enabled](https://ubuntu-mate.community/t/auto-login-to-the-desktop/60)
- Install `curl` and `git` with `apt-get`
- Clone this `robotics-prototype` repo to `~/Programming` folder
- Install `nvm v0.33.11`, `node v10.13.0` (LTS) by `wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash` , and `nvm install node v10.13.0`, respectively
- Setup systemd service called `ip-emailer` to run `runEmailer.sh` ([how to setup a startup service with systemd](https://gist.github.com/pdp7/d4770a6ba17e666848796bf5cfd0caee))
- Add configuration files `.bash_aliases` and `.nanorc`

### UbuntuMateProd16GB-0.img [In progress]

The following changes were made to ubuntuMateDev16GB-0.img:

- Terminator terminal installed, launcher shortcut added to desktop
- Nano editor set as default for git editor
- Two ethernet connections configured: `WiredConnection1` for regular router connections and `RoverOBC` for connecting to RocketM900 router with a static IP of 192.168.1.30
- Added service to configure ethernet connections on startup before the ip-emailer service
