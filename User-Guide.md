# Overview

For the most part this extension is pretty simple. There are no configuration options.

This is a list of the possible features and functionality of this extension. Not all players expose/support the below features or functionality via MPRIS. If a feature or functionality is not present or is non-functional in this extension for a given player it is because it is not exposed/supported by that player, or it is broken in that player's MPRIS implementation. A player may expose/support several, none or all of the below features or functionality in random combination.

There is no black or whitelisting of the below features or functionality in this extension. If you want a feature or functionality to work in a given player that does not already, you should file a bug report requesting said feature or functionality with that player.

<b>See [Here](https://github.com/JasonLG1979/gnome-shell-extension-mpris-indicator-button/wiki/Known-Player-Bugs) for Known Player Bugs.</b>
##
<i>In practice that means generally, if a UI element is visible it works and does stuff. Otherwise if it's not visible, well, you can't do whatever it was supposed to do via MPRIS in that player anyway, that's why it's not visible. Keyboard Shortcuts & Mouse Button Actions either work or they don't, again depending on if the Action is exposed/supported by that player via MPRIS. Certain UI elements are natural indications of what Keyboard Shortcuts & Mouse Button Actions are supported. For example, if there is not a volume slider for a player then obviously the volume control Keyboard Shortcuts & Mouse Button Actions are not going to be functional either, but if there is a volume slider then the volume control Keyboard Shortcuts & Mouse Button Actions will also be functional, and so on. Basically if you can do it in the UI you can do it with a Keyboard Shortcut and/or Mouse Button Action. This extension is designed to be usable without a mouse.</i>

![multi-player](https://github.com/JasonLG1979/gnome-shell-extensions-mpris-indicator-button/blob/master/data/multi-player.png)

<i>Above is an example of three different players that expose/support three different sets of features/functionalities.</i>
* * * *
# Features
### Indicator icon

![indicator-icon](https://github.com/JasonLG1979/gnome-shell-extensions-mpris-indicator-button/blob/master/data/tooltip.png)

<i>The indicator icon features a tooltip with the active player's current track info and playback status.

<i>The sort order to determine the active player is:</i>

 ```js
focused > playbackStatus > userTime > statusTime > mostRecentlyAdded
```
<i>Mouse Button Actions and Keyboard Shortcuts affect the active player.<i>
##
Mouse Button Actions                | Action     &nbsp;
:-----------------------------------|:-------------------------
<kbd>Secondary Click</kbd>          | Raise/Minimize Toggle
<kbd>Mouse Wheel Click</kbd>        | Play/Pause/Stop Toggle
<kbd>Forward Click</kbd>            | Volume Down
<kbd>Back Click</kbd>               | Volume Up
<kbd>Mouse Wheel Up</kbd>           | Skip Back
<kbd>Mouse Wheel Down</kbd>         | Skip Forward
<kbd>Mouse Wheel Left</kbd>         | Volume Down
<kbd>Mouse Wheel Right</kbd>        | Volume Up
<b>Keyboard Shortcuts</b>           | <b>Action</b>
<kbd>Ctrl</kbd>+<kbd>Space</kbd>    | Play/Pause/Stop Toggle
<kbd>Ctrl</kbd>+<kbd>Left</kbd>     | Skip Back
<kbd>Ctrl</kbd>+<kbd>Right</kbd>    | Skip Forward
<kbd>Ctrl</kbd>+<kbd>Up</kbd>       | Volume Up
<kbd>Ctrl</kbd>+<kbd>Down</kbd>     | Volume Down
<kbd>Ctrl</kbd>+<kbd>Return</kbd>   | Mute Toggle
<kbd>Shift</kbd>+<kbd>Left</kbd>    | Shuffle Toggle
<kbd>Shift</kbd>+<kbd>Right</kbd>   | Cycle Repeat Modes
<kbd>Shift</kbd>+<kbd>Return</kbd>  | Raise/Minimize Toggle
* * * *
### Player Section

![player-section](https://github.com/JasonLG1979/gnome-shell-extensions-mpris-indicator-button/blob/master/data/player-section.png)

<i>Mouse Button Actions and Keyboard Shortcuts are identical to the Indicator icon, except of course that they only affect that player.</i>
##
Mouse Button Actions                | Action     &nbsp;
:-----------------------------------|:-------------------------
<kbd>Secondary Click</kbd>          | Raise/Minimize Toggle
<kbd>Mouse Wheel Click</kbd>        | Play/Pause/Stop Toggle
<kbd>Forward Click</kbd>            | Volume Down
<kbd>Back Click</kbd>               | Volume Up
<kbd>Mouse Wheel Up</kbd>           | Skip Back
<kbd>Mouse Wheel Down</kbd>         | Skip Forward
<kbd>Mouse Wheel Left</kbd>         | Volume Down
<kbd>Mouse Wheel Right</kbd>        | Volume Up
<b>Keyboard Shortcuts</b>           | <b>Action</b>
<kbd>Ctrl</kbd>+<kbd>Space</kbd>    | Play/Pause/Stop Toggle
<kbd>Ctrl</kbd>+<kbd>Left</kbd>     | Skip Back
<kbd>Ctrl</kbd>+<kbd>Right</kbd>    | Skip Forward
<kbd>Ctrl</kbd>+<kbd>Up</kbd>       | Volume Up
<kbd>Ctrl</kbd>+<kbd>Down</kbd>     | Volume Down
<kbd>Ctrl</kbd>+<kbd>Return</kbd>   | Mute Toggle
<kbd>Shift</kbd>+<kbd>Left</kbd>    | Shuffle Toggle
<kbd>Shift</kbd>+<kbd>Right</kbd>   | Cycle Repeat Modes
<kbd>Shift</kbd>+<kbd>Return</kbd>  | Raise/Minimize Toggle
##
![close-button](https://github.com/JasonLG1979/gnome-shell-extensions-mpris-indicator-button/blob/master/data/close-button.png)

<i>In addition the close/quit button allows you to quit the player if supported by the player.</i>
* * * *
### Media Controls Section

![media-controls](https://github.com/JasonLG1979/gnome-shell-extensions-mpris-indicator-button/blob/master/data/media-controls.png)

<i>Not all players support shuffle/repeat functionality.</i>
##
Mouse Button Actions                | Action     &nbsp;
:-----------------------------------|:-------------------------
<kbd>Secondary Click</kbd>          | Play/Pause/Stop Toggle
<kbd>Mouse Wheel Up</kbd>           | Skip Back
<kbd>Mouse Wheel Down</kbd>         | Skip Forward
<kbd>Mouse Wheel Left</kbd>         | Volume Down
<kbd>Mouse Wheel Right</kbd>        | Volume Up
<b>Keyboard Shortcuts</b>           | <b>Action</b>
<kbd>Ctrl</kbd>+<kbd>Space</kbd>    | Play/Pause/Stop Toggle
<kbd>Ctrl</kbd>+<kbd>Left</kbd>     | Skip Back
<kbd>Ctrl</kbd>+<kbd>Right</kbd>    | Skip Forward
<kbd>Ctrl</kbd>+<kbd>Up</kbd>       | Volume Up
<kbd>Ctrl</kbd>+<kbd>Down</kbd>     | Volume Down
<kbd>Ctrl</kbd>+<kbd>Return</kbd>   | Mute Toggle
<kbd>Shift</kbd>+<kbd>Left</kbd>    | Shuffle Toggle
<kbd>Shift</kbd>+<kbd>Right</kbd>   | Cycle Repeat Modes
<kbd>Shift</kbd>+<kbd>Return</kbd>  | Raise/Minimize Toggle
* * * *
### Volume Section

![volume-control](https://github.com/JasonLG1979/gnome-shell-extensions-mpris-indicator-button/blob/master/data/volume-control.png)

<i>The volume controls function much like the system volume controls in addition to the added Mouse Button Action(s).</i>
##
Mouse Button Actions                | Action
:-----------------------------------|:------------------------
<kbd>Secondary Click</kbd>          | Mute Toggle

* * * *
### Playlists & Tracklist Menus

![playlists](https://github.com/JasonLG1979/gnome-shell-extensions-mpris-indicator-button/blob/master/data/playlists.png)

![tracklist](https://github.com/JasonLG1979/gnome-shell-extensions-mpris-indicator-button/blob/master/data/tracklist.png)

<i>The Playlists & Tracklist Menus function how you would expect.</i>

<i>Clicking on a Track or Playlist tells the player to go to that Track or Activate that Playlist.</i>

<i>Most players do not support playlists or tracklists.</i>