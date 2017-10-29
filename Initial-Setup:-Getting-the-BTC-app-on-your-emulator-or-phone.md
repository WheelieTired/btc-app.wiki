# BTC-App setup/running on an emulator
## To install Android SDK tools

The easiest way to get the app running is to use Android studio and install a 25.2.x version of the source tools. Otherwise, there will be missing libraries that the btc-app uses and building will fail. A work-around for this issue is to install the /templates/gradle/wrapper functionality that is missing:

https://androidsdkoffline.blogspot.com/p/android-sdk-tools.html

Any of the 25.2.x versions should work. Versions after 25.2.x such as 25.3.x do not have the tools that are needed to run the BTC. 

1. Download and unzip the 25.2.x version of the sdk tools 
2. Rename the original sdk folder installed with Android Studio.
3. Move the tools folder downloaded from 25.2.x to the sdk folder installed with Android Studio


## To resolve dependencies to be able to set up an emulator:

1. Launch the Terminal in Android Studio
2. Note the path to your "android.bat" file, for example mine is "D:\AppData\Local\Android\sdk\tools\android.bat"
3. Run the command: "D:\AppData\Local\Android\sdk\tools\android.bat" sdk
4. Resolve existing dependencies and make sure to install an Intel x86 Atom System Image under "Android 8.0.0 (API 26)". If you can, you should also install the "Intel x86 Emulator Accelerator (HAXM installer)" under the Extras folder.
5. If you get the same issue I got, "not compatible with windows" when trying to install the HAXM installer, install it at: https://software.intel.com/en-us/android/articles/intel-hardware-accelerated-execution-manager
6. Unzip and run the "intelhaxm-android.exe"
7. Run silent_install.bat

## To set up an Android Virtual Device (AVD) to run with the emulator:

1. Launch the Terminal in Android Studio
2. Note the path to your "android.bat" file, for example mine is "D:\AppData\Local\Android\sdk\tools\android.bat"
3. Run the command: "D:\AppData\Local\Android\sdk\tools\android.bat" avd
4. Create a new device by clicking the "New..." button and fill in the details with the device you want

For more information see this guide: https://www.embarcadero.com/starthere/xe5/mobdevsetup/android/en/creating_an_android_emulator.html

Run the "npm run start:android-sim" command

If your emulator isn't launching properly, make sure you check off "use native gpu" when creating your AVD.
