## Player Bugs

### GNOME Music

Does not always provide complete metadata for the Tracklist interface.(No cover art for some upcoming songs)
  * [bug report](https://bugzilla.gnome.org/show_bug.cgi?id=779215)

### Clementine

TrackList interface is broken.
  * [bug report](https://github.com/clementine-player/Clementine/issues/5794)
  * [bug report](https://github.com/clementine-player/Clementine/issues/5795)


### gmusicbrowser

Sends invalid/mangled album cover uri's. Resulting in no album art in the extension more often than not.
  * [bug report](https://github.com/squentin/gmusicbrowser/issues/138)

### RhythmBox

Does not implement the PlaylistChanged signal. Changing a playlist's name in RhythmBox is not reflected in the extension.
  * [bug report](https://bugzilla.gnome.org/show_bug.cgi?id=775207)

### Quod Libet

Doesn't send a linear volume value as it should to MPRIS but instead a cubic value. This results in their volume slider and ours not being in sync.
  * [bug report](https://github.com/quodlibet/quodlibet/issues/2439)

Shuffle and LoopStatus is broken.
  * [bug report](https://github.com/quodlibet/quodlibet/issues/2482)

### Spotify

The Linux client's MPRIS Implementation is minimally functional. 
  * [bug report](https://community.spotify.com/t5/Desktop-Linux-Windows-Web-Player/MPRIS-Implementation-is-severely-broken-in-the-Linux-client/td-p/1661880)

### Chromium/Chrome

Chromium/Chrome 75+ exposes a broken MPRIS interface.
  * [bug report](https://github.com/JasonLG1979/gnome-shell-extension-mpris-indicator-button/issues/10)