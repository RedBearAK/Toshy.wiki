The Toshy project now contains a script that can be used to mute, unmute, reset, or set the volume level of the startup sound (aka the "boot chime") on an Apple computer, entirely from Linux. No install of macOS is needed on the system. The script has been tested on an iMac12,2 and a MacBookPro5,5 (so far). 

This requires the `efivar` command to be present. On Tumbleweed and Fedora I've had to install the `efivar` package to get this command. 

## Discovering how the EFI variable works

In a [gist](https://gist.github.com/0xbb/ae298e2798e1c06d0753) on another repo, Mac owners using Linux have been sharing how to tweak an EFI variable to turn off the boot chime (aka, the startup sound) of a Mac from within Linux. The consensus lately has been that this is the central key to muting the startup sound (along with making the EFI variable mutable): 

```
 printf "\x07\x00\x00\x00\x80" > "/sys/firmware/efi/efivars/SystemAudioVolume-7c436110-ab2a-4bbb-a880-fe41995c9f82"
```

I've always wanted to actually be able to change the volume of the startup sound from Linux, rather than trying to completely mute it. The default volume is always too loud after resetting the PRAM/NVRAM, and the only way I could ever find to change the volume was A) booting into an installation of macOS on the machine, B) changing the system volume, and then C) doing a normal shut down sequence. This apparently would save the system volume level into the NVRAM, and thus reduce the startup sound volume. Until, unfortunately, the next time you had to reset the PRAM/NVRAM. I never found any information on how to manipulate the volume level from Linux. 

Fortunately, the `\x80` value being used for muting the boot chime in the example above allowed me (well, Claude the LLM) to theorize that the final byte being stored in the EFI variable was using a "bit-packing" approach to compactly store two different things: The on/off state of the boot chime, and the volume level at which the boot chime should be played. The MSB (Most Significant Bit) of the last byte in the variable value will disable/mute the startup sound or enable it, while the remaining seven bits can be used to store the volume level, in the range of 0-127, like this: 

```
00000000 to 01111111 if unmuted, or 10000000 to 11111111 if muted
```

Any value greater than 127 will cause the startup sound to be muted/off, simply because the most significant bit will be a "1" until the byte value goes below 128. A value of exactly 128 will simply mute the boot chime while the rest of the bits will be zeros, but anything over 128 will include a non-zero volume level encoded in the less significant bits of the byte value. Thus the volume can be saved when muting via the script, by adding 128 to a sub-128 value, and restored when "unmuting" via the script by subtracting the 128 from any existing value over 128. 

In my experiments, volume level values below 64 get very quiet, very quickly. Unless you have a very quiet space, you may not even hear the boot chime at a value of 32. A value of 64 is supposedly 50% volume, and going down to 56 was already pretty quiet. Even at 50% it's much quieter than the standard 100% boot chime volume. The default volume level seems to be the maximum value (127) after resetting the PRAM/NVRAM. This is why everyone always wants to mute the boot chime, I'm sure. But now, we can just make it quieter! From within Linux! I looked for years for a method to do this, but never found a reference to how it might be done. 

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
