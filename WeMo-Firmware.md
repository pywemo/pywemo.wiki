WeMo devices are capable of receiving firmware upgrades. A firmware upgrade can be triggered either from the cloud service or from the [local interface](Local-Interface). From the local interface, the `firmwareupdate` service has two methods:

```
firmwareupdate
--------------
  UpdateFirmware(NewFirmwareVersion, ReleaseDate, URL, Signature, DownloadStartTime, WithUnsignedImage)
  GetFirmwareVersion(FirmwareVersion)
```

WeMo devices download signed firmware updates over HTTP (not HTTPS). When a firmware update takes place, it is possible to capture both the URL for the new firmware and the update itself using a packet capture tool such as wireshark or tcpdump.

## Unpacking the firmware

The `gnupg` and `binwalk` open-source tools can be used to unpack the firmware image.
```
# Install gpg and binwalk.
apt install gpg binwalk

# Extract the firmware binary.
gpg < firmware_version.bin.gpg > firmware_version.bin

# Unpack the contents of the firmware binary.
binwalk -e firmware_version.bin
```

This will create a `_firmware_version.bin.extracted` directory that contains the Linux file system for the device. The Linux ELF binaries are compiled for MIPS little-endian and can be opened with reverse engineering tools such as [Ghidra](https://www.ghidra-sre.org/).

Note that Belkin has a [coordinated vulnerability disclosure program](https://www.belkin.com/us/security/) and WeMo devices are in scope for that program. If a vulnerability is found while exploring the firmware, consider reporting it to Belkin.

## Open source packages

The WeMo firmware is built from many open source projects. The source code, including patches, can be found here: https://www.belkin.com/support-article/?articleNum=51238