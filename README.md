# MVMLighting



**MVMLighting Pulse Pro** is a lighting and timecode controller for **grandMA3** on macOS and Windows. It supports portable use and permanent installation.
   
![](images/UI_2.png)

## Features

- Analyze full songs and build musical cue arcs with an **unlimited amount of cues***, including intro, groove, break, build, drop, and outro sections.
- Generate moving-head pan and tilt phasers for moving spots and moving washes, including Figure 8, Ballyhoo, pan sweep, and tilt wave actions.
- Queue tracks and analyze upcoming songs while audio continues playing.
- Prepare sequences in grandMA3 without interrupting the live show, then crossfade audio and lighting automatically over **0–12 seconds**.
- End full-song sequences with a soft **3-second fade to black**.
- In **TIMECODE** mode, use the built-in player to trigger grandMA3's internal Timecode slot.
- Control dimmer, hue, saturation, fog encoders, and the Grand Master from the app.

## Requirements

- newest version of MVMLighting
- grandMA3 2.5.1 or newer
- macOS or Windows
- Python 3.11 or newer

## Quick start

1. Download MVMLighting Pulse Pro [here](https://github.com/MVM-Lighting/Pulse-Pro/releases/)
2. Launch MVMLighting and you should be greeted by the **Setup Screen** like the one below.
3. Click **Auto-Configure grandMA3 Now**. MVMLighting enables the session and configures OSC input on port `8000`, including `Receive` and `ReceiveCommand`.
4. In MVMLighting, click **Read Patch** to detect supported fixtures, including moving spots, moving washes, LED bars, and haze/fog fixtures.
5. Confirm the OSC settings in grandMA3 if needed:
   - Open **Menu → In & Out → OSC**.
   - Set the interface to `lo0 (127.0.0.1)`.
   - Set **Enable Input** to **On**.
   - Set Row 1 **Port** to `8000`.
   - Set **Receive** and **ReceiveCommand** to **Yes**.
6. Configure the show from **Settings** (gear icon) in MVMLighting.
7. For Issues please either use the `Feedback` button provided in the Programm or report an Issue [here](https://github.com/MVM-Lighting/Fun-Light/issues)

![](images/UI_1.png)

## Settings

The Settings panel includes:

- Dark or light theme
- Five accent colors
- German or English language
- Cue density from 12 to 48 cues
- Moving Head Action
- grandMA3 host and port settings

## Playback and playlists

Queue multiple tracks in the playlist. MVMLighting can analyze the next song silently while the current audio plays, then prepare its sequences in grandMA3. Automatic audio and lighting crossfades can be set from 0 to 12 seconds.

For full-song analysis, MVMLighting creates a musical cue arc of 18–48 cues and a soft 3-second fade-to-black ending. Energetic cues can launch multi-step pan and tilt phasers on moving spots and moving washes.

![](images/UI_1.png)
## Controls and shortcuts

| Action | Control |
| --- | --- |
| Start, pause, or stop playback | `▶`, `❚❚`, and `■` in the bottom player |
| Preview the previous or next cue | `↑` / `↓` (preview is yellow) |
| Run the cue | `Enter` (GO is green) |
| Cancel cue preview | `Esc` |
| Adjust Grand Master | Grand Master slider, 0–100% |
| Adjust dimmer, hue, saturation, and fog | On-screen encoders |
| Add an effect or fog preset to a cue or executor | Drag and drop from the Effects/Fog Pool |

In **TIMECODE** mode, the bottom player controls grandMA3's internal Timecode slot for synchronized playback.

## Portable and installed use

MVMLighting can run portably from a USB drive or be installed permanently. The guide lists DMG installation for macOS and Setup.exe for Windows. Installed workspace data is stored in `Documents/MVMLighting`.


***Paid subscription only!**
