
The Toshy project now includes a script that can be used to easily mute, unmute, reset, or set a specific volume level for the startup sound (aka the "boot chime") on an Apple computer, entirely from Linux. No install of macOS is needed on the Mac **_even for modifying the volume of the boot chime_**, which has previously required booting some version of macOS, changing the volume, and then shutting down the Mac. 

The script has been tested on a few different Mac models so far (see the [Tested Mac Models](#tested-mac-models) section below). It should be usable on most any Mac using EFI that can run Linux (probably just Intel Macs, not Apple Silicon, and probably not any pre-Intel models).

The script can be downloaded and used completely independently of the rest of Toshy, similar to the `toshy-fnmode` script that allows permanently or temporarily flipping the F-keys state on keyboards that use the `hid_apple` driver. See below for a direct link to the startup sound volume setting script, if you're not interested in the rest of what Toshy does (the complex keymapper config that enables Mac-like keyboard shortcuts in many Linux applications and desktop environments). 

Running the script with a specific volume level argument (a number in decimal, hex or binary), or the "mute" command argument, from some system-level script that runs at startup with elevated privileges, would maintain the volume level (or muting) at all times. Except, of course, for the first boot right after resetting the PRAM/NVRAM with the `Opt+Cmd+P+R` startup combo. A new script placed in `/etc/profile.d/` to run the volume setting script will usually do the trick on modern Linux distros. A startup cron job or a systemd service unit could do it as well. It just has to run with superuser privileges to be able to read and edit the EFI variable. 

## Requirements

The script requires the `efivar` command to be present, to read and interact with the EFI variables. On Tumbleweed and Fedora I found the command was missing, and had to install the `efivar` package. Seems likely most distros won't have the command installed by default. I might add the requisite package to the Toshy dependencies, for the convenience of Toshy users who are using Macs. 

## How to get the script

To download the script by itself without getting the whole Toshy project zip file or installing Toshy, just go to the link below and use the "Download Raw File" button (it's just a download icon symbol) next to where it says "Raw": 

https://github.com/RedBearAK/toshy/blob/main/scripts/set-mac-startup-sound-volume.sh

Then you can set the file to be executable, and run it with superuser privileges: 

```
chmod +x ./set-mac-startup-sound-volume.sh
sudo ./set-mac-startup-sound-volume.sh
```

If you install Toshy to get the whole Mac-like keyboard shortcuts keymapper configuration (which works on Macs or PCs, and Apple or Windows keyboard types, BTW), the script will be available on your system here: 

```
~/.config/toshy/scripts/set-mac-startup-sound-volume.sh
```

The script must be run as root to have access to the EFI variable and be able to remove and restore the mutability. It will remind you if you forget. 

## Script options

The script can do a number of different things. Muting (and automatically storing/retaining any existing volume level in the EFI variable), unmuting (and restoring any existing volume level in the EFI variable), resetting (deleting) the EFI variable (similar to resetting PRAM/NVRAM), and of course setting the volume level explicitly using decimal, hex or binary strings/values. The EFI variable will be created if necessary, and a default volume level of 64 (50%) will be used when necessary, such as when using "unmute" with no EFI variable or existing volume level value in the lower bits. 

### Usage: 

```
[-d|-b|-x] <volume>
mute
unmute
reset
info
```

## Picking the right volume level

In my experiments on the first couple of Macs I tried (an `iMac12,2` and a `MacBookPro5,5`), volume level values below 64 got very quiet, very quickly. Unless you have a very quiet space, you may not even hear the boot chime at a value of 32 on some Macs. A value of 64 is supposedly 50% volume, and going down to 56 was already pretty quiet on those two models. Even at 50% it's much quieter than the standard 100% boot chime volume. 

On the other hand, on a `MacBookPro4,1`, the boot chime was still moderately loud even at a value of 32, and 127 (the maximum unmuted value) was not perceptually much louder than 64. So the desired loudness will probably vary depending on the model and how the audio hardware reproduces the volume level value you choose. 

The default volume level seems to be the maximum value (127) after resetting the PRAM/NVRAM. This is why everyone always wants to mute the boot chime, I'm sure. But now, we can just make it quieter! From within Linux! I looked for years for a method to do this, but never found a reference to how it might be done. Thank goodness for our new AI overlords.  (But see note at the end of this Wiki article, because apparently someone did figure most of this out about 3 years before me, two years or so after I had previously given up searching for a solution.)

## Is the script safe?

Short answer: I have no evidence to the contrary. 

I actually have no idea if a Mac could ever be damaged by writing something incorrect to the NVRAM somehow. I'm just building carefully on an existing technique that has been used successfully (and apparently safely) by many Mac owners to disable/mute the boot chime, and modifying part of that value without changing the length or any other part of the data being written to the relevant EFI variable. The script doesn't touch, delete, or create any other EFI variable. I have observed no ill effects in testing, including from deleting the affected EFI key with the "reset" command, which I assume is similar to what happens when you do a PRAM/NVRAM reset. That's all I can say for sure. I can make no guarantees since I'm not an expert on UEFI or Apple firmware. If you run into a problem, please submit an issue about it ASAP, at the issues link above. 

## Problems, reports, or questions?

Submit any problems, questions or status reports involving the script here in Toshy's issues: 

https://github.com/RedBearAK/toshy/issues/

## Discovering how the EFI variable works

In a [gist](https://gist.github.com/0xbb/ae298e2798e1c06d0753) on another repo, Mac owners using Linux have been sharing how to tweak an EFI variable to turn off the boot chime (aka, the startup sound) of a Mac from within Linux. The consensus lately has been that storing a certain value in a specific EFI variable is the central key to muting the startup sound (along with other steps like making the EFI variable mutable with `chattr`). Like so: 

```
printf "\x07\x00\x00\x00\x80" > "/sys/firmware/efi/efivars/SystemAudioVolume-7c436110-ab2a-4bbb-a880-fe41995c9f82"
```

So the string/value in question being stored in the EFI variable is: 

```
\x07\x00\x00\x00\x80
```

I've always wanted to just be able to change the volume of the startup sound from Linux, rather than trying to completely mute it. But the only way I could ever find to change the volume of the boot chime was A) booting into an installation of some version of macOS on the machine, B) changing the system volume, and then C) doing a normal shut down sequence. This apparently would save the system volume level into the NVRAM, and thus control the startup sound volume. Until, unfortunately, the next time you had to reset the PRAM/NVRAM, which would make it super loud again. I never found any information on how to manipulate the volume level of the startup sound using only Linux. 

Fortunately, the `\x80` hex value (decimal 128) currently being used for muting the boot chime allowed me (well, Claude the LLM) to theorize that the final byte being stored in the EFI variable was using a "bit-packing" approach. This allows it to compactly store two different things; the on/off state of the boot chime, and the volume level at which the boot chime should be played (if not muted). The MSB (Most Significant Bit) of the last byte in the variable value will disable/mute the startup sound or enable it regardless of the state of the remaining bits, while the remaining seven bits can be used to store the volume level, in the range of 0-127, like this: 

```
00000000 to 01111111 = 0-127       (boot chime is unmuted)
10000000 to 11111111 = 0-127 + 128 (boot chime is muted, unmuted volume level stored)
```

Claude stated that this is a common pattern used for storing information about something like audio volume levels and mute status. That makes sense to me logically, but I don't know for sure how true it is. What matters is that the theory produced the results I was looking for, and doesn't seem to break anything. 

So, in this case any value greater than 127 seems to cause the startup sound to be muted/disabled/off, simply because the most significant bit will be a "1" until the byte value goes below 128. A value of exactly 128 will simply mute the boot chime while the rest of the bits will be zeros, but anything over 128 will include a non-zero volume level encoded in the less significant bits of the byte value. Thus the volume level can be saved when muting via the script, by adding 128 to a sub-128 value, and the volume level can be restored when "unmuting" via the script, by subtracting 128 from any existing value over 128. If the value is exactly 128, the "unmute" command will default to resetting the volume level to 50% (64) instead of "restoring" the volume level to zero, which would be potentially confusing. 

## What does the rest of the string mean?

The LLM has some theories about that: 

```
In UEFI, variable attributes are typically:

0x01 = EFI_VARIABLE_NON_VOLATILE (survives reboot)
0x02 = EFI_VARIABLE_BOOTSERVICE_ACCESS (accessible during boot)
0x04 = EFI_VARIABLE_RUNTIME_ACCESS (accessible at runtime)

So 0x07 = 0x01 | 0x02 | 0x04, meaning this variable is:

Non-volatile (persists across reboots)
Accessible during boot services
Accessible at runtime

\x07\x00\x00\x00  - Attributes (32-bit little-endian)
\x80              - Volume data (single byte)
```

I don't know how accurate any of this is. But the supposition here is that the first four bytes are just a standard 32-bit UEFI header portion of the string, and nothing but the `\x07` part is necessary to accomplish what we're trying to do, with the `\x00\x00\x00` just being the rest of the 32 bits. And the "little-endian" explains why the four bytes of the 32-bit value seem to be strangely arranged "backwards", with the `\x07` byte being first, even though it is the least-significant byte out of the four bytes. 

If you have more information or understanding of this subject, let me know. 

## How many Mac models will the script work on? 

No idea. It's worked perfectly on a few older Intel models so far (see the [Tested Mac Models](#tested-mac-models) section below). Given the initial results, I kind of expect it to work on most Macs that can run Linux, especially models from the whole Intel era (2005-ish to 2021-ish) that use UEFI. If you have the time and inclination, please report any Mac models it works or doesn't work on, at the issues link above. So I can update this Wiki page. 

I don't know yet if this would work on the post-Intel M-series Apple Silicon Macs. If the LLM is correct in suggesting the firmware architecture of A-Si Macs are more like iOS devices and use some variant of iBoot instead of UEFI, it seems unlikely that the script (or the `efivar` command) will do anything at all on such models. I've placed an additional check for the CPU architecture in the script, which will show an alert if the script is run on a non-Intel Apple system. 

Since this is dealing with an EFI variable, I assume the technique may be irrelevant for any Mac from before the Intel/UEFI era, but I could be wrong. 

## Tested Mac models

The startup sound volume level script has been successfully tested on the Mac models in the table below, for its ability to show the EFI variable info, mute, unmute (restoring an encoded volume level), and manually set a specific volume level. No problems were encountered on any of the tested models.   

| . . . . Model ID . . . . | . . Year . . | . . . Size . . . | . . . . .  Linux Distro . . . . .  |
|--------------------------|:------------:|:----------------:|------------------------------------|
| **iMac12,2**             | 2011         | 24-inch          | openSUSE Tumbleweed                |
| **MacBookPro5,5**        | 2009         | 13-inch          | Fedora 41                          |
| **MacBookPro4,1**        | 2008         | 15-inch          | Fedora 40 & 42                     |
| **MacBook3,1**           | 2007         | 13-inch          | Fedora 40 & 42                     |

## Someone else figured this out before you did!

True. I just searched the web again for the first time in probably 4 or 5 years after doing all this, and it turns out someone figured out the critical parts of how to set the volume level and published it in an article on Medium in April of 2022. A good three years before I put all this together. 

https://medium.com/@azureosk/removing-or-changing-the-volume-of-the-mac-startup-chime-in-linux-a0eaa96f8e49

But, I can still say that I didn't know about that beforehand, and I've created a user-friendly script that lets you control the startup sound volume a lot more easily than pasting a bunch of complicated commands from a web article every time you want to mess with the startup sound settings. 
