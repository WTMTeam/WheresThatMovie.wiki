# Testing the application

## iOS

### Appstore Connect Prerequisites
https://appstoreconnect.apple.com/
1. Make sure you are an Apple Developer or part of an Apple University Team
TODO: Confirm and finish this section:
2. Get your device added to the approved devices for the team
3. Create an app bundle?
4. Create a provisioning profile?
5. Download the provisioning profile.

### Testing using Runner
1. Connect an iPhone to the MacBook and trust the computer.
2. On the iPhone, go to *Settings > Privacy & Security*.
3. Scroll all the way down to the *Security* section and turn on *Developer Mode*. When prompted, restart the phone to activate the *Developer Mode*.
4. Open your project in VS Code and open a new terminal. Make sure you are in the app's directory (the one that the *pubspec.yaml* file is in).
5. Run the command `open ios/Runner.xcworkspace` in the terminal and wait for Xcode to launch.
6. Go to the *Signing & Capabilities* tab and change the bundle identifier to the one you created earlier example: *com.testing.<appName>*
7. Import the provisioning profile you downloaded earlier.
8. Go to the *General* tab and make sure the information in Identity match the information in *Signing & Capabilities*
9. Select your device from the "Search bar" at the top of the window and click the play button.
10. The app will build and download to your phone using runner, you can use the app until you kill it or unplug the phone.

### Native Testing (App downloaded on phone)
1. Connect an iPhone to the MacBook an trust the computer.
2. If Developer Mode is not activated on the phone, follow the steps in the [Testing Using Runner](#testing-using-runner) section.
3. Open the iOS folder of your project in Xcode.
4. From the Menu Bar, choose *Product > Archive*. Or if you already have a build archived choose *Window > Organizer*.
5. Select *Distribute App*
6. Choose *Development* as the method of distribution
7. Choose your device in *App Thinning* if you want to reduce the app size
8. Select your certificate and for Runner.App select your provisioning profile
9. Click *Export* and give it a name
10. Go to *Window > Devices & Simulators* and select your device
11. Under *Installed Apps*, click the + icon, then select the .ipa file from the Archive you exported earlier
12. After the app is downloaded, open it to make sure it works. 
13. You're all done, you can now unplug the phone and test the app whenever you want to.
