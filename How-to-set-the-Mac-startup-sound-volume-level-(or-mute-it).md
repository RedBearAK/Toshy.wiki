
The Toshy project now includes a script that can be used to mute, unmute, reset, or set the volume level of the startup sound (aka the "boot chime") on an Apple computer, entirely from Linux. No install of macOS is needed on the Mac. The script has been tested on a few different Mac models so far (see section below). It should be usable on most any Mac using EFI where someone is running Linux (M-series unconfirmed), and can be used completely independently of Toshy. Like the `toshy-fnmode` script for keyboards that use the `hid_apple` driver. See below for a direct link to the script. 

## Requirements

The script requires the `efivar` command to be present. On Tumbleweed and Fedora I've had to install the `efivar` package to get this command. I'm looking into whether any distro will have the `efivar` command available by default, and whether the package will always be available and named `efivar` on all supported distro types. I might add the package to the Toshy dependencies, for convenience. 

## Discovering how the EFI variable works

In a [gist](https://gist.github.com/0xbb/ae298e2798e1c06d0753) on another repo, Mac owners using Linux have been sharing how to tweak an EFI variable to turn off the boot chime (aka, the startup sound) of a Mac from within Linux. The consensus lately has been that storing this value in a specific EFI variable is the central key to muting the startup sound (along with other steps like making the EFI variable mutable): 

```
printf "\x07\x00\x00\x00\x80" > "/sys/firmware/efi/efivars/SystemAudioVolume-7c436110-ab2a-4bbb-a880-fe41995c9f82"
```

I've always wanted to actually be able to change the volume of the startup sound from Linux, rather than trying to completely mute it. The default volume is always too loud after resetting the PRAM/NVRAM. The only way I could ever find to change the volume was A) booting into an installation of macOS on the machine, B) changing the system volume, and then C) doing a normal shut down sequence. This apparently would save the system volume level into the NVRAM, and thus reduce the startup sound volume. Until, unfortunately, the next time you had to reset the PRAM/NVRAM. I never found any information on how to manipulate the volume level from Linux. 

Fortunately, the `\x80` hex value (decimal 128) being used for muting the boot chime in the example above allowed me (well, Claude the LLM) to theorize that the final byte being stored in the EFI variable was using a "bit-packing" approach, to compactly store two different things; the on/off state of the boot chime, and the volume level at which the boot chime should be played. The MSB (Most Significant Bit) of the last byte in the variable value will disable/mute the startup sound or enable it regardless of the state of the remaining bits, while the remaining seven bits can be used to store the volume level, in the range of 0-127, like this: 

```
00000000 to 01111111   (if boot chime is not unmuted)
10000000 to 11111111   (if boot chime is muted/disabled)
```

Claude stated that this is a common pattern used for storing information about something like audio volume levels and mute status. That makes sense to me, but I don't know for sure how true it is. 

So, in this case any value greater than 127 seems to cause the startup sound to be muted/off, simply because the most significant bit will be a "1" until the byte value goes below 128. A value of exactly 128 will simply mute the boot chime while the rest of the bits will be zeros, but anything over 128 will include a non-zero volume level encoded in the less significant bits of the byte value. Thus the volume can be saved when muting via the script, by adding 128 to a sub-128 value, and restored when "unmuting" via the script by subtracting the 128 from any existing value over 128. If the value is 128, the "unmute" command will default to setting the volume level to 50% (64). 

In my experiments on the first couple of Macs (`iMac12,2` and `MacBookPro5,5`), volume level values below 64 got very quiet, very quickly. Unless you have a very quiet space, you may not even hear the boot chime at a value of 32. A value of 64 is supposedly 50% volume, and going down to 56 was already pretty quiet. Even at 50% it's much quieter than the standard 100% boot chime volume. 

On a `MacBookPro4,1`, the boot chime was moderately loud even at a value of 32, and 127 was not perceptually much louder than 64. So the desired loudness will probably vary depending on the model and how the hardware interprets the volume level value you choose. 

The default volume level seems to be the maximum value (127) after resetting the PRAM/NVRAM. This is why everyone always wants to mute the boot chime, I'm sure. But now, we can just make it quieter! From within Linux! I looked for years for a method to do this, but never found a reference to how it might be done. 

## Is the script safe?

I actually have no idea if a Mac could ever be damaged by writing something incorrect to the NVRAM somehow. I'm just building on an existing technique that has been used successfully by many Mac owners to disable/mute the boot chime, and modifying part of that value without changing the length or any other part of the data being written to the EFI variable. The script doesn't touch or create any other EFI variable. I have observed no ill effects in testing, including from deleting the affected EFI key with the "reset" command, which I assume is similar to what happens when you do a PRAM/NVRAM reset. That's all I can say for sure. I can make no guarantees since I'm not an expert on UEFI or Apple firmware. If you run into a problem, please submit an issue about it ASAP, at the issues link below. 

## How many Mac models will the script work on? 

No idea. It's worked perfectly on a few older Intel models so far. I kind of expect it to work on most Macs that can run Linux, especially models from the whole Intel era (2005-ish to 2021-ish). If you have the time and inclination, please report Mac models it works or doesn't work on, at the issues link below. So I can update this Wiki page. 

I don't know yet if this would do anything at all on the M-series Apple Silicon Macs. If the LLM is correct on the firmware architecture of A-Si Macs being more like an iOS device, it seems unlikely that the script (or the `efivar` command) will work on such models. 

Since this is dealing with an EFI variable, I assume the technique may be irrelevant for any Mac from before the Intel/UEFI era, but I could be wrong. 

## Tested Mac models

- `iMac12,2` (2011, 24-inch, openSUSE Tumbleweed)
- `MacBookPro5,5` (2009, 13-inch, Fedora 41)
- `MacBookPro4,1` (2008, 15-inch, Fedora 40 & 42)

## Script options

The script can do a number of different things. Muting (and automatically storing/retaining any existing volume level in the EFI variable), unmuting (and restoring any existing volume level in the EFI variable), resetting (deleting) the EFI variable (similar to resetting PRAM/NVRAM), and of course setting the volume level using decimal, hex or binary strings/values. The EFI variable will be created if necessary, and a default volume level of 64 will be used when necessary, such as when using "unmute" with no EFI variable or existing volume level value in the lower bits. 

### Usage: 

```
[-d|-b|-x] <volume>
mute
unmute
reset
info
```

To download the script by itself without getting the whole Toshy project zip or installing Toshy, just go here and use the "Download Raw File" button next to where it says "Raw": 

https://github.com/RedBearAK/toshy/blob/main/scripts/set-mac-startup-sound-volume.sh

Then you can set the file to executable and run it with root privileges: 

```
chmod +x ./set-mac-startup-sound-volume.sh
sudo ./set-mac-startup-sound-volume.sh
```

If you install Toshy the script will be available on your system here: 

```
~/.config/toshy/scripts/set-mac-startup-sound-volume.sh
```

The script must be run as root to have access to the EFI variable and be able to change the mutability. It will remind you if you forget. 

Submit any issues with the script here: 

https://github.com/RedBearAK/toshy/issues/
