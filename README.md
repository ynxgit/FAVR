# YNX MENU

An in-game mod menu for **American Football VR 0.0.28** (`com.CrystalApps.AmericanFootball`), built for Meta Quest 2.

The mod adds an in-game panel called **YNX MENU**. It has 7 categories and 27 mods. It also unlocks all shop items and rooms.

> [!WARNING]
> This is a modified APK. Use it only for private games with friends. Do not use it to break the game's rules or to harm other players. Use it at your own risk.

## Features

Open the **YNX MENU** panel in the game. Pick a category, then turn a mod on or off. Tap **< BACK** to return to the category list.

Mods marked **(CS)** only change what you see on your screen. Other players do not see them.

### Movement
- **Infinite Stamina** - stamina does not go down.
- **Infinite Boost** - boost does not go down.
- **Super Speed x2** - run twice as fast.
- **Long Dash** - dash goes farther.
- **Auto Sprint** - run without holding the sprint button.
- **Carrier Boost** - use it with Super Speed x2. When both are on, Super Speed x2 only works while you hold the ball. Carrier Boost alone does nothing.

### Ball
- **Fast Ball x1.5**, **Fast Ball x2**, **Fast Ball x3** - set the throw speed.
- **Perfect Spiral** - throws spin cleanly.
- **Ball Never Dies** - the ball does not die when it hits the ground.
- **Bigger Ball (CS)** - makes the ball bigger on your screen.
- **Low Ball Gravity (CS)** - throws stay strong, but the ball floats slowly.

### Defense
- **No Stumble** - you do not stumble.
- **No Fumble** - you do not fumble the ball.
- **Ghost Walk** - walk through other players.
- **Spam Hit All** - hits and stumbles every other player once per second until you turn it off.

### Online
- **Anti-Kick** - blocks the room owner from kicking you.
- **New ID On Kick** - gives you a new ID after a kick, so you can join the room again.
- **Join Full Rooms** - tries to join rooms that are already full.

### Practice
- **Fast Ball Dispenser** - the ball dispenser gives balls faster.
- **Fast Ball Thrower** - the automatic thrower throws balls faster.

### Visual
- **Spoof Score 99999 (CS)** - both scoreboard numbers show 99999 on your screen. Turn it off to see the real score again.

### Host
- **Force Host** - changes your ID to the room owner ID, so you can kick players. Turn it on before you join a room. If you are already in the room, leave and join again.
- **Real Score 99999 (Host)** - tries to set the real scoreboard to 99999. The server must allow it.
- **Timer Freeze (Host)** - tries to pause the match clock. The server must allow it.
- **Bigger Lobby (Host)** - raises the room player limit on your lobby screen.

## Install (no PC needed)

You do not need a computer. Do all steps on your headset.

1. Open your **Library**.
2. Find **American Football VR** and tap **Uninstall**.
3. Open the **Browser** on your headset.
4. Go to the **Releases** page on this GitHub page and download the APK file.
5. Open the **Files** app on your headset.
6. Find the APK you downloaded and tap it.
7. The headset may ask if you want to restore the app. Tap **Cancel**.
8. Wait for the install to finish. Then tap **Done**.
9. Go back to your **Library**. The game is there again.

### Every time you start the game

A prompt opens when you start the game. Tap **Open app**. Do not tap **Cancel** or **Restore app**.

The game then starts with the **YNX MENU** panel.

> If you tap **Cancel** or **Restore app** by mistake, the game will not start with the mod. Start the game again and tap **Open app**.

## Build (for developers)
The build script uses local tools. Edit the paths at the top of `work/build_mod.sh` to match your computer.

You need:
- `apktool.jar`
- Android NDK r27c (`aarch64-linux-android24-clang`)
- Android build-tools 16
- Java
- Python

The base files are:
- `americanFootball.apk` - the original APK. Do not edit it.
- `decompiled/apktool/` - the decompiled game.
- `work/modmenu.c` - the mod source code.
- `work/patch.py` - static unlock patches.
- `work/build_mod.sh` - the build script.

Run the build:

```bash
bash work/build_mod.sh
```

The script makes a new APK at `patched/americanFootball_mod.apk`. It prints `BUILD_OK` when the build works.

## Notes

- The host mods need the server to allow them. They may not work in every room.
- Some features are not yet tested on a headset. Test each mod before you use it in a real game.
- Update logs are in `update_log.txt`, `update_log_v2.txt`, `update_log_v3.txt`, and `update_log_v4.txt`.
