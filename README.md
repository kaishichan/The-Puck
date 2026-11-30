# The Puck: MTG

## Contents

- [The Story](#the-story)
- [What is it?](#what-is-it)
- [Screenshots](#screenshots)
- [Hardware you need](#hardware-you-need)
- [Installing The Puck](#installing-the-puck)
- [Updating](#updating)
- [Custom icons and menu marks](#custom-icons-and-menu-marks)
- [Troubleshooting](#troubleshooting)
- [License and credits](#license-and-credits)

## The Story

This started out as a personal project to use for pre-release events and double as a gift to my MTG playgroup for
Christmas. I created "The Puck" to help track life, counters, and player status for the MTG formats my friends and I
play often: 1v1, Commander, 2HG.

Of course there are a bunch of life tracking apps out there, so I wanted to build something more personal. Most life
tracking apps use one device for the whole table. I wanted to focus on Linked Puck Play: each player gets their own
puck to track their life, counters, and statuses. On top of that I also added fun animations and animated table
actions like "Everyone Loses X" or "Opponents Lose X", which make the game more interactive.

This repository holds the firmware releases; the source code will follow once I have cleaned it up a bit.

**AI disclosure:** I'm a software engineer by day. Most of the code, images and animations were written or drawn with
AI coding tools, working from my designs and direction. I chose every feature and how it looks and feels, reviewed the
changes, and tested each release on real pucks. The screenshots show the screens as they look on the puck.

If The Puck earns a spot on your table and you'd like to say thanks:
[Buy me a booster pack (ko-fi.com)](https://ko-fi.com/chowdekai)

## What is it?

The Puck is a life tracker for Magic: The Gathering. It's a physical device with a round display screen and a
mechanical knob that sits on the table in front of you. Turn the knob to change your life. Swipe between pages for
counters (poison, energy, experience, radiation) and track commander damage taken/dealt. Gain statuses like Monarch,
Initiative, or City's Blessing.

### Game formats

| Game Format | Single Puck Mode | Linked Pucks |
| --- | --- | --- |
| **1v1** (20 life)<br>2 Players | **Solo:** tracks only you, but can log others for the record<br>**Vs:** tracks both players, split screen | **Linked:** kept in sync |
| **Commander** (40 life)<br>2-6 Players | **Solo:** tracks only you, but can log others for the record | **Linked:** kept in sync |
| **Two-Headed Giant** (30 team life)<br>4 Players | **Vs:** tracks both teams, split screen | **Linked:** a puck per team, kept in sync |

### Features

- **At the table**
  - Linked play: up to six pucks at one table, no phone, router or internet needed
  - Commander damage taken from/dealt to each opponent, partner commanders included
  - Table actions like "Everyone Loses X", "Opponents Lose X", "Life Drain X" and "Soul Siphon X", with their own
    animations
- **Tools**
  - True random first-player spinner
  - True random dice and coin (Yes/No coin, d4, d6, d8, d10, d12, d20)
- **Keeping track**
  - A game log with undo
  - End-of-game stats including a life graph
  - Game history is stored
- **Your puck**
  - Minor customizations for icons/menu marks
  - Updates over Wi-Fi or from a nearby puck

## Screenshots

| | | |
|---|---|---|
| ![1v1 selected](images/format-1v1.png) | ![Commander selected](images/format-commander.png) | ![Two-Headed Giant selected](images/format-2hg.png) |
| 1v1: 20 life each | Commander: 40 life each | Two-Headed Giant: 30 life a team |
| ![1v1 on one puck](images/one-vs-one.png) | ![Your life in a Commander game](images/your-life.png) | ![Two-Headed Giant on one puck](images/twohg-split.png) |
| 1v1 Vs on one puck, you and your opponent split view | Commander: your life, with your counters below | Two-Headed Giant on one puck, a half for each team |
| ![Counters](images/counters.png) | ![Commander damage](images/commander-damage.png) | ![Add a counter or status](images/add.png) |
| Counters: poison, energy, experience and radiation | Commander damage, taken and dealt | Add a counter or a status like Monarch or Initiative |
| ![First-player spinner](images/first-player.png) | ![Dice](images/dice.png) | ![Your profile](images/profile.png) |
| Who goes first: a true random spinner | Dice and a coin: tap to add, flick to reroll | Your profile: your name and colour, kept between games |
| ![Game settings](images/settings-game.png) | ![Sound and feel](images/settings-sound.png) | ![Display](images/settings-display.png) |
| Game settings for each format | Sound and feel: sound, volume, vibration | Display: brightness, animations, menu mark |

## Hardware you need

Note: I have only tested and flashed on one model so far. Details below.

The Puck runs on an off-the-shelf board, the **Guition JC3636K718C** round knob display. I use and test the
**JC3636K718C-I-Y1** version, which comes with a battery.

What's inside:

- ESP32-S3 with 8 MB PSRAM and 16 MB flash
- a 1.8" round touch screen, 360 × 360 (sold as 1.85")
- a knob with 28 clicks per turn (no push button)
- a haptic motor, a ring of 13 LEDs, and a small speaker
- USB-C charging, and a slide switch that turns it fully off

Where to buy: I bought mine from [this AliExpress listing](https://www.aliexpress.us/item/3256811599150126.html).

**Warning:** The listing has several versions. Make sure you pick the one that comes with the battery and has the RGB
light ring on the side of the device.

I haven't tried any other boards and can't guarantee it'll flash correctly if they are wired differently.

## Installing The Puck

You only need to do this once per new device. After that the puck can update itself over Wi-Fi or from another
updated puck.

You need a computer, a USB-C data cable (some cables only charge), and Python 3.

1. Install esptool, Espressif's flashing tool:

   ```
   pip install esptool
   ```

2. Download `puck-x.y.z-full.bin` from the latest release on this page.
3. Put the board into download mode. A new board runs Guition's own firmware, which doesn't answer over USB, so
   hold the BOOT button on the base board, switch the puck on (or plug it in), then let go.
4. Optional: Back up the original Guition firmware first, in case you want it back. This takes a few minutes:

   ```
   python -m esptool --chip esp32s3 read_flash 0 0x1000000 guition-backup.bin
   ```

5. Flash The Puck:

   ```
   python -m esptool --chip esp32s3 -b 460800 write_flash 0x0 puck-x.y.z-full.bin
   ```

6. Switch the puck off and on. You should see the logo, then the Home screen.

If esptool can't find the board, it usually means the cable only charges, or the board isn't in download mode. Try
step 3 again. If you have more than one serial device plugged in, add `-p` and the port, for example
`-p /dev/cu.usbmodem1101` on a Mac or `-p COM5` on Windows.

### First steps

1. Set your name and colour: Settings, Profile.
2. Add your Wi-Fi for updates: Settings, About Puck, Wi-Fi.
3. New to it? Settings, How to plays a short walkthrough over a sample game.

## Updating

On the puck, go to Settings, then About Puck, then Update.

- **Check over Wi-Fi** looks here for a newer release and installs it. The first time, the puck asks for your Wi-Fi.
  Tap Add Wi-Fi, scan the code on the screen with your phone, and type in your network there.
- **Get from a nearby puck** copies the update from another puck that already has it. On that puck, choose Update
  nearby pucks.

The puck needs at least 30% battery to update, and it won't update during a game.

Nothing is lost if an update goes wrong. The puck only switches to the new version after it has downloaded the
whole thing and checked it. If the download stops, or the new version doesn't start properly, it goes back to the
version it had. Your games, names and settings stay put.

The Puck is in beta until version 1.0. Until then, pucks on different versions may not link, so update every puck at
the table together.

## Custom icons and menu marks

You can swap in your own pictures from a computer.

1. Plug the puck in, then go to Settings, About Puck, USB Drive Mode.
2. Your computer shows a drive with two folders, `marks` and `icons`, and a `README.txt` with these rules.
3. Copy your files in, eject the drive, then tap Done. The puck restarts and uses them.

| Folder | File names | Size | Notes |
| --- | --- | --- | --- |
| `marks` | Any name ending `.png` | 48 × 48 | Extra menu marks to pick in Settings. Up to 16, each under 32 KB |
| `icons` | `1v1.png`, `commander.png`, `2hg.png`, `poison.png` | 128 × 128 | Replace the format icons and the poison icon. A one-color icon is tinted like the built-in one; a multi-color icon keeps its colors. Under 128 KB |

PNG only, and a transparent background looks best. A file that breaks the rules is ignored and the built-in one
shows instead. Delete a file to go back to the built-in one.

## Troubleshooting

| What you see | What to try |
| --- | --- |
| esptool can't find the board | Use a data cable, not a charge-only one, and put the board in download mode (hold BOOT while switching on) |
| "Update did not finish" | Charge above 30%, move closer to your router or the other puck, and try again. The old version is still there |
| "Can't reach the Wi-Fi" | The network is out of range or its password changed. Add it again from your phone |
| "Can't read the card" in USB Drive Mode | Switch the puck off and on with the slide switch, then try again |
| A puck can't join a linked table | Pucks on different versions can't link. Update both to the newest release |
| The screen stays dark | Charge it for a while, then use the slide switch to turn it off and on |

Found a problem? Please let me know, GitHub issues are welcome!

## License and credits

The Puck is unofficial Fan Content permitted under the Fan Content Policy. Not approved/endorsed by Wizards.
Portions of the materials used are property of Wizards of the Coast. ©Wizards of the Coast LLC.

The firmware is under the [PolyForm Noncommercial License 1.0.0](LICENSE). You're welcome to use it for yourself or
your playgroup. You can't sell it, or pucks running it.

The firmware also includes open source software and fonts under their own licenses, listed in
[NOTICES.md](NOTICES.md).
