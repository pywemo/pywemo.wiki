The photo shows the locations for connection to VCC (3.3V), GND, UART_TXD0 and UART_RXD0
![Logic board](https://github.com/pywemo/pywemo/assets/289218/cda17359-9f4b-45ac-8d46-f0da717daa60)

## Power and UART connections
Metal pads at the top

1. Unknown (TP74) - Nearest to female header pins
2. Unknown (TP72)
3. GND (TP11) - Black alligator clip (barely) in the photo at the top
4. VCC 3.3V 1A (TP10) - Nearest to antenna socket - Red alligator clip in the photo

Serial - 57600 baud (The picture shows probes on the two pads)

* UART_TXD0: Above the T in TP19 label
* UART_RXD0: To the left of UART_TXD0, above the R20 label

## Access the device through the root account

Early in the boot process there is a prompt to enter failsafe mode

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

## Enabling more logging

More debugging output can be added to the serial console by `touch`ing the `/tmp/Belkin_settings/enableLog` file.

```
wemo_dimmer login: root


BusyBox v1.23.2 (2020-12-08 14:12:54 PST) built-in shell (ash)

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
root@wemo_dimmer:~# touch /tmp/Belkin_settings/enableLog
root@wemo_dimmer:~# SetBelkinParameter - ParameterName = PVT_LOG_ENABLE , ParameterValue = 1
nvram/1014/NvramStartDaemon: Called
nvram/1014/NvramStartDaemon: Starting daemon
NVRAM daemon starting
syslog: wemoApp:[2023-07-06][18:06:56.461571]<logger.c:setLogLevel:494> [1014:"checkInetConnect"] setting gloggerLevel to: 7 from flash... success

syslog: WDLOG: 2023-07-06T18:06:56-0800|wemoApp:|setLogLevel|setting gloggerLevel to: 7 from flash... success

syslog: wemoApp:[2023-07-06][18:06:56.462015]<logger.c:initLogger:528> [1014:"checkInetConnect"] UPnP Log Disabled:0

syslog: wemoApp:[2023-07-06][18:06:56.462170]<logger.c:onOffPvtUploadLogs:553> [1014:"checkInetConnect"] UPnP Log Disabled:0

syslog: wemoApp:[2023-07-06][18:06:56.462313]<DebugFrameWork.c:processLogUploadCmd:221> [1014:"checkInetConnect"] Start uploading log files from remote
```

Remove the file to disable the extra logging.

```
root@wemo_dimmer:~# rm /tmp/Belkin_settings/enableLog
root@wemo_dimmer:~# syslog: wemoApp:[2023-07-06][18:18:27.634989]<wifiHndlr.c:checkInetConnectivity:3274> [1014:"checkInetConnect"] Disabling logging.

syslog: nvram/1014/NvramStartDaemon: Called

nvram/1014/NvramStartDaemon: Called
syslog: nvram/1014/NvramStartDaemon: Sending SIGHUP to nvramd (1708)

nvram/1014/NvramStartDaemon: Sending SIGHUP to nvramd (1708)
nvram/1014/NvramStartDaemon: Called
nvram/917/NvramStartDaemon: Called
nvram/917/NvramStartDaemon: Sending SIGHUP to nvramd (1708)
nvram/1708/NvramCommitInternal: Flushing cache to flash
nvram/1708/FlashWrite: ioctl(MEMUNLOCK) failed - Operation not supported
nvram/1708/NvramCommitInternal: Flash write complete
nvram/1708/BuildIndex: 38 variables defined in NVRAM
```