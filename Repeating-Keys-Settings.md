# Adjusting Keyboard Repeat Rate and Delay  

## Why This Matters for Toshy  

When you hold a key down on Linux, the system waits a short time (the **delay**) and then starts sending repeated keystrokes at a configured speed (the **rate** or **repeat interval**). These settings are controlled by your desktop environment or Wayland compositor — not by Toshy or the keymapper.  

The xwaykeyz keymapper includes optimizations to handle repeating keys efficiently. For simple remapped shortcuts (like holding `Cmd+Left` to move the cursor word-by-word), the keymapper delegates repeat to the compositor itself, which means the repeat happens at whatever rate your DE is configured for, using almost no extra CPU. A separate repeat cache handles other common repeat scenarios with similarly low overhead.  

In practice, this means you should rarely need to adjust your repeat settings just because you're using Toshy. However, if you're using remaps that produce **action lists** (macros that send multiple keystrokes per input), each repeat event requires the full sequence to be replayed. With a very fast repeat rate, this can cause input buffering or stuttering. If you experience that, try increasing your repeat delay or slowing down your repeat rate.  

Most desktop environments provide a GUI for adjusting keyboard repeat settings. The information below covers the CLI approach for common environments, which can be useful for troubleshooting or scripting.  

The Toshy config sets `throttle_delays()` with small default values (a few milliseconds
per keystroke) to ensure reliable output in environments like virtual machines, systems
with older CPUs, and setups using input method frameworks like IBus. For normal typing
and simple remaps this overhead is rarely noticeable, but for action lists (macros) that
send multiple keystrokes per input, the delays multiply with each keystroke in the
sequence. If a macro feels sluggish or you notice buffering when it repeats, you can try
reducing the `throttle_delays()` values in your config. The keymapper enforces a 1ms
minimum per keystroke internally regardless of what you set.

> **Caution:** Reducing the throttle delays below the Toshy defaults may cause dropped
> or misordered input in Unicode character entry sequences, multi-keystroke macros,
> virtual machines, or systems using IBus or other input method frameworks. If you
> experience those issues after lowering the values, restore the original defaults of 8 and 12.

 * * *  

## Contents  

