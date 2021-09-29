# Windows

Follow the below steps to produce standalone executables for Windows. You can also use the same steps to produce export artifacts for Mac OS and Linux, by selecting the relevant platforms in the Export Options.

1. Open the sketch in Processing, using Java mode.
2. Go to File > Export Application.
3. **Verify that "Embed Java" is enabled** and "Presentation Mode" is disabled (this setting is irrelevant, as the games are full screen anyway, see [this link](https://github.com/processing/processing/wiki/Export-Info-and-Tips#presentation-mode-features) for more details on what this setting does).
4. Wait for the build process to complete.
5. You should have an `application.windows64` and `application.windows32` folder in the same directory as the sketch files. These are 64-bit and 32-bit Windows executables respectively.
6. (Optional) Remove the source folder, as the games do not need this folder to be playable.

# Android

## Generating the package

Follow the below steps to produce package files that can be installed on an Android device. These steps will assume you have already installed the [Android Mode library](https://android.processing.org/install.html).

1. Open the sketch in Processing, using Android mode.
2. Build the sketch.
3. In the console output, make a note of the build folder. On Windows, it would normally look something like `C:\Users\<current user>\AppData\Local\Temp\android<a bunch of numbers>sketch`.
4. Go into the `app\build\outputs\apk\debug` subfolder, where an .apk file should exist after the sketch has finished building.
5. Copy the .apk file to a more memorable location on your computer.

## Installing the package

Follow the below steps to manually install the package on your device. Note that the package is automatically installed when the sketch is run in Android Mode while the device is attached.

To install the Android package file onto your device:
1. Connect your target Android device to your computer, either by USB cable or other means.
2. Copy the .apk file from your PC onto your device, placing it in the Download folder of said device.
3. On your Android device, open your File Manager app and locate the .apk file in the Downloads section.
4. Press the .apk file to install it on your device. You may need to temporarily disable certain security settings that prevent arbitrary apps from being installed like this one.
5. After installing, the game should be playable.
