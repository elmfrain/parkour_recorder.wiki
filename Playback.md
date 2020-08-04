A recording is useless if we can't play it back. So, this mod allows that! During playback, the mod will set the player's position and keystrokes every client tick from the recording.

## How to Playback Recording
* After done recording, press the `Play` key-bind (set to P by default). The session indicator will appear on the top-right of the screen saying that the mod is currently `Waiting For Player`. If it doesn't appear, it means that the mod doesn't have a recording loaded and you have to [record](https://github.com/elmfrain/parkour_recorder/wiki/Recording) first.
> ![Waiting For Player Hud](https://github.com/elmfrain/parkour_recorder/wiki/playback/waiting_for_player_hud.png)

* A green arrow (as shown below) will appear at the starting location of the recording. Go towards it and the mod will begin playback when you are within a ¼ block radius of the top center of the shaded cube.
> ![Arrow Particle](https://github.com/elmfrain/parkour_recorder/wiki/playback/arrow.png)

* The player will begin to transition into the starting position and the session indicator will be changed to `Playing` followed by the recording name. At this point, the mod is controlling the player and you lose control of it.
> ![Playing Hud](https://github.com/elmfrain/parkour_recorder/wiki/playback/playing_hud.png)

* The mod will continue playback until it reaches the finish flag (as shown below) that appears at the ending location of the recording, or if the `Play` key-bind is pressed during playback, the mod stops it. When playback is done, you regain control of the player and the session indicator will be changed to `Stopped` followed by the recording name.
> ![Finish Flag Hud](https://github.com/elmfrain/parkour_recorder/wiki/playback/finish.png)