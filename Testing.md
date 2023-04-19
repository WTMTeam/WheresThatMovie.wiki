# Testing the application

## iOS

### App Store Connect Prerequisites

https://appstoreconnect.apple.com/

1. Make sure you are an Apple Developer or part of an Apple University Team
2. Get your device added to the approved devices for the team.
3. Create an app bundle.
4. Create a provisioning profile.
5. Download the provisioning profile.

### Testing using Runner

1. Connect an iPhone to the MacBook and trust the computer.
2. On the iPhone, go to _Settings > Privacy & Security_.
3. Scroll all the way down to the _Security_ section and turn on _Developer Mode_. When prompted, restart the phone to activate the _Developer Mode_.
4. Open your project in VS Code and open a new terminal. Make sure you are in the app's directory (the one that the _pubspec.yaml_ file is in).
5. Run the command `open ios/Runner.xcworkspace` in the terminal and wait for Xcode to launch.
6. Go to the _Signing & Capabilities_ tab and change the bundle identifier to the one you created earlier example: _com.testing.<appName>_
7. Import the provisioning profile you downloaded earlier.
8. Go to the _General_ tab and make sure the information in Identity match the information in _Signing & Capabilities_
9. Select your device from the "Search bar" at the top of the window and click the play button.
10. The app will build and download to your phone using runner, you can use the app until you kill it or unplug the phone.

### Native Testing (App downloaded on phone)

1. Connect an iPhone to the MacBook an trust the computer.
2. If Developer Mode is not activated on the phone, follow the steps in the [Testing Using Runner](#testing-using-runner) section.
3. Open the iOS folder of your project in Xcode.
4. From the Menu Bar, choose _Product > Archive_. Or if you already have a build archived choose _Window > Organizer_.
5. Select _Distribute App_
6. Choose _Development_ as the method of distribution
7. Choose your device in _App Thinning_ if you want to reduce the app size
8. Select your certificate and for Runner.App select your provisioning profile
9. Click _Export_ and give it a name
10. Go to _Window > Devices & Simulators_ and select your device
11. Under _Installed Apps_, click the + icon, then select the .ipa file from the Archive you exported earlier
12. After the app is downloaded, open it to make sure it works.
13. You're all done, you can now unplug the phone and test the app whenever you want to.
