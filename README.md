# My Daily Life — Android Studio project

Modern dark Android app starter with:
- Daily routine checklist and scheduled reminders
- Calendar/date review
- Expense tracking in INR and editable budget
- Local audio picker (persisted document URI), audio preview, alarm volume and snooze preference
- Exact idle alarm scheduling and high-importance reminder notification channel

## Build
1. Install Android Studio (Ladybug or newer) and Android SDK 35.
2. Open this folder in Android Studio.
3. Let Gradle sync, then choose Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Install the resulting `app/build/outputs/apk/debug/app-debug.apk` on your Android phone.

## First launch
Grant notification permission. In Settings, tap **Allow exact alarms** and enable the permission in Android settings. For best reliability, allow background activity / unrestricted battery use for this app if your phone offers that setting.

## Important implementation notes
This is a starter project, not a tested production release. Exact alarms can be restricted by Android/OEM battery policies. The current sample schedules reminders for the current day and schedules a past time for the next day; calendar entries are reviewed by date. The saved snooze choice is a settings preference; a full alarm-dismiss/snooze screen and recurring alarm workflow remain to be implemented. BootReceiver is included as a hook but does not yet restore alarms after reboot. Test on your target Android version and device before relying on alarms.

The project uses SharedPreferences for local persistence and the Android Storage Access Framework for user-selected audio. The app does not upload your data.