- [X11/Xorg Sessions](#x11xorg-sessions)  
- [Wayland Sessions](#wayland-sessions)  
  - [GNOME (and Budgie)](#gnome-and-budgie)  
  - [KDE Plasma](#kde-plasma)  
  - [Cinnamon](#cinnamon)  
  - [MATE](#mate)  
  - [Xfce](#xfce)  
  - [Sway](#sway)  
  - [Hyprland](#hyprland)  
  - [LXQt](#lxqt)  
- [General Notes](#general-notes)  

 * * *  

## X11/Xorg Sessions  

On X11, the `xset` command works universally regardless of desktop environment:  

```bash
# Set delay to 300ms and repeat rate to 25 characters per second
xset r rate 300 25
```

The first number is the delay in milliseconds before repeating starts, and the second is the repeat rate in characters per second. To check your current settings:  

```bash
xset q | grep -A 2 "auto repeat"
```

Note that `xset` changes are not persistent across reboots or logouts. To make them stick, you'll need to add the command to your session startup (such as `~/.xprofile`, `~/.xinitrc`, or an autostart entry for your DE). Alternatively, use the DE-specific methods below, which typically persist automatically.  

 * * *  

## Wayland Sessions  

On Wayland, there is no equivalent to `xset`. Each compositor handles keyboard repeat settings independently. The method depends on your desktop environment or window manager.  

### GNOME (and Budgie)  

GNOME uses `gsettings` with the schema `org.gnome.desktop.peripherals.keyboard`. Budgie is GNOME-based and is expected to use the same schema, but this has not been verified on recent Budgie versions.  

The relevant keys are:  

- `repeat` — boolean, enables or disables key repeat  
- `delay` — initial delay in milliseconds before repeating starts (default: 500)  
- `repeat-interval` — time in milliseconds between each repeated keystroke (default: 30)  

```bash
# View current settings
gsettings get org.gnome.desktop.peripherals.keyboard delay
gsettings get org.gnome.desktop.peripherals.keyboard repeat-interval

# Set delay to 300ms and repeat interval to 30ms
gsettings set org.gnome.desktop.peripherals.keyboard delay 300
gsettings set org.gnome.desktop.peripherals.keyboard repeat-interval 30

# Disable key repeat entirely
gsettings set org.gnome.desktop.peripherals.keyboard repeat false

# Re-enable key repeat
gsettings set org.gnome.desktop.peripherals.keyboard repeat true
```

These changes take effect immediately and persist across sessions. You can also adjust these through the GUI at **Settings → Accessibility → Typing → Repeat Keys** (the exact path may vary by GNOME version).  

### KDE Plasma  

KDE stores keyboard repeat settings in `~/.config/kcminputrc` under the `[Keyboard]` section. The relevant keys are `RepeatDelay` (in milliseconds) and `RepeatRate` (in characters per second).  

**Plasma 5** uses `kwriteconfig5`:  

```bash
# Set delay to 300ms and rate to 25 characters per second
kwriteconfig5 --file kcminputrc --group Keyboard --key RepeatDelay 300
kwriteconfig5 --file kcminputrc --group Keyboard --key RepeatRate 25
```

**Plasma 6** uses `kwriteconfig6`:  

```bash
# Set delay to 300ms and rate to 25 characters per second
kwriteconfig6 --file kcminputrc --group Keyboard --key RepeatDelay 300
kwriteconfig6 --file kcminputrc --group Keyboard --key RepeatRate 25
```

After changing these values, you may need to log out and back in for them to take full effect, or open **System Settings → Keyboard** and click Apply to trigger a reload. You can also edit `~/.config/kcminputrc` directly — it's a plain INI-style file:  

```ini
[Keyboard]
KeyRepeat=repeat
RepeatDelay=300
RepeatRate=25
```

### Cinnamon  

> **Note:** The dconf paths below follow the expected pattern for Cinnamon but have not been verified against every version. Use `dconf dump /org/cinnamon/desktop/peripherals/keyboard/` to check which keys are available on your system.  

Cinnamon uses `dconf`:  

```bash
# View current settings
dconf read /org/cinnamon/desktop/peripherals/keyboard/delay
dconf read /org/cinnamon/desktop/peripherals/keyboard/repeat-interval

# Set delay and repeat interval
dconf write /org/cinnamon/desktop/peripherals/keyboard/delay "uint32 300"
dconf write /org/cinnamon/desktop/peripherals/keyboard/repeat-interval "uint32 30"

# Disable or enable key repeat
dconf write /org/cinnamon/desktop/peripherals/keyboard/repeat false
dconf write /org/cinnamon/desktop/peripherals/keyboard/repeat true
```

### MATE  

> **Note:** The dconf paths below follow the expected pattern for MATE but have not been verified against every version. Use `dconf dump /org/mate/desktop/peripherals/keyboard/` to check which keys are available on your system.  

MATE also uses `dconf`:  

```bash
# View current settings
dconf read /org/mate/desktop/peripherals/keyboard/delay
dconf read /org/mate/desktop/peripherals/keyboard/rate

# Set delay (ms) and rate (characters per second)
dconf write /org/mate/desktop/peripherals/keyboard/delay "uint32 300"
dconf write /org/mate/desktop/peripherals/keyboard/rate "uint32 25"

# Disable or enable key repeat
dconf write /org/mate/desktop/peripherals/keyboard/repeat false
dconf write /org/mate/desktop/peripherals/keyboard/repeat true
```

### Xfce  

> **Note:** The `xfconf-query` channel and property paths below have not been verified against every Xfce version and may differ on your system. You can list available keyboard properties with `xfconf-query -c keyboards -l` to confirm the correct paths. The GUI approach is more reliable here.  

Xfce uses `xfconf-query`:  

```bash
# View current settings
xfconf-query -c keyboards -p /Default/KeyRepeat/Delay
xfconf-query -c keyboards -p /Default/KeyRepeat/Rate

# Disable or enable key repeat
xfconf-query -c keyboards -p /Default/KeyRepeat -s false
xfconf-query -c keyboards -p /Default/KeyRepeat -s true
```

You can also adjust these through **Settings → Keyboard → Behavior**.  

### Sway  

Sway uses directives in its config file (`~/.config/sway/config`):  

```
input type:keyboard {
    repeat_delay 300
    repeat_rate 25
}
```

Here `repeat_delay` is in milliseconds and `repeat_rate` is in characters per second. You can also target a specific device by replacing `type:keyboard` with the device identifier from `swaymsg -t get_inputs`. Changes take effect on config reload (usually `$mod+Shift+c`).  

### Hyprland  

Hyprland uses its config file (`~/.config/hypr/hyprland.conf`):  

```
input {
    repeat_rate = 25
    repeat_delay = 600
}
```

Both values are in the `input` section. `repeat_rate` is in characters per second, `repeat_delay` is in milliseconds. The config is automatically reloaded when saved, though some input settings may require a session restart. You can also set these per-device using a `device { }` block — see the [Hyprland Wiki](https://wiki.hypr.land/Configuring/Keywords/) for details.  

### LXQt  

> **Note:** The GUI path below may vary by LXQt version. Look for keyboard-related options in the LXQt Configuration Center if the path doesn't match.  

LXQt does not currently provide a command-line interface for keyboard repeat settings. Use the GUI at **Preferences → Keyboard and Mouse** to adjust delay and rate.  

 * * *  

## General Notes  

Every desktop environment also provides a graphical settings panel for keyboard repeat. If you're unsure which command applies to your setup, the GUI is always a safe option — look for "Keyboard" in your system settings.  

If you're experiencing input buffering or repeated characters appearing too quickly while using Toshy, try increasing the delay (so repeating doesn't kick in as easily) or decreasing the rate (so repeats come in more slowly when they do). A delay of 300–500ms and a rate of 20–30 characters per second are reasonable starting points for most users.
