# Quietly – Smart Sound Automation

> *Silence when you need it. Sound when you don't.*

Quietly is a native Android app (Java) that automatically switches your phone between Normal, Vibrate, and Silent modes, based on **where you are** and **what time it is**, so you never have to remember to mute your phone in a class, library, or meeting again.

## Features

- **Silent Zones (geofencing)** – define locations on the map; the phone switches sound mode automatically when you enter or leave them.
- **Time-based Schedules** – set recurring schedules (e.g. lecture hours) that change the sound mode using exact alarms.
- **Important Contacts** – lets chosen contacts still get through while automation is active (via Do Not Disturb access).
- **History log** – a record of every automatic sound-mode change, stored locally.
- **Notifications** – optional alerts on zone entry, zone exit, and schedule triggers.
- **Reliable in the background** – automation is restored after device reboot, app update, and time/timezone changes.
- **Onboarding & permission flow** – guided setup for location, background location, Do Not Disturb, notifications, and battery optimization.

## Tech Stack

- Java, Android SDK (min SDK 26)
- XML layouts, Material Components, ViewBinding, ViewPager2, RecyclerView
- Room (SQLite) for zones, schedules, and history
- Google Play Services Location – `GeofencingClient` and `FusedLocationProviderClient`
- `AlarmManager`, `BroadcastReceiver`s (boot, time change, geofence, schedule)
- `AudioManager` and `NotificationManager` (Do Not Disturb policy)

## Architecture

```
app/src/main/java/com/example/quitely/
├── activities/      # Splash, Onboarding, Welcome, Add/Edit Zone, Add/Edit Schedule, Important Contacts
├── fragments/       # Dashboard, Silent Zones, Schedules, History, Settings
├── managers/        # SoundAutomationManager (central controller), GeofenceManager, ScheduleManager
├── receivers/       # Geofence, Schedule, Boot, TimeChange broadcast receivers
├── database/        # Room database, DAOs, entities
├── adapters/        # RecyclerView adapters
├── notifications/   # NotificationHelper
└── utils/           # PermissionManager, PreferenceManager
```

`SoundAutomationManager` is the single place that decides and applies sound-mode changes, whether they come from a geofence, a schedule, or a manual action.

## How to Run

1. Install [Android Studio](https://developer.android.com/studio) (latest stable).
2. Clone the repo, or download it as a ZIP and extract it:
   ```bash
   git clone https://github.com/<your-username>/Quietly.git
   ```
3. In Android Studio choose **File → Open** and select the `Quietly` folder. Let Gradle sync finish (first sync downloads dependencies).
4. Connect an Android phone with USB debugging on, or start an emulator (API 26+).
5. Press **Run ▶**.
6. On first launch, grant the permissions the app asks for (location, **"Allow all the time"** location, Do Not Disturb access, notifications) so automation can work in the background.

> Geofencing and Do Not Disturb behave most reliably on a real device. On an emulator, set a mock location from the emulator's *Extended controls → Location*.

## Permissions Used

| Permission | Why |
|---|---|
| Fine / Coarse / Background location | Detect entering and leaving silent zones |
| Notification policy access (DND) | Change sound mode and allow important contacts |
| Schedule exact alarm | Trigger schedules at the exact time |
| Receive boot completed | Re-register geofences and schedules after reboot |
| Post notifications | Notify about automatic changes |
| Ignore battery optimizations | Keep automation reliable in the background |

## Author

**Bristi Bisai** – B.Tech CSE, JIIT
