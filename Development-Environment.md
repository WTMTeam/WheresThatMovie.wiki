## Setup the Development Environment
## Table of Contents
* [MacOS](mac-os)
* [Trouble Shooting](trouble-shooting)


## MacOS
1. Make sure *Xcode* is downloaded and up to date.
2. Make sure *Android Studio* and that the *android studio command line tools* are installed if you are interested in Android development.
3. Download the correct Flutter SDK for your Mac. Can be found here: [Flutter SDK MacOS](https://docs.flutter.dev/get-started/install/macos).
4. Un-zip the *flutter* zip file, and move it to *Applications*.
5. Add `export PATH="$PATH:/Applications/flutter/bin"` to your *.bash_profile* file in your home directory.
6. Run `source ~/.bash_profile` in the terminal to refresh the the version of the *.bash_profile* file the system is reading.
7. Run `flutter doctor` in the terminal to see if there are any errors. Should look like this when done: <img width="883" alt="FlutterDoctorPic" src="https://user-images.githubusercontent.com/60146956/189495616-1563b783-d430-4ac2-bdde-ad03847a21cc.png">  
8. Download the *flutter* extension in *VS Code* (this should download the *Dart* extension automatically).  
9. Clone the project or create a new one.  
10. When prompted, click *locate the flutter SDK*, select the *bin* folder inside *Applications/flutter*.  
11. Open the *Simulator* app to open an iPhone emulator.  
12. In *VS Code*, at the bottom, select the iPhone as the device, open the *main.dart* file and press *run without debugging*.  

## Trouble Shooting
If the flutter doctor is giving errors:
* Make sure the path in the *.bash_profile* file is the path to the SDK.
* Follow the instructions given in the errors, you might have to download *cocoapods*.

