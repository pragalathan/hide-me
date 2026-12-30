# HideMe

HideMe closes the official YouTube app during quiet hours you choose. It is developed by PrimeByte Pvt Ltd and distributed as a sideload, outside the Play Store.

While HideMe is on, opening YouTube during quiet hours sends you straight to the home screen. Nothing else is shown. The YouTube icon stays in the launcher.

## Quiet hours

Each day of the week has its own switch, hide time, and allow time.

The first install uses weekdays from 10:30 PM until 6:00 AM the next morning. Saturday and Sunday are off. Change any day from the main screen.

If the hide time is later than the allow time, that block runs through midnight and ends the next morning. A night belongs to the evening it starts on: Friday can stay hidden until Saturday morning, while Sunday evening stays open, including early Monday, unless you turn Sunday on.

## First launch

You only need to do this once. It takes a few minutes, and you can do all of it on your phone. The names of some buttons may look a little different on your phone.

### Install HideMe

1. On your phone, open the [HideMe download page](https://github.com/pragalathan/hide-me/releases/latest).
2. Under **Assets**, tap the file whose name starts with **HideMe** and ends in **.apk**. If your browser warns that the file might be harmful, tap **Download anyway**.
3. When the download finishes, tap **Open**. You can also find the file later in your **Downloads** folder.
4. If your phone asks for permission to install unknown apps, tap **Settings**, turn on **Allow from this source**, and go back.
5. Tap **Install**.

If HideMe installs, skip ahead to [Turn HideMe on](#turn-hideme-on).

### If Play Protect blocks the install

Some phones show a Play Protect message such as **App blocked to protect your device**, followed by **App not installed**. Google shows this for many apps downloaded outside the Play Store that use accessibility. HideMe needs accessibility to notice when YouTube opens.

If you see **More details**, tap it and then tap **Install anyway**. If that option is missing, pause Play Protect for a moment:

1. Open the **Play Store** app.
2. Tap your profile picture in the top right corner.
3. Tap **Play Protect**.
4. Tap the settings gear in the top right corner.
5. Turn off **Scan apps with Play Protect**. If asked, choose **Pause**. If there is no pause option, choose **Turn off**. Your phone may ask for your screen lock.
6. Go back to your **Downloads** folder, tap the HideMe file, and tap **Install**.
7. Once HideMe is installed, return to the same Play Protect screen and turn **Scan apps with Play Protect** back on. This keeps your phone protected.

### Turn HideMe on

1. Open HideMe.
2. Choose a 4-digit PIN, then enter it again. Remember this PIN, because you will need it each time you open HideMe.
3. Tap **Turn HideMe on**. Your phone opens its accessibility settings.
4. Tap **HideMe**. On some phones it is inside **Installed apps** or **Downloaded apps**.
5. Turn on the switch and tap **Allow**.
6. Go back to HideMe and enter your PIN.

Before you turn it on, your phone shows this message: “HideMe, by PrimeByte Pvt Ltd, uses this service to notice when YouTube opens. During the hours you choose, it leaves YouTube. It does not read what is on screen.”

HideMe only watches the official YouTube app.

### If the HideMe switch is greyed out

Android may lock the switch and show a message about restricted settings. To unlock it:

1. Tap the greyed-out **HideMe** entry once and close the message. This step makes the unlock option appear.
2. Open your phone’s **Settings** app.
3. Tap **Apps**, then **HideMe**. You may need to tap **See all apps** first.
4. Tap the three dots in the top right corner, then tap **Allow restricted settings**. On some phones this option is on the page itself.
5. Confirm with your phone’s screen lock.
6. Go back to HideMe, enter your PIN, tap **Turn HideMe on**, and turn on the switch.

## Pause for a banking app

Some finance apps refuse to open while an accessibility service is on. Pausing inside the schedule is not enough. HideMe has to turn its accessibility service off.

1. Open HideMe.
2. Enter your 4-digit PIN.
3. Tap **Pause HideMe**.
4. Open the banking app.
5. When you are done, open HideMe, enter the PIN, and tap **Turn HideMe on**.

There is no reset inside the app. Clearing HideMe’s storage, or reinstalling it, removes the PIN. Five wrong entries make the pad wait 30 seconds.

YouTube stays available for the whole time HideMe is paused, including during quiet hours.

On this project’s own phone, **Turn HideMe on** switches the service back on from inside the app. Android does not allow that for a normal install. After sideloading onto another phone, **Pause HideMe** still turns the service off in one tap. **Turn HideMe on** opens the HideMe switch in system settings, and you turn it on there.

To make **Turn HideMe on** work inside the app on a phone you own, connect it with USB debugging and run this once after install:

```bash
adb shell pm grant com.tonystarklabs.hideme android.permission.WRITE_SECURE_SETTINGS
```

That grant applies only to HideMe’s own accessibility switch. It does not remove other accessibility services.

## Build

Open this folder in Android Studio, or from a terminal:

```bash
./gradlew :app:assembleDebug
```

The sideload package is `app/build/outputs/apk/debug/app-debug.apk`.

With a phone connected:

```bash
./gradlew :app:installDebug
```

The app needs Android 8.0 or newer. The app code is Java.

## License

Copyright (C) 2026 PrimeByte Pvt Ltd

HideMe is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. See [LICENSE](LICENSE).
