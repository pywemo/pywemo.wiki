The photo shows the locations for connection to VCC (3.3V), GND, UART_TXD0 and UART_RXD0
![Logic board](https://github.com/pywemo/pywemo/assets/289218/cda17359-9f4b-45ac-8d46-f0da717daa60)

## Power and UART connections
Metal pads at the top

1. Unknown (TP74) - Nearest to female header pins
2. Unknown (TP72)
3. GND (TP11) - Black alligator clip (barely) in the photo at the top
4. VCC 3.3V 0.8A (TP10) - Nearest to antenna socket - Red alligator clip in the photo

Serial - 57600 baud (The picture shows probes on the two pads)

* UART_TXD0: Above the T in TP19 label
* UART_RXD0: Beside, above R20 label

## Access the device through the root account

Early in the boot process there is a prompt to enter safe mode

```
Press the [f] key and hit [enter] to enter failsafe mode
Press the [1], [2], [3] or [4] key and hit [enter] to select the debug level
```

This drops to a root shell and gives some instructions on how to make the root partition writable:

```
- failsafe -
/etc/preinit: line 1: telnetd: not found


BusyBox v1.23.2 (2020-12-08 14:12:54 PST) built-in shell (ash)

ash: can't access tty; job control turned off
  _______                     ________        __
 |       |.-----.-----.-----.|  |  |  |.----.|  |_
 |   -   ||  _  |  -__|     ||  |  |  ||   _||   _|
 |_______||   __|_____|__|__||________||__|  |____|
          |__| W I R E L E S S   F R E E D O M
 -----------------------------------------------------
 CHAOS CALMER (Chaos Calmer, r10546)
 -----------------------------------------------------
  * 1 1/2 oz Gin            Shake with a glassful
  * 1/4 oz Triple Sec       of broken ice and pour
  * 3/4 oz Lime Juice       unstrained into a goblet.
  * 1 1/2 oz Orange Juice
  * 1 tsp. Grenadine Syrup
 -----------------------------------------------------
================= FAILSAFE MODE active ================
special commands:
* firstboot          reset settings to factory defaults
* mount_root     mount root-partition with config files

after mount_root:
* passwd                         change root's password
* /etc/config               directory with config files

for more help see:
http://wiki.openwrt.org/doc/howto/generic.failsafe
=======================================================

root@(none):/#
```

Mount the root file system, change the password, and then reboot. You'll be able to use this password at the login prompt.

```
root@(none):/# mount_root
[  109.950000] jffs2: notice: (351) jffs2_build_xattr_subsystem: complete building xattr subsystem, 0 of xdatum (0 unchecked, 0 orphan) and 0 of xref (0 dead, 0 orphan) found.
[  109.990000] mount_root: switching to jffs2 overlay
root@(none):/# passwd
Changing password for root
New password:
passwd: password for root is unchanged
root@(none):/# reboot
```