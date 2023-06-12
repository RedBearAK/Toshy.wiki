With the advent of Wayland, it's not as simple anymore as using `xset` to set your keyboard's repeat rate and delay.  

The following information came from a chat bot and could contain inaccuracies. Let me know if you find any!

 * * *  

To control keyboard settings on different desktop environments, you would use different tools and settings, as each environment has its own way of managing them. Here are the general instructions for some of the most popular environments:  

**GNOME**

For controlling the key repeat feature, the correct schema and keys are:

- Schema: `org.gnome.desktop.peripherals.keyboard`
- Key: `repeat` (to enable or disable key repeat), `delay` (to set the delay before keys start repeating), `rate` (to set the rate at which keys repeat).

You can disable key repeat with the following command:

```bash
gsettings set org.gnome.desktop.peripherals.keyboard repeat false
```

And enable it with:

```bash
gsettings set org.gnome.desktop.peripherals.keyboard repeat true
```

Be aware that these changes affect the entire system, not just your application, and they take effect immediately without needing a restart. 

**KDE Plasma**

KDE uses the `kwriteconfig5` tool to modify its settings:

- To disable key repeat:
    ```bash
    kwriteconfig5 --file ~/.config/kcminputrc --group Keyboard --key RepeatRate 0
    ```
- To enable key repeat:
    ```bash
    kwriteconfig5 --file ~/.config/kcminputrc --group Keyboard --key RepeatRate 25
    ```
  Replace `25` with the desired repeat rate.

After changing these settings, you will need to reload them with the following command:
  
  ```bash
  qdbus org.kde.kded5 /kded reconfigure
  ```

**Xfce**

Xfce uses the `xfconf-query` tool to modify its settings:

- To disable key repeat:
    ```bash
    xfconf-query -c keyboards -p /Default/KeyRepeat -s false
    ```
- To enable key repeat:
    ```bash
    xfconf-query -c keyboards -p /Default/KeyRepeat -s true
    ```

**LXQt**

LXQt uses `lxqt-config` for its settings, but unfortunately, it doesn't provide a command-line interface for changing them. You would need to do it manually through the GUI.

**MATE**

MATE uses `dconf` for its settings, similar to Gnome:

- To disable key repeat:
    ```bash
    dconf write /org/mate/desktop/peripherals/keyboard/repeat false
    ```
- To enable key repeat:
    ```bash
    dconf write /org/mate/desktop/peripherals/keyboard/repeat true
    ```

**Cinnamon**

Cinnamon also uses `dconf` for its settings:

- To disable key repeat:
    ```bash
    dconf write /org/cinnamon/desktop/peripherals/keyboard/repeat false
    ```
- To enable key repeat:
    ```bash
    dconf write /org/cinnamon/desktop/peripherals/keyboard/repeat true
    ```

**Budgie**

Budgie, being based on GNOME, uses `gsettings` for its settings:

- To disable key repeat:
    ```bash
    gsettings set org.gnome.desktop.peripherals.keyboard repeat false
    ```
- To enable key repeat:
    ```bash
    gsettings set org.gnome.desktop.peripherals.keyboard repeat true
    ```

Please note that for some of these desktop environments, you may need to log out and log back in, or restart the system for the changes to take effect.
