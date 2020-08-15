A recording is useless if we can't play it back. So, this mod allows that! During playback, the mod will set the player's position and keystrokes every client tick from the recording.

## How to Open a Recording
There are two ways to open a recording (depends if it's saved or not). The following will make use of two, similar Guis.

**Note**: If you want to open a recording you just made, you don't need to do the following. The mod automatically loads the recording after it has been stopped.

### Open Recording From Record History
 * Press the `Save` key-bind and the `Save Recording` Gui will appear.
 > ![Save Recording Gui](https://github.com/elmfrain/parkour_recorder/wiki/playback/select_recording_from_history.png)

 * From the `Record History` section, select one of the recordings. The mod will highlight the recording you selected and will display some information about it under the `Information` section. Then click on `Open` and the mod will load the recording and exit the Gui.
> ![Open Recording](https://github.com/elmfrain/parkour_recorder/wiki/playback/select_recording_selection.png)

**Note**: All unsaved recordings are shown from oldest (from the top) to latest (to the bottom). If the list contains more than 32 records, it will delete the oldest recording on the list.

### Open A Saved Recording
Opening a saved recording is very similar to [Open Recording From History](https://github.com/elmfrain/parkour_recorder/wiki/Playback#how-to-open-recording-from-record-history), and the only thing different is that you press the `Load Recording` keybind (set to N by default) and the `Load Recording` Gui will appear (as shown below).

> ![Open Recording](https://github.com/elmfrain/parkour_recorder/wiki/playback/select_recording.png)

> * If you came from **Getting Started** click [here](https://github.com/elmfrain/parkour_recorder/wiki#getting-started) to go back.

## How to Play Recording
* If a recording is loaded, press the `Play` key-bind (set to P by default). The session indicator will appear on the top-right of the screen saying that the mod is currently `Waiting For Player` followed by the recording name. If it doesn't appear, it means that the mod doesn't have a recording loaded and you have to [open](https://github.com/elmfrain/parkour_recorder/wiki/Playback#how-to-open-a-recording) one first.
> ![Waiting For Player Hud](https://github.com/elmfrain/parkour_recorder/wiki/playback/waiting_for_player_hud.png)

* A green arrow (as shown below) will appear at the starting location of the recording. Go towards it and the mod will begin playback when you are within a ¼ block radius of the top center of the shaded cube.
> ![Arrow Particle](https://github.com/elmfrain/parkour_recorder/wiki/playback/arrow.png)

* The player will begin to transition into the starting position and the session indicator will be changed to `Playing` followed by the recording name. At this point, the mod is controlling the player and you lose control of it.
> ![Playing Hud](https://github.com/elmfrain/parkour_recorder/wiki/playback/playing_hud.png)

* The mod will continue playback until it reaches the finish flag (as shown below) that appears at the ending location of the recording, or if the `Play` key-bind is pressed during playback, the mod stops it. When playback has stopped, you regain control of the player and the session indicator will be changed to `Stopped` followed by the recording name.
> ![Finish Flag Hud](https://github.com/elmfrain/parkour_recorder/wiki/playback/finish.png)

> * If you came from **Getting Started** click [here](https://github.com/elmfrain/parkour_recorder/wiki#getting-started) to go back.

**Note**: If the mod detects that the player is kicked back (usually by a server's anti-cheat or by lag) the mod cancels playback automatically to prevent from being kicked. The mod detects a kick-back when the player is teleported more than 5 blocks away from the prerecorded path, but if the mod detects that the player teleported greater than 7 blocks away from the path, it assumes that it is expected and playback will continue.

# Overriding
Overriding is one of the main features of this mod that is very useful for helping us progress through tough parkour maps without backtracking. The feature allows the user to correct a mistake within a recording by allowing us to take control of the player right before it occurs.

* Play the recording, and wait for the player to reach the location right before the mistake happens.

* When the player reaches the location we desire, click on the `Override` key-bind (set to the 'up' arrow on the mouse by default). The session indicator will change from 'Playing' to 'Overriding' followed by the recording name, and you will instantly gain control of the player.
> ![Overriding Hud](https://github.com/elmfrain/parkour_recorder/wiki/playback/overriding_hud.png)

**Note**: The instant you start overriding, the mod will make a partial copy of the original (from the beginning to the instant overriding was started) and then the mod will start recording the rest until stopped.

* When we want to quit overriding, you can press the `Record` key-bind (set to R by default) or the `Override` key-bind. The session indicator will change to `Stopped` followed by the new, overridden recording name.
> ![Stopped Hud](https://github.com/elmfrain/parkour_recorder/wiki/recording/stopped.png)
