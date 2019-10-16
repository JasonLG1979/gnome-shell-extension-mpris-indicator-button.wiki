The preferred method of installation is via the [GNOME Extensions site](https://extensions.gnome.org/extension/1379/mpris-indicator-button/) But since there is no compiling necessary installing manually basically amounts to just copy & paste.  

## Manual install from git master

* <b>Clone the repo</b>

    ```git clone https://github.com/JasonLG1979/gnome-shell-extension-mpris-indicator-button.git```

* <b>cd into the gnome-shell-extensions-mpris-indicator-button directory</b>

    ```cd gnome-shell-extension-mpris-indicator-button```

* <b>Copy the Extension to ~/.local/share/gnome-shell/extensions/</b>

    ```cp -a mprisindicatorbutton@JasonLG1979.github.io ~/.local/share/gnome-shell/extensions/mprisindicatorbutton@JasonLG1979.github.io/```

* <b>Restart GNOME Shell or logout and then back in</b>

    In X you can restart GNOME Shell by pressing Alt+F2, once you get a prompt enter an "r" (no quotes) and then press ENTER.

    In Wayland you'll need to logout and then back in.

* <b>Use gnome-shell-extension-prefs to enable the extension</b>

    ```gnome-shell-extension-prefs```