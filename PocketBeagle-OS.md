# PocketBeagle OS

Device is running debian Linux. Below we describe the process to update the image for running with our device.

## Creating boot media

We flash a fresh SD card with the image from the [source](https://beagleboard.org/latest-images). At the time of writing this is  `AM3358 Debian 10.3 2020-04-06 4GB SD IoT`.

- On windows using win32diskimager and 7zip to extract the image. from <https://sourceforge.net/projects/win32diskimager/>
- Alternatively follow the [official tutorial](https://beagleboard.org/getting-started) and use [balenaEtcher](https://www.balena.io/etcher/).

After write we can boot up.

Default ip address is `192.168.7.2` for the pocket beagle. We can ssh or connect the the onboard cloud9 IDE via web browser. If Apple's local discovery service (Bonjour) is installed we can discover the `beaglebone.local` name via mDNS.

### Resize Main system Partition

Default SD card config does not use all of the space. We will expand it. [Guide](http://eprojects.ljcv.net/2018/06/pocketbeagle-how-to-increase-root.html).

```
sudo -s            # Start a root 
fdisk /dev/mmcblk0 # Open hardware device for sd-card
```

`Command (m for help): p` Before Changes.
>```
>Disk /dev/mmcblk0: 14.4 GiB, 15489564672 bytes, 30253056 sectors
>Units: sectors of 1 * 512 = 512 bytes
>Sector size (logical/physical): 512 bytes / 512 bytes
>I/O size (minimum/optimal): 512 bytes / 512 bytes
>Disklabel type: dos
>Disk identifier: 0x3244345d
>
>Device         Boot Start     End Sectors  Size Id Type
>/dev/mmcblk0p1 *     8192 7372799 7364608  3.5G 83 Linux
>```

`Command (m for help): d` Delete the partition.

`Command (m for help): n` Make new partition of full size.

`Command (m for help): p` After Changes.
>```
>Disk /dev/mmcblk0: 14.4 GiB, 15489564672 bytes, 30253056 sectors
>Units: sectors of 1 * 512 = 512 bytes
>Sector size (logical/physical): 512 bytes / 512 bytes
>I/O size (minimum/optimal): 512 bytes / 512 bytes
>Disklabel type: dos
>Disk identifier: 0x3244345d
>
>Device         Boot Start      End  Sectors  Size Id Type
>/dev/mmcblk0p1       8192 30253055 30244864 14.4G 83 Linux
>```

`reboot`

### Resize filesystem on parition

root@beaglebone:/home/debian# `resize2fs /dev/mmcblk0p1`
> ```
> resize2fs 1.44.5 (15-Dec-2018)
> Filesystem at /dev/mmcblk0p1 is mounted on /; on-line resizing required
> old_desc_blocks = 1, new_desc_blocks = 2
> The filesystem on /dev/mmcblk0p1 is now 3780608 (4k) blocks long.
> ```

`df -h`
> ```
> Filesystem      Size  Used Avail Use% Mounted on
> udev            215M     0  215M   0% /dev
> tmpfs            49M  1.5M   47M   4% /run
> /dev/mmcblk0p1   15G  3.2G   11G  24% /
> tmpfs           242M     0  242M   0% /dev/shm
> tmpfs           5.0M     0  5.0M   0% /run/lock
> tmpfs           242M     0  242M   0% /sys/fs/cgroup
> tmpfs            49M     0   49M   0% /run/user/1000
> ```

Results showing the increased disk space.

## Share Internet Over USB

[Guide](https://ofitselfso.com/BeagleNotes/HowToConnectPocketBeagleToTheInternetViaUSB.php) to setup connection internet sharing on the PC.

We share the internet connection from the parent computer. Enable connection by editing the route table.

```
sudo route add default gw 192.168.7.1
ping -c 1 -w 4 pdx.edu # Test connection is present.
```

After connection is setup we are able to update libraries.

## Setup Required Libraries on PocketBeagle

For GPIO access we use Adafruit-BBIO.

```sh
sudo /root/internetOverUSB # Need internet access before update.
pip3 install Adafuit-BBIO
```

### Setup Yasa sleep detection on PocketBeagle



## Other Guides

### Service to run code on boot

[Instructions](https://stackoverflow.com/questions/28854705/executing-a-script-on-startup-using-beaglebone-black) to setup a service to run on startup.

### Quicker Boot

Since our device boot when turned on a quicker boot up is key to reading brainwave data and detecting if there is a connection.

[Faster Boot on BBB](https://forum.beagleboard.org/t/reducing-boottime-in-beaglebone-black/766) has many options for better boot.

```
systemd-analyze          # Check boot time.
systemd-analyze blame    # Check contribution by process.
```

Measurements for default configuration.
> Startup finished in 7.741s (kernel) + 46.584s (userspace) = 54.325s
> graphical.target reached after 46.122s in userspace

## Other Resources (UNUSED)

### Super quick boot on BB angstrom

[Slides](https://elinux.org/images/b/b3/Elce11_koen.pdf) on how to quick boot BeagleBoard angstrom. Different device. Maybe applicable.

[Thread](https://www.reddit.com/r/embedded/comments/j7cwnn/beaglebone_boottime_reduction/) on a quick boot.

### Custom boot image

[Guide](http://www.blackpeppertech.com/pepper/tech-tree/boot-your-beaglebone-black-in-60-minutes/) to build custom Linux image for BB?.

### Down-clock Pocket Beagle for less power draw

Frequency scaling available through linux file api.

```
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_frequencies
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_setspeed
```

### Disconnect USB power.

[Guide](https://forum.beagleboard.org/t/turn-usb-power-on-off/30700/4) that reports how to disconnect by write to internal GPIO. May have some issues.