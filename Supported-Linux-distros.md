This is a list of Linux distributions and desktop environment (or window manager) variants where I've been able to test Toshy. For those distros with release versions provided, that is just what I happened to download and test. Older or newer versions of the same distro, within reason, may also work. Or they may have major incompatibilities (each major RHEL/CentOS version has needed different special handling methods, and Debian/Ubuntu are requiring some quirks handling lately).  

In some cases, like Fedora Asahi Remix or Red Hat Enterprise Linux, the support was reported by users. A few distros have not been tested but are so similar to an existing distro that they are virtually gauranteed to work, so they are listed specifically (e.g., Artix, Devuan, which are variants of Arch, Debian).  

Testing has almost entirely been on 64-bit versions of the listed Linux distros, but some 32-bit variants can still be made to work. There should normally be no problem running Toshy on the equivalent ARM version of the same distro, on something like a Raspberry Pi. Though you will probably want a Pi 4B+ or later and at least 4GB of RAM as a minimum, unless you have an extremely lightweight desktop environment like IceWM, JWM or similar.  

As noted in the main README, there is no Windows version of Toshy, unlike Kinto, the project that Toshy used for inspiration. But most of the popular or common desktop Linux distros should work with Toshy at this point. Search this page for your distro name. If you don't find it and don't know what original distro it's based on, ask a search engine or LLM, or look at `/etc/os-release` for a field like `ID` or `ID_LIKE` to see if its base distro is listed here as supported.  

Some distros have quirks or pre-requisites that couldn't be solved in the setup script. These will be noted under the distro name or in special call-out notes.  

◊

## Quick Links / Table of Contents

