You need same required software installed on your compuetr to compile the source code of **uNav PID Tuner**

## Dependencies
Start with dependencies library required, for all command below you need to execute it as *Super User*, type the command exactly how you can read (if you like use cut and paste, but remember not to copy the character **$**).

**Boost** (a collection of utility libraries):
```shell
$ sudo apt-get install libboost-dev
```

**uDev** (is a device manager for the linux kernel, required to connet uNav through USB-Serial adapter):
```shell
$ sudo apt-get install libudev-dev
```

##Install Qt
As written in the home of this guide, this tool was developed using Qt, it is necessary to install it. To do this we recommend using the *"Qt Online Installer"*, which automatically installs all packages required.
Go at this link [http://www.qt.io/download-open-source/](http://www.qt.io/download-open-source/) and click on *"Download Now"* button.

![Qt download page](https://raw.githubusercontent.com/wiki/officinerobotiche/uNav_PID_Tuner/img/download-001.JPG)

In this case I use Firefox that prompt me a confirmation dialog to save a file.

![Qt download confirm](https://raw.githubusercontent.com/wiki/officinerobotiche/uNav_PID_Tuner/img/download-002.JPG)

Click on *"Save File"* button and wait the download is complete. After open the folder where you save the file, click with right mouse button and select *"Properties"* in the menu.

![Qt installer properties](https://raw.githubusercontent.com/wiki/officinerobotiche/uNav_PID_Tuner/img/download-003.JPG)

In the opened properties window set the flag "Execution", to make the program executable.

![Qt installer properties windows](https://raw.githubusercontent.com/wiki/officinerobotiche/uNav_PID_Tuner/img/download-004.JPG)

Now you can simply doble click on qt-unified-linux-x......-online.run file to execute it, and an installer Wizard was opened. At first step click *"Next"*.

![Qt installer wizard step 1](https://raw.githubusercontent.com/wiki/officinerobotiche/uNav_PID_Tuner/img/install-001.JPG)

In the second step click simply *"Skip"*, if you not have a Qt account or you don't want one.

![Qt installer wizard step 2](https://raw.githubusercontent.com/wiki/officinerobotiche/uNav_PID_Tuner/img/install-002.JPG)

Click *"Next"* again, the Wizard check online the pakage required for the installation.

![Qt installer wizard step 3](https://raw.githubusercontent.com/wiki/officinerobotiche/uNav_PID_Tuner/img/install-003.JPG)

Now you can select the path where you install Qt, default value is installation in current user folder, if you do not want to install it to a different location click *"Next"*.

![Qt installer Wizard step 4](https://raw.githubusercontent.com/wiki/officinerobotiche/uNav_PID_Tuner/img/Install-004.JPG)

Now the Wizard ask you which components to install, the default settigs is good, but we suggest you to exclude Android packages, for an installation that takes up less disk space. Of course, then you have to click the *"Next"* button.

![Qt installer wizard step 5](https://raw.githubusercontent.com/wiki/officinerobotiche/uNav_PID_Tuner/img/Install-005.JPG)

License Agreement, Qt Open Source is distributed under *GPLv3 License*, click the radio button, as show in figure below, to accept the license term and click *"Next"*.

![Qt installer wizard step 6](https://raw.githubusercontent.com/wiki/officinerobotiche/uNav_PID_Tuner/img/Install-006.JPG)

Ok the Wizard is ready to install, you can see in this step how many disk space is required for the installation, and click the *"Install"* button.

![Qt installer wizard step 7](https://raw.githubusercontent.com/wiki/officinerobotiche/uNav_PID_Tuner/img/Install-007.JPG)

The installation start and you can see the progress.

![Qt installer wizard step 8](https://raw.githubusercontent.com/wiki/officinerobotiche/uNav_PID_Tuner/img/Install-008.JPG)

When the installation was completed, the *"Next"* button was enabled, click it to continue.

![Qt installer wizard step 9](https://raw.githubusercontent.com/wiki/officinerobotiche/uNav_PID_Tuner/img/Install-009.JPG)

The last step, you do not need to start the program now, then remove the check and click the *"Finish"* button.

![Qt installer wizard step 10](https://raw.githubusercontent.com/wiki/officinerobotiche/uNav_PID_Tuner/img/Install-010.JPG)

##Install Git
Git is a version control system, you need it to get the sorce code from GitHub, before installing try to running in a terminal the command "git", depending on the distribution you are using you could already have it installed.
If Git is not installed you'll get a message like the one in the figure below.

![Without Git](https://raw.githubusercontent.com/wiki/officinerobotiche/uNav_PID_Tuner/img/without-git.jpg)

In this case, just run the following command to install it.

```shell
$ sudo apt-get install git
```

After run again the command "git" and you'll get a message like the one in the figure below.

![With Git](https://raw.githubusercontent.com/wiki/officinerobotiche/uNav_PID_Tuner/img/with-git.jpg)

More information about git can be found at [https://git-scm.com/](https://git-scm.com/).

---

Now you are ready to next step of the guide: **[Download the latest code version](https://github.com/officinerobotiche/uNav_PID_Tuner/wiki/Download-the-latest-code-version)**.