The first step towards using this app, is getting it to compile. You can use the following list of steps to achieve that. It does not assume you are experienced in Android development, and was tested on both Windows and Ubuntu 19.10.

1. **Download the Android tooling.**
    * Go to https://developer.android.com/studio, and download the latest version of Android Studio (at the time of writing, version 3.6.3).
    * Go through the installation wizard to install it. This automatically installs not only Android Studio itself, but also all required tooling.

2. **Build TidepoolAPILib.**
    * In the Android Studio startup screen, choose *Check out project from Version Control* > *Git*, and use `https://github.com/Willem3141/TidepoolAPILib` for the URL.
    * Click *Tools* > *SDK Manager*, and in the list of Android versions (under *SDK Platforms*), select *Android 8.0 (Oreo)* (that is, API Level 26). Then click *OK* to download.
        * Troubleshooting: if you encounter the error `ERROR: Module 'tidepool-api-lib': platform 'android-26' not found.` then the platform was not properly installed. Make sure that you picked the right version.
    * Now click *Build* > *Make Module 'tidepool-api-lib'*. This should compile without errors (but may take a while, please be patient).
        * Troubleshooting: if you encounter compilation errors, please double-check if you cloned `https://github.com/Willem3141/TidepoolAPILib`, not `https://github.com/DorianScholz/TidepoolAPILib`. If that was not the issue, please let us know, so we can fix it!

3. **Build OpenLibre.**
    * Click *File* > *New* > *Project from Version Control* > *Git*, and now use `https://github.com/Willem3141/OpenLibre` for the URL. (If it asks about where to open it, you can answer *This Window*.)
    * Now click *Build* > *Make Module 'app'* to build the complete app.
        * Troubleshooting: again, if you encounter compilation errors, please let us know, so we can fix it.

4. **Test the compiled app.**
    * You can use either the emulator or an actual Android phone. If you have one, testing with an Android phone is heavily recommended as the emulator can be very cumbersome to use (and it is very slow, too).
    * **To test with the emulator:**
        * In the toolbar is a dropdown box labeled *No Devices*. Click that, and select *Open AVD Manager*.
        * Click *Create Virtual Device...*
        * Select a phone model (for example, the *Pixel 2*) and click *Next*.
        * Click the *Download* link for system image *Oreo*, with API Level 26. (You could also try other system images, but note that newer images are generally slower.) Accept the license, click *Next*, and wait until the installation has finished. Then select the image and click *Next* and *Finish*.
    * **To test with an actual phone:**
        * Connect your phone to the computer by USB, and make sure it is unlocked.
        * In the developer options in the settings (find out [here](https://developer.android.com/studio/debug/dev-options) to access these; the exact method depends on the Android version), switch on *USB debugging*.
        * If you're working on Windows, you may need to manually install device drivers. See [here](https://developer.android.com/studio/run/oem-usb) for more information. (If you're working on Linux, you don't need to install drivers.)
        * Select your phone in the dropdown box labeled *No Devices*.
    * Now click the *Run* button in the toolbar to either start the emulator, or launch the app on your phone.