- [Fedora and Fedora Variants (DNF/RPM)](#fedora-and-fedora-variants)
- [Red Hat Enterprise Linux (RHEL), Clones, CentOS Stream (DNF/RPM)](#red-hat-enterprise-linux-rhel-clones-centos-stream)
- [openSUSE (Zypper/RPM-based packaging system)](#opensuse-rpm-based-packaging-system)
- [Mageia (From Mandriva/Mandrake, DNF/RPM)](#mageia-from-mandrivamandrake-dnfrpm)
- [OpenMandriva (From Mandriva/Mandrake, DNF/RPM)](#openmandriva-from-mandrivamandrake-dnfrpm)
- [PCLinuxOS (From Mandriva/Mandrake, DNF/RPM)](#pclinuxos-from-mandrivamandrake-dnfrpm)
- [Ubuntu variants and Ubuntu-based distros (APT/DEB)](#ubuntu-variants-and-ubuntu-based-distros)
  - [Ubuntu Kylin issues](#ubuntu-kylin-issues)
  - [Dependency conflicts in Debian/Ubuntu-based distros](#dependency-conflicts-in-debianubuntu-based-distros)
- [Debian and Debian-based distros (APT/DEB)](#debian-and-debian-based-distros)
- [Arch, Arch-based and related distros (Pacman)](#arch-arch-based-and-related-distros)
- [Independent distros](#independent-distros)
- [Unsupportable distros?](#unsupportable-distros)

◊

# Fedora and Fedora Variants

- [Fedora Asahi Remix](https://asahilinux.org/fedora/) 39-43 (Fedora for Apple Silicon Macs)

    - Reported working by Toshy users in multiple issue threads

- [Fedora](https://fedoraproject.org/) 38-45 (upstream of CentOS Stream and RHEL)

    - Workstation (GNOME) works
    - Wayland+GNOME [**requirements**](https://github.com/RedBearAK/toshy#requirements) handled by Toshy installer
    - KDE Plasma spin works (X11/Xorg or Wayland session)
    - COSMIC desktop environment works
    - Sway spin variant works
    - Hyprland works (tested with JaKooLit Fedora-Hyprland setup script)
    - Cinnamon works (X11/Xorg or Wayland session)
    - Other spins like Budgie, i3 should work as well

- [Nobara](https://nobaraproject.org/) 38-42 (Fedora-based)

    - Tested the usual GNOME desktop variant (X11/Xorg and Wayland)
    - Many Toshy dependencies are pre-installed on Nobara
    - Nobara GNOME pre-installs the `Extension Manager` app. Nice!
    - Enable the AppIndicator extension (pre-installed) for tray icon
    - Wayland+GNOME [**requirements**](https://github.com/RedBearAK/toshy#requirements) handled by Toshy installer

- [Silverblue](https://fedoraproject.org/atomic-desktops/silverblue/) / [Kinoite](https://fedoraproject.org/atomic-desktops/kinoite/) / [Bazzite](https://bazzite.gg/) 38-44 (Fedora-based immutables)

    - Package layering is used during install (can be removed later?)
    - Wayland+GNOME [**requirements**](https://github.com/RedBearAK/toshy#requirements) handled by Toshy installer

- [Ultramarine Linux](https://ultramarine-linux.org/) 38-43 (Fedora-based)

    - Wayland+GNOME [**requirements**](https://github.com/RedBearAK/toshy#requirements) handled by Toshy installer
    - KDE Plasma, Budgie, Xfce ISOs should all work

◊

# Red Hat Enterprise Linux (RHEL), Clones, CentOS Stream

- [AlmaLinux](https://almalinux.org/) 10.0-10.3 (RHEL 10 compatible)

    - Tested on "Workstation" installer choice
    - Wayland appears to be the only session type now
    - Wayland+GNOME [**requirements**](https://github.com/RedBearAK/toshy#requirements) handled by Toshy installer

- [AlmaLinux](https://almalinux.org/) 9.3-9.9 (RHEL 9 compatible)

    - Installed from KDE "live" ISO, updated from 9.2 to 9.3
    - KDE Plasma desktop tested (Wayland session supported)
    - Some non-default (but official) repos like CRB will be enabled

- [AlmaLinux](https://almalinux.org/) 9.2 (RHEL 9 clone)

    - Tested with "Workstation" installer choice, not "Server with GUI"
    - Default GNOME desktop tested (Wayland session requires extension)
    - KDE Plasma desktop tested (Wayland session supported)
    - Some non-default (but official) repos like CRB will be enabled

- [AlmaLinux](https://almalinux.org/) 8.8 (RHEL 8 clone) - Partial support:

    - Tested with "Workstation" installer choice, not "Server with GUI"
    - Default GNOME desktop tested, X11/Xorg session only
    - Wayland+GNOME session NOT supported, because:
        - GNOME is old, no compatible Shell extension available
    - Install AppIndicator extension from the Software app
    - RHEL 8.x and clones probably also work in a similar manner

- [CentOS Stream](https://www.centos.org/) 10 (RHEL 10 upstream, rolling)

    - Problems I encountered in testing CentOS Stream 10: 
    - On a fresh system I had no ability to install a web browser
    - See alternative install method: [One-liner install command](https://github.com/RedBearAK/toshy/wiki/How-to-install-Toshy-with-a-single-command)
    - Another alternative install method:
    - Set up Flathub repo:
    - `flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo`
    - Then install Firefox from Flathub:
    - `flatpak install firefox`
    - Download and install from Toshy zip the usual way
    - Wayland+GNOME [**requirements**](https://github.com/RedBearAK/toshy#requirements) handled by Toshy installer

- [CentOS Stream](https://www.centos.org/) 9 (RHEL 9 upstream, rolling)

    - Same info as the RHEL 9.x clones above
    - Tested with "Workstation" installer choice

> [!IMPORTANT]  
> CentOS Stream 8 is now beyond end of builds (May 31, 2024).  
> Red Hat has disabled the `mirrorlist.centos.org` URL, so in order to install anything, the repo files have to be updated to change the URLs to point to the CentOS Vault. The `./prep_centos_before_setup.sh` shell script will do this automatically on an existing CentOS Stream 8 system, and then will refresh the `yum` and/or `dnf` cache(s). Run the main Toshy setup afterward.  

- CentOS Stream 8 (RHEL 8 upstream) - Partial support:

    - Tested with "Workstation" installer choice (GNOME)
    - Auto-start with systemd user services works (unlike CentOS 7)
    - GNOME X11/Xorg session works, Wayland does not
        - Choose "Standard (X11 display server)" at login
    - For tray icon support:
        - Install AppIndicator extension from GNOME Software app
    - NB: GNOME Wayland session WILL NOT WORK! Because:
        - GNOME shell too old, no compatible extension available

> [!IMPORTANT]  
> CentOS 7 is now beyond end of life (June 30, 2024).  
> Red Hat has disabled the `mirrorlist.centos.org` URL, so in order to install anything, the repo files have to be updated to change the URLs to point to the CentOS Vault. The `./prep_centos_before_setup.sh` shell script will do this automatically on an existing CentOS 7 system, and then will refresh the `yum` and/or `dnf` cache(s). Run the main Toshy setup afterward.  

- CentOS 7 (RHEL 7 clone) - Partial support:

    - You must first install `python3` to run `setup_toshy.py`
    - GUI preferences app will not work (Tk too old for `sv_ttk` theme)
    - `systemd` "user" services are not supported in CentOS/RHEL 7
    - Auto-start at login with systemd services not available
    - Cmd+Space (Alt+F1) shortcut must be assigned to app launcher menu
    - To manually start Toshy config from tray icon menu:
        - "Re/Start Config-Only" option will start Toshy config
        - "Stop Config-Only" option will stop background Toshy config
    - To manually start Toshy config from terminal:
        - Use `toshy-config-start` or `toshy-debug` (verbose output)
        - Use `toshy-config-stop` to stop a background Toshy config

- ~~Eurolinux 9.2 (RHEL 9 clone)~~ - **_DISTRO DISCONTINUED_**

    - ### **_EuroLinux is now DISCONTINUED / DEAD_**
    - Tested with "Server with GUI" installer choice
    - Default GNOME desktop tested (Wayland session requires extension)
    - Some non-default (but official) repos like CRB will be enabled

- [Oreon](https://oreonproject.org/) 10 Core (AlmaLinux 10.x-based)

    - Default desktop is KDE Plasma 6.3+ instead of GNOME

- [Oreon](https://oreonproject.org/) Lime R2 (AlmaLinux 9.x-based)

    - Tested with "Standard" ISO
    - Standard GNOME session - needs `Xremap` shell extension, see [**Requirements**](https://github.com/RedBearAK/toshy#requirements)

- [RHEL](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux) and RHEL clones not listed should be supportable

    - Red Hat Enterprise Linux itself? Seems to work.
    - For others, try one of these:
    - `./setup_toshy.py install --override-distro=almalinux`
    - `./setup_toshy.py install --override-distro=rhel`

- [Rocky Linux](https://rockylinux.org/) 10.0-10.3 (RHEL 10 clone)

    - Tested on system installed from KDE live ISO
    - Wayland appears to be the only session type now
    - Wayland+GNOME [**requirements**](https://github.com/RedBearAK/toshy#requirements) handled by Toshy installer

- [Rocky Linux](https://rockylinux.org/) 9.2-9.9 (RHEL 9 clone)

    - Tested with "Workstation" installer choice, not "Server with GUI"
    - Default GNOME desktop tested (Wayland session requires extension)
    - KDE Plasma desktop tested (Wayland session supported)
    - Xfce live ISO tested also (Xfce is still X11 only)
    - Some non-default (but official) repos like CRB will be enabled

◊

# openSUSE (RPM-based packaging system)

- [openSUSE Leap](https://get.opensuse.org/leap/) 15.5/15.6/16.0/16.1 (SLES-based, fixed release) **_WORKING!_**

    - GNOME desktop works (Wayland+GNOME [**requirements**](https://github.com/RedBearAK/toshy#requirements) handled by Toshy installer)
        - The GNOME extension step needs `unzip`, which a minimal install may lack
        - Toshy installer adds `unzip` with its other packages, so running it a second time gets the extensions
    - KDE desktop works (X11/Xorg or Wayland)
    - Other desktop choices should work, if session is X11/Xorg

- [openSUSE Aeon/Kalpa](https://en.opensuse.org/Portal:Aeon) (OpenSUSE MicroOS-based, rolling release?)

    - Aeon Wayland needs GNOME shell extension (see [**Requirements**](https://github.com/RedBearAK/toshy#requirements))
    - Kalpa (KDE Plasma) fully supported
    - Uses `transactional-update` to install native packages

- [openSUSE Tumbleweed](https://get.opensuse.org/tumbleweed/) (rolling release)

    - GNOME desktop works (Wayland+GNOME [**requirements**](https://github.com/RedBearAK/toshy#requirements) handled by Toshy installer)
    - KDE desktop works (X11/Xorg or Wayland)
    - LXQt Wayland session options are working (`labwc` session recommended)
    - Other desktop choices should work, if session is X11/Xorg

◊

# Mageia (From Mandriva/Mandrake, DNF/RPM)

- [Mageia](https://www.mageia.org) 9, 10

    - Wayland+Plasma 5 (9) and Wayland+Plasma 6 (10) tested
    - Wayland+GNOME [**requirements**](https://github.com/RedBearAK/toshy#requirements) handled by Toshy installer

◊

# OpenMandriva (From Mandriva/Mandrake, DNF/RPM)

- [OpenMandriva](https://www.openmandriva.org/) Lx ROME 2023-2026 (rolling release variant)

    - Wayland+Plasma tested
    - Wayland+GNOME session needs extension (see [**Requirements**](https://github.com/RedBearAK/toshy#requirements))

- [OpenMandriva](https://www.openmandriva.org/) Lx ROCK 5.0/6.0 (fixed release variant)

    - Wayland+Plasma tested
    - Wayland+GNOME session needs extension (see [**Requirements**](https://github.com/RedBearAK/toshy#requirements))

◊

# PCLinuxOS (From Mandriva/Mandrake, DNF/RPM)

- [PCLinuxOS](https://www.pclinuxos.com/) 2026.12 (independent, descended from Mandriva)

    - Supported as of late December 2026 (its own `pclinuxos-based` distro group, on the `dnf` package manager route)
    - Tested with PCLinuxOS 2026.12 Xfce (X11, SysVinit) in a QEMU/KVM virtual machine: `./setup_toshy.py install`, then reboot
    - No `systemd`, so Toshy starts at login through its XDG autostart entry and the `toshy-services-*` commands do not apply
    - Use `toshy-config-start`, `toshy-config-stop` and `toshy-config-restart`, or "Re/Start" and "Stop" for Config-Only in the tray menu
    - App-specific remaps, the tray icon and the preferences app work
    - The stock login screen offers only X11 sessions, so Wayland was not tested
    - The KDE and MATE editions were not tested

- PCLinuxOS in a virtual machine (QEMU/KVM)

    - The installed system does reach a graphical login in QEMU/KVM with the standard VGA or QXL display adapter
    - Two things can go wrong, both on the distro's side:
        - Its installer copies the live session's `/etc/X11/xorg.conf`, so changing the VM's display adapter after installing can leave the boot stuck on the splash screen
        - With the virtio display adapter its fast boot mode starts the login manager before the graphics driver is loaded, so the first boots can show X failing a few times before the login screen appears
    - If the boot stays on the splash screen:
        - At the GRUB menu press `E`, add ` nomodeset 3` to the end of the line that starts with `linux`, and boot with `Ctrl+X`
        - Log in as root at the text prompt
        - `mv /etc/X11/xorg.conf /etc/X11/xorg.conf.old`
        - `reboot`
        - X then configures itself

◊

# Ubuntu variants and Ubuntu-based distros

- [AnduinOS](https://www.anduinos.com/) 1.3 (Ubuntu-based)

    - Desktop is GNOME, with extensions to look like Windows
    - Wayland+GNOME requires extension (see [**Requirements**](https://github.com/RedBearAK/toshy#requirements))

- [Bodhi Linux](https://www.bodhilinux.com/) 7.0 (Ubuntu 22.04 LTS based)

    - Desktop is Enlightenment (they call it "Moksha")
    - If you see errors in log, install package `xapp`

- [elementary OS](https://elementary.io/) 7.0/7.1/8.0/8.1 (Ubuntu-based)

    - For tray indicator icon support, follow instructions here:
    - https://github.com/lenemter/wingpanel-indicator-namarupa
    - Wayland ("Secure") and X11/Xorg ("Classic") sessions supported on 8.x

- [Feren OS](https://ferenos.weebly.com/) 2023.04 (Ubuntu LTS-based)

    - Current base is Ubuntu 20.04 LTS
    - Desktop is KDE Plasma 5.25.x

- [KDE Neon](https://neon.kde.org/) (Ubuntu LTS-based)

    - X11/Xorg or Wayland+Plasma session

- [Linux Lite](https://linuxliteos.com/) 7.2/7.4 (Ubuntu LTS-based)

    - Small dependency glitch. See manual fix in notes [below](#dependency-conflicts-in-debianubuntu-based-distros)
    - Desktop environment is Xfce

- [Linux Mint](https://linuxmint.com/) 21.x/22.x/27 (Ubuntu-based)

    - Cinnamon desktop (X11/Xorg or Wayland)
    - Xfce desktop (X11/Xorg only)
    - MATE desktop (X11/Xorg only)
    - All desktops can be installed on the same Mint system:
    - `sudo apt install mint-meta-mate mint-meta-xfce mint-meta-cinnamon`

- [NebiOS](https://nebios.org/) 10.2 (Ubuntu LTS-based)

    - NebiDE uses Wayfire (wlroots window context provider)

- [Pop!_OS](https://pop.system76.com/) 22.04/24.04 LTS (Ubuntu LTS-based)

    - X11/Xorg or Wayland+GNOME (GNOME requires extension, see [**Requirements**](https://github.com/RedBearAK/toshy#requirements))
    - New Wayland-only COSMIC desktop environment supported

- [Rhino Linux](https://rhinolinux.org/) (Ubuntu rolling release variant)

    - Desktop is Xfce/Unicorn (X11/Xorg)

- [Tuxedo OS](https://tuxedocomputers.com/os) (Ubuntu LTS-based, rolling release)

    - X11/Xorg is the default for Tuxedo installer
    - Wayland available in "Advanced" installer options
    - KDE Plasma desktop is the Tuxedo default/primary

- [Ubuntu](https://ubuntu.com/) official variants tested:

    - [Kubuntu](https://kubuntu.org/) 22.04/23.04/23.10/24.04/25.04/25.10
        - X11/Xorg and Wayland+Plasma sessions supported
    - [Lubuntu](https://lubuntu.me/) 23.04/23.10/24.04/25.04/25.10/26.10
        - X11/Xorg session supported
        - Wayland+LXQt session (Miriway, from 26.10) works with `wlroots` method
    - [Ubuntu](https://ubuntu.com/) 22.04/23.04/23.10/24.04/25.04/25.10/26.04/26.10
        - X11/Xorg or Wayland+GNOME (GNOME [**requirements**](https://github.com/RedBearAK/toshy#requirements) handled by Toshy installer)
    - [Ubuntu Budgie](https://ubuntubudgie.org/) 23.04/24.04/25.04/25.10/26.10
        - X11/Xorg session supported (the only session through 25.10)
        - Wayland+Budgie session (`labwc`, from 26.10) works with `wlroots` method
    - [Ubuntu Unity](https://unity.ubuntuunity.org/) 23.10/24.04/(25.10 ISO was not published)
        - Unity DE currently has only an X11/Xorg session available
    - [Ubuntu Kylin](https://www.ubuntukylin.com/index-en.html) 23.10 - **_NOT WORKING! SEE [NOTE](#ubuntu-kylin-issues) BELOW_**
        - **_PACKAGE CONFLICT IN REPO_**
        - UKUI DE currently has only an X11/Xorg session available
    - [Ubuntu Kylin](https://www.ubuntukylin.com/index-en.html) 24.04/25.04 - **_WORKING, BUT SEE [NOTE](#ubuntu-kylin-issues) BELOW_**
        - UKUI DE currently has only an X11/Xorg session available
    - [Ubuntu MATE](https://ubuntu-mate.org/) 26.10
        - MATE desktop (X11/Xorg only)
    - [Xubuntu](https://xubuntu.org/) 23.04/23.10/24.04/25.04/25.10/26.10
        - Xfce currently has only an X11/Xorg session available
        - Future Wayland+Xfce sessions might work with `wlroots` method

- [Voyager](https://voyagerlive.org/) 25.04 (Ubuntu-based)

    - Distro currently comes with GNOME and Xfce.
    - Wayland+GNOME requires extension (see [**Requirements**](https://github.com/RedBearAK/toshy#requirements))

- [Zorin OS](https://zorin.com/os/) 16.2/16.3 Core/Lite (Ubuntu-based) - **_NOT WORKING ANYMORE!_**

    - **_BROKEN BY REPO PACKAGE CONFLICT/MISCONFIGURATION - see note in section below_**
    - X11/Xorg or Wayland+GNOME (requires extension)
    - NOTE: GNOME Shell on Zorin 16.x is old: 3.38
    - `Xremap` is the only compatible shell extension

- [Zorin OS](https://zorin.com/os/) 17.x/18.0-18.2 Core/Lite (Ubuntu-based) - **_LITE BROKEN, CORE WORKING_**

    - **_LITE BROKEN BY REPO PACKAGE CONFLICT/MISCONFIGURATION - see note in section below_**
    - X11/Xorg or Wayland+GNOME (requires extension)
    - Wayland+GNOME [**requirements**](https://github.com/RedBearAK/toshy#requirements) handled by Toshy installer
    - GNOME Shell is version 43.x, any extension should work now

◊

## Ubuntu Kylin issues

Toshy can finally be installed on Ubuntu Kylin 24.04, unlike the earlier 23.10 release, which had a fatal package version conflict that I couldn't resolve (see further notes about this in the section just below this). But the UKUI desktop environment (at least in the tested 24.04 beta release) seems to have some strange issues with task switching, and with transferring keyboard focus properly after task switching. Since keymaps for an app like Peony (the default UKUI/Kylin file manager) are specific to the app class of `peony-qt`, the correct keymap only activates after clicking on the Peony window, even if it appears to already be the focused app (watch the highlights on the window controls).  

Using Cmd+Tab to switch from another app currently results in the keyboard focus (and the app class) remaining with the previous app. So if the previous app was Mate-terminal, the keyboard shortcuts will respond as if you are still in the Mate-terminal window, until you click on the Peony window. This probably affects other apps after task switching with the keyboard.  

Task switching is also broken with the 24.04 beta UKUI desktop, in the sense that you can't switch beyond the last app with the keyboard. The task switcher dialog doesn't respond to holding the modifier key and hitting Tab multiple times. **_This has nothing to do with Toshy_** (it's broken even before installing Toshy or when Toshy is disabled) and is similar to a longstanding bug in task switching on the Budgie desktop enironment. If you have any idea where to report these issues to the Ubuntu Kylin developers, please do so if you care about getting them fixed.  

◊

## Dependency conflicts in Debian/Ubuntu-based distros

I have recently (starting around mid-2024) started encountering fatal (i.e., unfixable by me) dependency conflicts in repos of these Debian/Ubuntu-based distros: 

- Zorin OS 16.x (Ubuntu-based)
- Zorin OS 17.3 (Ubuntu-based)
- Ubuntu Kylin 23.10 (Ubuntu-based)
- Deepin 25 alpha and preview (Debian-based) [beta and stable release working]
- Linux Lite 7.2/7.4 (Ubuntu LTS-based) [manually fixable, see tip below]

What has been observed has generally been packages (like `libsystemd0`) that have a dependency referenced with an equal sign (`=`) instead of greater than or equal to (`>=`), such that a minor variation of another package (slightly later version or just a distro-specific tag in the package version) would cause the dependency to not be met, so one or more of the necessary Toshy support packages were uninstallable. You will see the problem when attempting to install Toshy.  

As far as I know, there's nothing I can do with broken dependencies between packages in a repo. Trying to force-install packages with APT while ignoring dependency conflicts would just result in a broken mess. These distros need to fix the broken dependencies in their repos. Which they do not appear to be doing on any reasonable timeline.  

Earlier in the Zorin OS 16.x cycle, the Toshy installer worked fine, and Deepin 23 also worked (haven't tested since, it may be broken now). But currently Zorin OS 16.x is broken (while 17.x works) and Deepin 25 (alpha and preview) is broken in a similar way [UPDATE: Deepin 25 beta and the stable release are working]. Ubuntu Kylin, as noted above, was broken in 23.10, but 24.04 works.  

I don't know that there is a central cause for these issues, but I've only ever encountered this kind of problem in recent Debian/Ubuntu-based distros, not on any other distro type supported by the Toshy installer. If you know how and where to notify repo maintainers to get any of this fixed, please do so or let me know the right way/place to notify someone.  

> [!TIP]  
> A problem like this was observed on a clean, updated install of Linux Lite 7.2 (and now in 7.4 as well). However in that case I was able to individually `apt upgrade` the `zenity-common` and `zenity` packages on Linux Lite 7.2 (and 7.4), and then the Toshy setup script was able to operate without errors and complete the install.  

◊

# Debian and Debian-based distros

- [antiX](https://antixlinux.com/) 22.x/23.x/26.x (Debian-based, related to MX Linux)

    - No `systemd`, so no Toshy services, but the config starts at login (antiX 26.1 with `runit` tested)
    - Auto-start is a small marked block the installer adds to `~/.desktop-session/startup`
    - With an older Toshy install, reinstall to get the auto-start
    - Use `toshy-config-start` or `toshy-debug` (verbose output) for manual start.
    - IceWM desktops tested ("rox-icewm" earlier, the default IceWM on 26.1). Others should work too.

- [Debian](https://debian.org/) 12/13 tested and can be made to work:

    - If you gave root a password, your user will NOT be in the `sudo` group!
    - If necessary, add your user to `sudo` group (and reboot!)
        - `su -` (enter root's password)
        - `usermod -aG sudo yourusername`
        - Save a reboot step later by also doing this:
        - `usermod -aG input yourusername`
        - Seriously, reboot now!
    - GNOME desktop works (Wayland+GNOME [**requirements**](https://github.com/RedBearAK/toshy#requirements) handled by Toshy installer)

- [Deepin](https://www.deepin.org/en/) 25 (Debian-based)

    - Final Deepin 25 release is working (July, 2025)
    - New beta ISO is working as of 2025-06-13 (mid-June 2025)
    - **_[NB: Deepin 25 alpha/preview had dependency error in repo - see note in section above]_**

- [Deepin](https://www.deepin.org/en/) 23 (Debian-based)

    - NOTE: Long delay before services start (Zenity/GTK error?)

- [Devuan](https://devuan.org) (Debian-based, no systemd)

    - Untested, but it's just Debian without systemd
    - Init system is not `systemd`, so no services available. Use:
    - `toshy-config-start` or tray indicator item:
    - "Re/Start Config-Only"

- [Kali Linux](https://www.kali.org/) 2023-2025 (Debian-based)

    - Tested with default desktop of Xfce
    - GNOME & KDE Plasma available in Kali installer

- [LMDE](https://linuxmint.com/download_lmde.php) 5-7 (Linux Mint Debian Edition)

    - Default desktop is Cinnamon, Xorg and Wayland sessions supported
    - **Wayland+Cinnamon still very buggy in 2026 (tray app menu problems)**

- [MX Linux](https://mxlinux.org/) 21.x/23.x/25.x (Debian-based, related to antiX)

    - MX 25.3 Xfce tested with the default SysVinit boot and with the `systemd` boot option
    - SysVinit: no Toshy services, but the config starts at login from an autostart entry (after the reboot the installer asks for)
    - Use `toshy-config-start` or `toshy-debug` (verbose output) for manual start.
    - Booting with `systemd` gives the usual Toshy services.

- [PeppermintOS](https://peppermintos.com/) (Debian-based)

    - New release based on Debian 12 tested
    - Desktop is Xfce4 v4.18

- [Q4OS](https://q4os.org/) 5.2-5.7 (Debian-based)

    - Trinity desktop ISO tested.
    - KDE Plasma (5.27) ISO should also work.

- [Window Maker Live](https://wmlive.sourceforge.net/) 0.96 (Debian-based)

    - Tray icon may not auto-load at login. Gdk error?
    - Tray icon can be reloaded from the application finder. 

◊

# Arch, Arch-based and related distros

- [Arch Linux](https://archlinux.org/) in general? (maybe, needs more testing)

    - Installer will try to work on any distro that identifies as `arch`

- ~~[ArcoLinux](https://arcolinux.com/) (Arch-based)~~ - **_DISTRO DISCONTINUED_**

    - ### **ArcoLinux has officially been [discontinued](https://www.arcolinux.info/a-farewell-to-the-arcolinux-university/)**
    - ArcoLinuxL ISO (full installer) tested
    - Multiple desktops tested (GNOME, KDE, others)
    - X11/Xorg and Wayland (all working Wayland environments)
    - `plasma-wayland-session` can be installed
    - See FAQ Re: Application Menu shortcut fix

- [Artix Linux](https://artixlinux.org) (Arch-based, no systemd)

    - Untested, but it's just Arch without systemd. Should work.
    - Init system is not `systemd`, so no services available. Use:
    - `toshy-config-start` or tray indicator item:
    - "Re/Start Config-Only"

- [CachyOS](https://cachyos.org/) (Arch-based)

    - All the usual DEs should work, just like other Arches
    - Tested with MATE
    - Wayland+GNOME [**requirements**](https://github.com/RedBearAK/toshy#requirements) handled by Toshy installer

- [EndeavourOS](https://endeavouros.com/) (Arch-based)

    - Most desktop environments should work in X11/Xorg
    - Wayland+GNOME [**requirements**](https://github.com/RedBearAK/toshy#requirements) handled by Toshy installer
    - KDE (Plasma) desktop works in X11/Xorg and Wayland
    - `plasma-wayland-session` can be installed

- [Garuda Linux](https://garudalinux.org/) (Arch-based)

    - KDE Dr460nized works
    - KDE Lite also works
    - Wayland+GNOME needs shell extension (see [**Requirements**](https://github.com/RedBearAK/toshy#requirements))
    - Xfce, Cinnamon, i3wm, Qtile should work (not tested)
    - Sway should work (not tested)
    - Hyprland works

- [Manjaro](https://manjaro.org/) (Arch-based)

    - GNOME desktop variant tested
    - Xfce desktop variant tested
    - KDE Plasma desktop variant tested
    - `plasma-wayland-session` can be installed
    - See FAQ Re: Application Menu shortcut fix

- [Omarchy](https://omarchy.org/) (Arch-based, Hyprland)

    - Omarchy 4.6 tested (Hyprland, Wayland)
    - Identifies as `omarchy`, recognized by the installer since late December 2026
    - Older Toshy versions need `--override-distro=arch`
    - Some Omarchy shortcuts on Super move to the physical Ctrl key in GUI apps

◊

# Independent distros

- [AerynOS](https://aerynos.com/) alpha (moss, rolling release)

    - Formerly named Serpent OS, still in development
    - Offers COSMIC, KDE Plasma, GNOME, sway, etc.
    - Support enabled by GitHub user @armerpunkt in PR [771](https://github.com/RedBearAK/Toshy/pull/771)

- [Alpine Linux](https://alpinelinux.org) Extended ISO (apk, rolling release)

    - Tested with XFCE desktop installed via Alpine Extended ISO
    - For smoother bootstrap do `apk add bash curl` first (optional)
    - Init system is `openrc`, so no services available. Use:
    - `toshy-config-start` or tray indicator item:
    - "Re/Start Config-Only"

- [ALT Linux](https://getalt.org/en/) 11.0 Workstation (apt-get)

    - **MUST** install `python3-modules-sqlite3` for setup script to work:
    - `sudo apt-get install python3-modules-sqlite3`
    - Default desktop environment is GNOME at this time
    - Wayland+GNOME needs shell extension (see [**Requirements**](https://github.com/RedBearAK/toshy#requirements))

- [Chimera](https://chimera-linux.org/) (apk, rolling release)

    - To use single-command install on a fresh Chimera base:
    - `doas apk add curl wget unzip`
    - Init system is `dinit`, so no services available. Use:
    - `toshy-config-start` or tray indicator item:
    - "Re/Start Config-Only"
    - Old GUI Preferences app **_will not work_** (Python Tkinter pkg missing)
    - New GUI Preferences app ported to GTK-4 and works on Chimera

- [Gentoo](https://gentoo.org) (emerge, rolling release)

    - Tested on minimal Gentoo with systemd, Xfce, X11/Xorg
    - Calculate Linux and Redcore Linux may work, but UNTESTED 

- [NixOS](https://nixos.org/) nixos-unstable (nix, declarative)

    - See files in the `nix` subfolder for install instructions
    - Install verified on NixOS Unstable ISO with KDE Plasma 6
    - All supported X11/Xorg and Wayland environments should work

- [Solus](https://getsol.us/) 4.4-4.8 (eopkg)

    - Budgie ISO tested, GNOME and MATE should work without issue
    - KDE Plasma Wayland working

- [Void Linux](https://voidlinux.org/) (xbps, rolling release) - PARTIAL SUPPORT

    - Void doesn't use `systemd`, no Runit service scripts provided

    - Options to start the manual keymapper config script:
        - Tray icon menu: `Re/Start Config-Only`
        - Terminal command: `nohup toshy-config-start &`
        - Runit service script to run terminal command
        - Put a desktop entry file in `~/.config/autostart`

◊

# Unsupportable distros?

Some Linux distros will probably never work with Toshy in its current form, or will be very difficult to support due to circumstances like certain dependencies being completely unavailable, or requiring everything to run from a container, or other reasons. Oh, and Toshy is really only focused on "desktop" distros, it's not really intended to be run on something like a headless "server" with no graphical environment involved. All of the environment detection and app-specific keymapping is sort of pointless if there's no window context to be found because you're just in a TTY.  

Here's a list of some distros that have given me particular difficulties.  

- KaOS Linux (Arch-related)

    - Their repos are limited to a narrow set of packages. As of December 2026 they do carry GTK3 and GTK4, but nothing provides an AppIndicator library (needed for the tray icon), `libadwaita` (needed for the preferences app), `zenity` or `evtest`, and their Python is built without Tk. KaOS has also moved its default desktop from Plasma to Niri, and its init system from systemd to dinit.


§
