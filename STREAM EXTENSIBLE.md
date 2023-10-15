## Main Options

These are the primary options for this browser source in the main window:

<div align="center">
<img src="https://i.imgur.com/sjAtWSK.png" alt="Cdown" style="vertical-align:middle">
</div>

Here's what these options do:

- :eye: -> This option opens a preview window of the browser source.
- :page_facing_up: -> This option copies the URL that you should configure in OBS to capture the browser source.
- :gear:  -> This option opens a window displaying all the configurable source options. Further down, you can see each of these options detailed.
- :wastebasket: -> This option deletes the source and all of its saved configurations.

## Control from the Browser

<div align="center">
<img src="https://i.imgur.com/WGm7u9L.png" alt="Control-Cdown" style="vertical-align:middle">
</div>

This new window has the following options:

- **Two control buttons** -> `Start/Pause` and `Reset` that pause, resume, and reset the timer.
- **A row to add time** -> A row of buttons with predefined times to add to the timer.
- **An initial time editor** -> An editor to set the initial time you want to define for the browser source. **Note that if you wish to update this value in the browser source, you'll need to click on the `Reset` button.**
- **A row to subtract time** -> A row of buttons with predefined times to subtract from the timer.
- **Checkbox to Add Time Before Starting** -> A checkbox that, when activated, allows you to add time before the countdown begins.
- **Checkbox to Add Time While Paused** -> A checkbox that, when activated, enables you to add time when the countdown has been paused.
- **A message editor** -> An editor for the message that will appear when the timer expires. If not defined, it will display the time at 0 in the selected format.
- **Two format selectors (chronometer and countdown)*** -> The ability to change the format in which the timer is displayed in the browser source. Please note the following meanings:
  - `TT` -> It will display the total sum of this unit of time.
  - `(TT:)` or `(tt:)` -> It will only display if that unit of time is different from zero.
  - `tt` -> The unit of time as defined in the standard format.
  - `.000` -> It will display milliseconds at the end.
- **A font selector** -> The option to change the font of the timer text in the browser source.
- **A numeric control** -> The ability to adjust the text size of the timer in the browser source.
- **Three buttons to modify the format** -> The ability to modify the format of the text in the browser source.
- **Three alignment buttons** -> The ability to modify the alignment of the text in the browser source.
- **A color selector** -> The ability to change the color of the text in the browser source. You can select a color or use its hexadecimal code.

_*You can suggest more time formats by making a request at: [Feature Request](https://github.com/BrowserSourcesForOBS/obs-timer-controller/issues/new?assignees=&labels=suggestion&projects=&template=feature_request.yaml&title=%5BSUGGESTION%5D+Your+feature+request+title 'Get started')_

## Control via Websockets Sending

Several websockets are available for use with StreamDeck or similar applications. In these URLs, you need to replace `{PORT}`, which is the connection port defined in the code (by default, it's set to `3000`).

Following the examples provided on this Wiki page, we'll use `extensible01`. However, you can modify the URL for other sources if needed.

- `localhost:{PORT}/extensible01/control&start` -> Initiates the timer. Does not pause it.
- `localhost:{PORT}/extensible01/control&pause` -> Pauses the timer. Does not resume it.
- `localhost:{PORT}/extensible01/control&startpause` -> Simulates pressing the `Start/Pause` button.
- `localhost:{PORT}/extensible01/control&reset` -> Simulates pressing the `Reset` button.
- `localhost:{PORT}/extensible01/control&addtime={ttxx}` -> Adds time to the timer.
- `localhost:{PORT}/extensible01/control&subtime={ttxx}` -> Subtracts time from the timer.
  - `{ttxx}` should be replaced with the desired time and its unit for addition or subtraction.
  Available time units include:
    - `y` -> year
    - `mh` -> month
    - `w` -> week
    - `d` -> day
    - `h` -> hour
    - `m` -> minute
    - `s` -> second
    - `ms` -> millisecond
  
  For example:

  `localhost:{PORT}/extensible01/control&addtime=1m`

  `localhost:{PORT}/extensible01/control&subtime=60s`
