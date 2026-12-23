# ZG's Straight-Cut Gears

**A dynamic straight-cut gear whine system for [A-Chassis 1.5](https://create.roblox.com/store/asset/5181235975/AChassis-6-C-Version-15).**

Making an M3 GTR or any car with straight-cut gears, but every straight-cut gear sound plugin you find is terrible? This is what you need.

ZG's Straight-Cut Gears simulates the iconic **straight-cut gear whine**, commonly heard in sports and race cars equipped with sequential gearboxes.

The system uses two sounds working together to create a continuous and dynamic transmission whine, with volume and pitch adjustments based on engine RPM and the current gear.

## Features

- **Dynamic Gear Whine:** Simulates the characteristic sound of straight-cut transmission gears.
- **Two-Sound System:**
  - `TransmissionIntake` — Plays once every time you engage a new gear, whether upshifting or downshifting.
  - `TransmissionLoop` — Starts playing at 40% of the Intake's duration and loops until the next gear change.
- **Dynamic Audio:** Volume and playback speed are independently adjustable for each gear and dynamically controlled by engine RPM.
- **Smart Audio Behavior:** Automatically stays silent when the engine is off, during gear shifts, in Neutral or Reverse, and while the vehicle is stopped.
- **Plug & Play:** Just place the script in your A-Chassis Tune's `Plugins` folder and add the two required sounds to your DriveSeat.
- **Client-Sided:** Only the driver hears the transmission whine, avoiding unnecessary server-side audio replication.

## Installation

### 1. Download the files

Download the latest release or clone this repository.

The repository includes:

| File | Description |
|---|---|
| `ZG_TransmissionWhine.rbxm` | Plugin model containing the script and its built-in documentation. |
| `TransmissionIntake.mp3` | Short gear engagement sound. |
| `TransmissionLoop.mp3` | Looping straight-cut gear whine sound. |

### 2. Upload the audio files to Roblox

The provided `.mp3` files must be uploaded to Roblox as audio assets before they can be used in Studio.

1. Open the [Roblox Creator Dashboard](https://create.roblox.com/).
2. Upload `TransmissionIntake.mp3` and `TransmissionLoop.mp3` as separate audio assets.
3. Copy the resulting audio asset IDs.

**Note:** Make sure the uploaded audio assets are available to the experience you're using. Roblox audio permissions may prevent unauthorized experiences from loading them.

### 3. Configure the DriveSeat

Inside your vehicle's `DriveSeat`, create two `Sound` instances:

```text
DriveSeat
├── TransmissionIntake (Sound)
└── TransmissionLoop   (Sound)
```

Configure their properties:

| Property | TransmissionIntake | TransmissionLoop |
|---|---|---|
| SoundId | Your Intake asset ID | Your Loop asset ID |
| Looped | Automatically handled | Automatically handled |

**Important:**
- Both Sound instances must have the exact names shown above (case-sensitive).
- `TransmissionIntake` should be approximately 0.35 seconds long.
- `TransmissionLoop` should contain a seamless loopable audio sample.
- You don't need to manually configure the `Looped` property.

### 4. Install the plugin

Place `ZG_TransmissionWhine` inside your vehicle's A-Chassis Tune `Plugins` folder.

```text
Your Vehicle
└── A-Chassis Tune
    └── Plugins
        └── ZG_TransmissionWhine
```

### 5. Done!

Start your vehicle and test your transmission sounds.

No additional setup is required.

---

## Configuration

The plugin includes a `WhineData` table at the beginning of the script. This table allows you to configure the sound behavior independently for each gear.

### WhineData

Each gear has its own configuration:

```lua
WhineData[N] = {
    MinAlpha         = 0,
    MaxAlpha         = 1,
    MinVolume        = 0,
    MaxVolume        = 1,
    MinPlaybackSpeed = 0.6,
    MaxPlaybackSpeed = 0.7,
}
```

| Parameter | Description |
|---|---|
| `MinAlpha` | Beginning of the gear's RPM range (0–1). |
| `MaxAlpha` | End of the gear's RPM range (0–1). |
| `MinVolume` | Volume at the beginning of the RPM range. |
| `MaxVolume` | Volume at the end of the RPM range. |
| `MinPlaybackSpeed` | Playback speed (pitch) at the beginning of the RPM range. |
| `MaxPlaybackSpeed` | Playback speed (pitch) at the end of the RPM range. |

`MinAlpha` and `MaxAlpha` represent the position of the current RPM between `IdleRPM` and `Redline`, using the vehicle's `TuneData`.

### Example: 6-Speed Transmission

A typical 6-speed vehicle can have its RPM ranges divided evenly:

```lua
WhineData[1] = {MinAlpha = 0/6, MaxAlpha = 1/6, ...}
WhineData[2] = {MinAlpha = 1/6, MaxAlpha = 2/6, ...}
WhineData[3] = {MinAlpha = 2/6, MaxAlpha = 3/6, ...}
WhineData[4] = {MinAlpha = 3/6, MaxAlpha = 4/6, ...}
WhineData[5] = {MinAlpha = 4/6, MaxAlpha = 5/6, ...}
WhineData[6] = {MinAlpha = 5/6, MaxAlpha = 6/6, ...}
```

This is only an example. You can customize the RPM ranges, volume, and playback speed to achieve the desired sound for your vehicle.

**Additional behavior:**
- If your vehicle has more gears than configured in `WhineData`, the last configured gear's settings are automatically reused.
- Neutral (`0`) and Reverse (`-1`) never produce any transmission whine.

### Additional Settings

**MIN_SPEED (studs/second)**

Defines the minimum vehicle speed required for the transmission whine to play.

This prevents the sound from playing while the vehicle is stopped or moving too slowly.

Default value: `3`.

**TransmissionLoop Start Point**

By default, `TransmissionLoop` starts playing when `TransmissionIntake` reaches 40% of its duration.

Find the following line in the script:

```lua
if intakeProgress >= 0.4 and not loopPlaying then
```

Change `0.4` to adjust when the loop starts.

For example:
- `0.2` — Starts at 20% of the Intake.
- `0.4` — Starts at 40% of the Intake (default).
- `0.6` — Starts at 60% of the Intake.

---

## When Does the System Stay Silent?

The transmission whine is intentionally disabled under the following conditions:

- The engine is turned off.
- The vehicle is in Neutral or Reverse.
- A gear shift is currently happening.
- The vehicle is stopped or moving below `MIN_SPEED`.

This behavior is intentional: the system is designed to simulate straight-cut transmission gears under load while driving.

## Compatibility & Limitations

- **Framework:** A-Chassis 1.5.
- **Platform:** Roblox Studio.
- **Execution:** Client-Sided only.
- **Audio:** Requires two uploaded Roblox audio assets.

**Client-Sided Audio**

Only the driver will hear the transmission whine. Other players nearby will not hear it.

This is intentional and follows the same general approach used by A-Chassis's client-side vehicle sound systems, such as Exhaust and Redline.

---

## Troubleshooting

**The sounds don't play at all:**
- Check whether `TransmissionIntake` and `TransmissionLoop` exist inside `DriveSeat`.
- Make sure both instances have the exact expected names.
- Verify that both `SoundId` properties contain valid audio asset IDs.
- Check whether the audio assets are permitted for use by your experience.

**The sound plays while the vehicle is stopped:**
- Increase `MIN_SPEED` to a higher value.

**The Intake doesn't play when downshifting:**
- Make sure you're using the latest version of the plugin.

**Error: `attempt to perform arithmetic... on nil`:**
- Check whether `Car`, `IsOn`, and `Values` exist correctly in your A-Chassis Tune hierarchy.

---

## Credits & License

**Created by ZezinhoGoiano (a.k.a. Lewis M.)**

Originally developed for A-Chassis vehicles in Roblox Studio.

Feel free to use, modify, and share this plugin in your own projects. Credit is appreciated but not required.

If you encounter any bugs, have questions, or want to share your implementation, feel free to reach out.

**Enjoy!**
