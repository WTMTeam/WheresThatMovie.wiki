## Setup the Development Environment
## Table of Contents
* [MacOS](mac-os)
* [Trouble Shooting](trouble-shooting)


## MacOS
1. Make sure *Xcode* is downloaded and up to date.
2. Make sure *Android Studio* and the *android studio command line tools* are installed if you are interested in Android development.
2. Download the correct Flutter SDK for your Mac. Can be found here: [Flutter SDK MacOS](https://docs.flutter.dev/get-started/install/macos).
3. Un-zip the *flutter* zip file, and move it to *Applications*.
4. Add `export PATH="$PATH:/Applications/flutter/bin"` to your *.bash_profile* file in your home directory.
5. Run `source ~/.bash_profile` in the terminal to refresh the the version of the *.bash_profile* file the system is reading.
6. Run `flutter doctor` in the terminal to see if there are any errors. Should look like this when done:
<img width="883" alt="FlutterDoctorPic" src="https://user-images.githubusercontent.com/60146956/189495616-1563b783-d430-4ac2-bdde-ad03847a21cc.png">


