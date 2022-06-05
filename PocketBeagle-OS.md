# BeaglePocket OS

Device is running Linux.

## Setup and SD card.

## Share Internet Over USB

[Guide](https://ofitselfso.com/BeagleNotes/HowToConnectPocketBeagleToTheInternetViaUSB.php) to setup connection internet sharing on the PC.

Script to setup route `/root/internetOverUSB`.

```sh
sudo /root/internetOverUSB
pip3 install Adafuit-BBIO yasa

#apt update  # Update list of packages.
```

## Setup Required Libraries on PocketBeagle

```sh
sudo -s # Open root console.

```

## Service to run code on boot

[Instructions](https://stackoverflow.com/questions/28854705/executing-a-script-on-startup-using-beaglebone-black) to setup a service to run on startup.

## Quicker Boot

[Faster Boot on BBB](https://forum.beagleboard.org/t/reducing-boottime-in-beaglebone-black/766) has many options for better boot.

```
systemd-analyze          # Check boot time.
systemd-analyze blame    # Check contribution by process.
```

> Startup finished in 7.741s (kernel) + 46.584s (userspace) = 54.325s
> graphical.target reached after 46.122s in userspace


[Slides](https://elinux.org/images/b/b3/Elce11_koen.pdf) on how to quick boot BeagleBoard angstrom. Different device. Maybe applicable.

[Thread](https://www.reddit.com/r/embedded/comments/j7cwnn/beaglebone_boottime_reduction/) on a quick boot.

## Custom boot image

[Guide](http://www.blackpeppertech.com/pepper/tech-tree/boot-your-beaglebone-black-in-60-minutes/) to build custom Linux image for BB?.

## Down-clock Pocket Beagle for less power draw

```
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_frequencies
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_setspeed
```

## Disconnect USB power.

[Guide](https://forum.beagleboard.org/t/turn-usb-power-on-off/30700/4) that reports how to disconnect by write to internal GPIO. May have some issues.