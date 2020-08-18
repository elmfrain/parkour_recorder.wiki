The Timeline Gui is a useful feature in this mod that allows you to quickly preview/replay a recording. Its video-player-like controls makes it quick and easy to navigate through the recording.

## Workflow
When the mod doesn't have a recording loaded, the Timeline Gui will not do anything exciting.

> ![No Recording](https://raw.githubusercontent.com/wiki/elmfrain/parkour_recorder/timeline/no_recording.png)

It will tell you that no recording is loaded and all the controls are disabled. In order to load a recording, you have to [open](https://github.com/elmfrain/parkour_recorder/wiki/Playback#how-to-open-a-recording) or [record](https://github.com/elmfrain/parkour_recorder/wiki/Recording#how-to-record) one first.

***

Once a recording is loaded, the Gui will display the name of the recording and its controls will be active.

> ![Replay](https://raw.githubusercontent.com/wiki/elmfrain/parkour_recorder/timeline/replay.png)

You will now be able to click and drag on the timeline below or use the controls to seek though the recording. The mod will set the view perspective to a `viewer` entity in order to correctly display the positioning on a selected frame. The player wont be affected.

**Note**: The units used in the timeline are called `ticks`. The game runs at 20 times per second (20 ticks), so each second will be 20 ticks.

In addition to seeking, there is a settings menu that will appear when the `gear` button is toggled. Currently, this mod can only control the speed of the preview, but, in the future, there may be more settings added.

> ![Settings](https://raw.githubusercontent.com/wiki/elmfrain/parkour_recorder/timeline/settings.png)

***

While previewing, you can click the `Start Here` button on the top (after the name of the recording) to set the recording's starting position to the selected frame. This is useful for when a parkour map has checkpoints; you can select the frame where the player is at the last checkpoint so that you don't have to save multiple recordings for each checkpoint on the same map.

> ![Start Here](https://raw.githubusercontent.com/wiki/elmfrain/parkour_recorder/timeline/start_here.png)

**Tip**: When selecting a frame to start from, chose the one where the player is on the ground so that the starting location isn't in mid-air. Starting in mid-air could cause you to get kicked from a server.

Once `Start Here` has been pressed, you will notice the green arrow (that will appear while `Waiting For Player`, shown below) will move to the selected location during preview. You will now be able to start here instead of having to start all the way at the beginning of the recording.


> ![Arrow](https://raw.githubusercontent.com/wiki/elmfrain/parkour_recorder/playback/arrow.png)

## Use During Playback

The workflow that was mentioned previously will only work if the mod is not active (either not recording nor playing). However, if you open the Timeline Gui during playback (activated with `Play` key-bind), the Gui will update the timeline below based on the current frame your on during playback. You won't be able to control or manipulate the current playback, so the controls will be disabled.

> ![Playback](https://raw.githubusercontent.com/wiki/elmfrain/parkour_recorder/timeline/playback.png)

