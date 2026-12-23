This page is for anyone who installed PCLinuxOS in a virtual machine (QEMU/KVM, libvirt/virt-manager, GNOME Boxes) and never got to a graphical login, or who wants to avoid that. It comes from tests with PCLinuxOS 2026.12 Xfce (kernel 6.18) under QEMU/KVM in late December 2026. Most of it is about the VM's display adapter.  

Before those tests, I had not been able to get an installed PCLinuxOS to a graphical login in a libvirt VM at all, and had listed the distro as untestable. I don't know which display adapter and firmware that VM had, so I can't say which of the problems below it was.  

Toshy itself is supported on PCLinuxOS since late December 2026. See the PCLinuxOS entry on the [Supported Linux distros](https://github.com/RedBearAK/Toshy/wiki/Supported-Linux-distros) page.  

◊

## What you see

The VM boots, the PCLinuxOS splash screen says "Booting the system...", and it stays there. No login screen appears. Switching to a text console with `Ctrl+Alt+F2` may show nothing either.  

Or, with the virtio display adapter: the login screen does appear, but only after a noticeably long wait, on the first boots after installing or after a kernel update.  

## The short answer

Use the standard VGA adapter or QXL, and keep the adapter the system was installed with.  

- In virt-manager, the Video model is "VGA" or "QXL".
- In plain QEMU, `-device VGA` or `-device qxl-vga`.

Installing and running with either of those worked, with BIOS (SeaBIOS) firmware. A system installed under the Cirrus adapter also boots fine as long as it keeps the Cirrus adapter.  

Two things cause trouble:  

1. Changing the display adapter after installing. The installed system keeps an X configuration made for the adapter that was present during the install, and X can't start with a different one. See the recovery steps below.
2. The virtio display adapter ("Virtio" in virt-manager, `-device virtio-vga` in QEMU). It works, but on the first boots with each kernel X tries to start before the graphics driver is loaded. See the virtio section below for two ways to stop that.

## Recovering a system that is stuck on the splash screen

This is for a system that hangs at "Booting the system..." after its display adapter was changed. It removes the X configuration file that was made for the old adapter, so X sets itself up for the current one.  

1. Start the VM. At the GRUB menu, press `Up` to stop the countdown.
2. Press `E` to edit the first entry.
3. Go to the end of the line that starts with `linux` (it ends with `vga=788`), and add a space and `nomodeset 3`, so the line ends with `vga=788 nomodeset 3`.
4. Press `Ctrl+X` to boot. This boots once to a text login prompt, without X. The change to the GRUB entry is not saved.
5. Log in as `root` and run:

```
mv /etc/X11/xorg.conf /etc/X11/xorg.conf.old
```

```
reboot
```

After that, the login screen came back on every normal boot I tried (at least three).  

If you'd rather skip the GRUB edit, this also worked: on the stuck splash screen, press `Ctrl+Alt+F2`, and even though the screen shows nothing, type `root`, `Enter`, the root password, `Enter`, and then the same two commands, each followed by `Enter`.  

The old file stays as `/etc/X11/xorg.conf.old` in case you want to look at it.  

## Virtio display adapter: the login screen comes late on the first boots

Two changes each fixed this in five boots out of five. Use one of them.  

### Load the graphics driver early (simplest)

In a root terminal (`su -` first, if needed):  

```
echo virtio_gpu > /etc/modprobe.preload.d/30-virtio-gpu
```

This puts `virtio_gpu` on a line of its own in a file in `/etc/modprobe.preload.d/`, so the driver is loaded early in the boot. In the tests the driver was then ready less than 2 seconds into every boot, and X started on the first try.  

### Or make the display manager wait for the driver

This is an edit to a system script, `/etc/rc.d/init.d/dm`, for those comfortable with that. An update to the package that owns the script may put the original back.  

In that file, find this line:  

```
	/etc/X11/prefdm &
```

and replace it with this one, which waits up to 30 seconds for the graphics device `/dev/dri/card0` to exist before it starts the display manager:  

```
	( i=0; while [ $i -lt 300 ] && [ ! -e /dev/dri/card0 ]; do sleep 0.1; i=$((i + 1)); done; exec /etc/X11/prefdm ) &
```

The tests ran the same loop from a small helper script called on that line, not written inline as here. The wait ended about 12 to 13 seconds into each boot, and X then started on the first try. So this removes the X failures, but the login screen still comes that late on a fast boot. Use it only with the virtio adapter: with an adapter that never creates `/dev/dri/card0`, it would only add the 30 seconds.  

### UEFI with virtio

With the virtio adapter and UEFI firmware, one install showed the first X server crashing at the first login, and the display manager restarting it (`gdm_slave_xioerror_handler: Fatal X error - Restarting :0`). This was seen on one boot only.  

◊

## Why it happens (for those who want the detail)

### The copied X configuration

The PCLinuxOS installer copies the running live system to the disk. That includes `/etc/X11/xorg.conf`, which the live session's hardware tool (XFdrake) wrote for the display adapter present at that boot. Under the standard VGA adapter, for example, the file says `Driver "vesa"` with a fixed `Modes "1280x800"`.  

When that installed system is booted with a different adapter (tested: installed under standard VGA, then booted with Cirrus), X uses the copied file and fails every time:  

```
(EE) VESA(0): No matching modes
(EE) Screen(s) found, but none have a usable configuration.
(EE) no screens found
```

The login manager (GDM 2.20) gives up after a few tries and logs:  

```
WARNING: Failed to start X server several times in a short time period; disabling display :0
```

and the screen stays on the splash. Without `/etc/X11/xorg.conf`, X works out the configuration for the adapter it finds, which is why removing the file fixes it.  

### The virtio adapter and the fast boot mode

PCLinuxOS has a fast boot mode called speedboot (set in `/etc/sysconfig/speedboot`, handled in `/etc/rc.d/rc.sysinit`, with its state per kernel version in `/var/lib/speedboot/status`). In a fast boot, `rc.sysinit` sets up only some devices before it starts the display manager, about 2 seconds in: USB controllers, disks, input devices and PCI display devices. The rest are left for a full device scan that runs later, after waiting up to 10 seconds for X.  

The `virtio_gpu` driver is not found through the PCI display device. It belongs to a device on the virtio bus, and the early setup has no step for that bus. So the driver is loaded only by the later full scan, 12 to 15 seconds into the boot. Until then X has nothing to drive: it failed three times (`AddScreen/ScreenInit failed for driver 0`), and GDM logged the same "disabling display :0" warning as above. `rc.sysinit` then stops the display manager, records the failure, and the normal start of runlevel 5 brings the display manager up again, so the login screen did appear, about 15 to 18 seconds into the boot. With the standard VGA adapter the `bochs` driver is found through the PCI device and is loaded early, which is why that adapter has no such trouble.  

After two fast boots that fail this way, speedboot turns itself off for that kernel version, and later boots are standard boots, where all devices are scanned before the display manager starts. That matches the tests: on one installed system, the first two boots had the late driver and the X failures, and the next three had the driver ready about 2 seconds in and no failures. So the problem shows on the first two boots after installing, goes away, and comes back for two boots after each kernel update. (The status file is not a reliable sign of which kind of boot it was: it can read `STANDARD BOOT` after a fast boot.)  

Loading the driver early removes the cause, since the modules listed in `/etc/modprobe.preload.d/` are loaded before the display manager starts.  

### `vga=788` and the Cirrus adapter

The installed system's kernel command line carries `vga=788`. With the Cirrus adapter, this keeps the newer `cirrus-qemu` kernel driver from loading (`probe with driver cirrus-qemu failed with error -16`), and X falls back to its older `cirrus` driver, which works.  

◊

## What was tested

PCLinuxOS 2026.12 Xfce, kernel 6.18, installed with the installer's defaults in plain QEMU/KVM VMs (q35 machine type), with the standard VGA, QXL, virtio and Cirrus display adapters. All installs used BIOS (SeaBIOS) firmware except one virtio install with UEFI (OVMF). Each result above was checked from the X and GDM logs and screenshots of the VM's screen, over at least five boots for each virtio fix.  
