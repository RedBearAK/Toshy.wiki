This page is for anyone who wants to use Toshy on SteamOS, the system on the Steam Deck, with an external keyboard in Desktop Mode. On SteamOS, Toshy installs with Nix and Home Manager. The usual `install` command and the [one-line install command](https://github.com/RedBearAK/Toshy/wiki/How-to-install-Toshy-with-a-single-command) don't install it there: they stop and point to the steps below.  

The install, update and uninstall steps were tested in a virtual machine running SteamOS 3.9.10, not on a physical Steam Deck. See "What was tested" at the end. If you try it on a Deck, please report how it went on the [issue tracker](https://github.com/RedBearAK/toshy/issues/).  

◊

## Why SteamOS is different

The usual Toshy install adds native packages. On SteamOS that would mean turning off the read-only system, and the next SteamOS update would remove the packages again.  

With Nix, the programs Toshy needs go into `/nix`, which on SteamOS is a folder of the home partition, and a SteamOS update keeps it. The read-only system stays as it is. The installer also writes a few small settings files in `/etc`, and a list that tells SteamOS to keep them across updates.  

## Before you start

- Switch to Desktop Mode, and open Konsole (the terminal).
- Have about 4 GB free for `/nix`.
- Set a password for your user, if you have not done that yet. SteamOS has none at first, and `sudo` needs one:

```sh
passwd
```

◊

## Installing

Run all of the steps in the same Konsole window.  

### 1. Get Toshy

```sh
git clone https://github.com/RedBearAK/toshy.git ~/toshy
cd ~/toshy
```

### 2. Write the Home Manager configuration

```sh
bash ./nix/steamos-scaffold.sh
```

This writes `flake.nix` and `home.nix` in `~/.config/home-manager`, and prints the remaining steps, which are the same as the ones below. It installs nothing.  

If you already have a Home Manager configuration there, the script leaves it alone and prints the lines to add to it. Add them before going on.  

### 3. Install Nix

Skip this step if you already have Nix. The first command asks for your `sudo` password.  

```sh
sudo chown -R "$USER" /nix
sh <(curl --proto '=https' --tlsv1.2 -L https://nixos.org/nix/install) --no-daemon
```

### 4. Load Nix and turn on flakes

```sh
. ~/.nix-profile/etc/profile.d/nix.sh
mkdir -p ~/.config/nix
echo 'experimental-features = nix-command flakes' >> ~/.config/nix/nix.conf
```

### 5. Build the Toshy runtime

This downloads and builds what Toshy needs, and takes a few minutes.  

```sh
nix run github:nix-community/home-manager -- switch
```

### 6. Install Toshy

```sh
cd ~/toshy
./setup_toshy.py nix-install
```

On a first install it asks two questions, and then for your `sudo` password:  

- `Install a KWin script that enables macOS-like grouped window switching? [Y/n]` - Press `Enter` to install it, or answer `n`.
- `Can user "deck" run admin commands (via sudo/doas/run0)? [y/n]` - Answer `y`. Pressing `Enter` alone is not accepted here.

At the end, the installer checks that Toshy is running and says whether a reboot is needed. In the tests it was not. Switch to a different window once, so that Toshy starts to see which app is in front.  

If the closing message says that `~/.local/bin` is not in PATH, open a new Konsole window to use the `toshy-*` commands. There is no need to log out, which on SteamOS leads to Game Mode.  

### If it says the revisions are different

If Toshy changed on GitHub between step 1 and step 5, `nix-install` stops with "The Toshy runtime and this Toshy folder come from different revisions" before it changes anything. Run the commands it prints, and the install continues from there.  

◊

## Updating or switching branch

To update, paste this whole block into Konsole. Each command runs only if the one before it succeeded. The last one asks the admin question and for your `sudo` password again.  

```sh
nix flake update toshy --refresh --flake ~/.config/home-manager &&
git -C ~/toshy fetch origin &&
home-manager switch &&
cd ~/toshy &&
git checkout --detach "$(cat ~/.local/state/toshy/runtime/share/toshy/source-revision)" &&
./setup_toshy.py nix-install
```

`toshy-reinstall` does not reinstall anything on SteamOS, but it prints these commands, fitted to your Toshy folder.  

- To switch branch, first open `~/.config/home-manager/flake.nix` in a text editor and change the address in the `toshy.url` line to `github:RedBearAK/toshy/dev_beta` or `github:RedBearAK/toshy/main`. Then run the block above.
- If the `nix` or `home-manager` command is not found, load Nix in that window and run the block again:

```sh
. ~/.nix-profile/etc/profile.d/nix.sh
```

- If `git` refuses the checkout because you changed files in `~/toshy`, commit your changes or put them aside with `git stash`, and run the block again.
- Don't stop after `home-manager switch`. Until `nix-install` has run, the new runtime works with the old Toshy files.

A SteamOS update should need no Toshy steps. After the one in the tests (3.8.14 to 3.9.10), Toshy started by itself at the next login.  

◊

## Game Mode and Desktop Mode

Toshy runs only in Desktop Mode.  

- When you switch to Game Mode, Toshy stops. Your keyboard is not remapped in games.
- When you return to Desktop Mode, Toshy starts again by itself. In the virtual machine it was ready about 12 seconds after the desktop session began.

The reasons are explained in [Toshy, Game Mode and Desktop Mode](https://github.com/RedBearAK/toshy/blob/main/systemd-user-service-units/README_gamescope_sessions.md).  

◊

## Uninstalling

In Desktop Mode, run:  

```sh
cd ~/toshy
./setup_toshy.py uninstall
```

It asks two questions:  

- `This will completely uninstall Toshy. Are you sure? [y/N]` - Answer `y`.
- `Remove the Toshy "udev/uinput" rules file? [y/N]` - Answer `y` to remove it, along with the list that keeps Toshy's files in `/etc` across SteamOS updates. This needs your `sudo` password.

Your settings in `~/.config/toshy` are kept. The uninstall ends with a list of what else it left in place, with the command or setting to undo each item. The largest is the Toshy runtime in `/nix`. To remove it:  

1. Open `~/.config/home-manager/flake.nix` in a text editor and remove the Toshy parts: the `toshy.url` line, the word `toshy` in the `outputs` line, and the lines with `toshy.homeModules.toshy` and `services.toshy.enable`.
2. Apply the change, and free the space:

```sh
home-manager switch
nix-collect-garbage -d
```

The second command also deletes the older generations of anything else you installed with Nix, so you can't roll back to them. Nix itself stays installed.  

If you install Toshy again later, step 2 of the install finds your Home Manager configuration and doesn't write a new one. Put back the lines it prints, then go on from step 5.  

◊

## Known limits

- **External keyboards only.** Toshy is set to leave the Deck's own controls alone: the keyboard that the controller emulates, and the power and volume buttons.
- **Other handhelds:** Toshy doesn't have the names of their built-in controls yet, so it may treat some of them as a keyboard.
- **Small screen:** the Toshy Preferences window is taller than a 1280x800 screen has room for, so its last section is cut off.

◊

## What was tested

SteamOS 3.9.10 in a QEMU/KVM virtual machine, installed from Valve's recovery image, with KDE Plasma on Wayland:  

- The install steps on this page, and the update block
- Remapping in Desktop Mode, in Konsole and KWrite
- Switching to Game Mode and back, several times. Game Mode itself doesn't run properly in the virtual machine, so this covers Toshy stopping and starting, not playing a game.
- A SteamOS update from 3.8.14 to 3.9.10 with Toshy installed
- Uninstalling, and removing the runtime from `/nix`
