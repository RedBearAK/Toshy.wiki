The Toshy config file by default covers the following in Linux: 

- Some common general (global) shortcuts
- A selection of "wordwise" shortcuts like "delete line"
- Shortcuts specific to certain types of apps/windows:
  - Terminal emulator apps
  - Remote desktop apps
  - Virtual machine apps
  - File managers
  - Web browsers
  - Some dialogs and "child" windows
- App-specific shortcuts for some individual apps:
  - Firefox and variants
  - Chrome/Chromium and variants
  - Visual Studio Code and variants
  - Sublime Text apps
  - JetBrains apps
  - Some other common code/text editors
  - A few random specific apps

It may be that you will be using a Linux app that is cross-platform or just resembles an app that you use on macOS, and you may want to "Toshify" the shortcuts in that specific Linux app to make it behave more like the macOS app you're used to. To do this, you'll need to know the "application class" of the app you want to make a keymap for. The X11/Xorg server calls the attribute `WM_CLASS`. Under Wayland compositors it may have different names like `app_id` or `resourceClass`. 

To make it easier to get this info, I put together a "diagnostic dialog" using a Zenity window that will pop up when you use a certain keyboard shortcut. Naturally, the Toshy config has to be working and enabled for this to do anything. The shortcut is the physical equivalent of:

```
Shift+Option+Cmd+I,I (quickly double-tap the "I" key)
```

This will bring up a dialog showing a lot of different context info, such as the keyboard device you used to invoke the shortcut, and whether the current window is part of any of the major app groupings. Right at the top you'll see the app class you need to make a new keymap for your target application. 

## Where to put the new keymap (for testing)

The config file (`~/.config/toshy/toshy_config.py`) now has several marked "slices" where it is safe to put custom code that will be preserved if you re-install or upgrade Toshy. Outside of those slices, your code will appear to vanish if you re-install Toshy. But it will actually be in a backup folder that preserves the previous state of your config files each time the Toshy installer runs. 

The "slice" that's good for something like this is the one tagged with `user_apps`. That slice is also the intended spot to put fixes for laptop hardware/media keys, if necessary, like brightness and volume controls. In the default config, there's just one empty keymap with an appropriate `when` conditional for that purpose. 

