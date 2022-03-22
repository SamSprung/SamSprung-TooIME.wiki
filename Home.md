The first (and only) true Z Flip cover screen IME

After releasing the code to enable keyboards as part of SamSprung TooUI, this is a standalone cover screen IME. This project has been developed in the hope of one day being natively supported.

## Initial SamSprung Setup

If you would like to prevent incompatibility with Settings, Developer Options provides a toggle to allow overlays. This presents some risk for untrustworthy apps to interact with your device settings and should only be enabled if you trust all apps with overlay permission.

### Secure Lock Screen Setup

Settings -> Lock screen -> Screen lock type -> Fingerprints -> ON  
(Optional) Settings -> Biometrics and security -> Fingerprints -> Fingerprint always on -> OFF  
When launching an app, you will be prompted for fingerprint authentication

### Prevent Service Termination

Settings -> Battery and device care -> Battery -> Background usage limits -> Never sleeping apps -> +  
Select SamSprung TooUI / SamSprung Keyboard -> Add

### Configuration Overview

The extended menu below the main toggle includes support and donation options. The first button displays the current build number and will turn red when an update is available. Clicking it will install the new version. The second option will save or send a logcat, depending on whether you have access to automated reports. The last two options are for PayPal and Google Play donations.

![Support Image](supportitems.png)

Before reporting an issue, please make sure to install any pending updates. This can be done simply by launching the settings page. A popup will appear if there is a new update. The app (and keyboard overlay) will resume once it is installed.

PayPal and Google Play donations are accepted. Donations are completely optional, but are greatly appreciated and fund the creation of new features. Please keep in mind that many of these features are the inspiration for other apps, too.

### Permissions

![Permission Image](permissionitems.png)

Accessibility will allow the keyboard to function. The accessibility service is strictly designed to transmit user-initiated key events. All accessibility actions are one way and do not read any information from the device.

Enabling accessibility will enable the "Keyboard (IME)" settings. This is used to enable the onscreen keyboard. It only needs to be enabled as an option. It is not recommended to set it as default.

Overlay permission is what allows the keyboard to appear on top of other windows. Without it, the keyboard will not be visible when using other apps. This permission is required to use the keyboard.

### UI Options

![Configuration Image](keyboardoptions.png)

The color bar is a theme option. Click the bar to reveal the sliders and customize your theme. There are no preset themes. The color you choose will be used throughout the various menus and icons of the cover interface.

Sound and vibration options should be relatively obvious, but provide audible and tactile feedback when keys are pressed. This only applies to the conventional keyboard keys. Other buttons are silent and do not vibrate.

## SamSprung Keyboard

Close the cover, go to an app, click a text box, and start typing. It works much like the stock Android keyboard, only smaller.

Use the direction keys at the bottom to swap between letters and the number pad. Additional pages will be added in future releases.

Press the X at the bottom to close.

## Closing Remarks

Even if I should die poor, it will be with dignity.

The main project is free and open source, as this functionality was never meant to be locked. It does not include a keyboard, as this keyboard is the only paid feature. The keyboard also works with other launchers, so the fee covers the cost of testing and maintaining universal compatibility.

There are a number of other features that are not visible when using SamSprung, but play a large role in making it run. These features, some proprietary, have been written or modified specifically for this project. Steal them if you must, but don't think it goes unnoticed.
