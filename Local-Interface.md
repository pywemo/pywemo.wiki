WeMo devices are both directly controllable with a local API and also connect to a cloud service for remote control. The local API supports both polling and pushing of state; the state can be requested from the WeMo, and the WeMo can send a notification when its state changes. The local API is based on the Universal Plug & Play (UPnP) architecture. The [UPnP Device Architecture](http://www.upnp.org/specs/arch/UPnP-arch-DeviceArchitecture-v1.0-20080424.pdf) specification provides the foundation for communicating with WeMo devices.

## Discovery

All WeMo devices send and respond to UPnP discovery messages. This allows the WeMo device to be found on the local network without needing to know the IP address of the device. Following the UPnP specification, WeMo devices use the Simple Service Discovery Protocol (SSDP) for their discovery mechanism. 

WeMo devices periodically publish their locations by sending a SSDP NOTIFY message.
```http
NOTIFY * HTTP/1.1
HOST: 239.255.255.250:1900
CACHE-CONTROL: max-age=1800
LOCATION: http://192.168.1.100:49152/setup.xml
SERVER: Unspecified, UPnP/1.0, Unspecified
NT: urn:Belkin:service:basicevent:1
NTS: ssdp:alive
USN: uuid:Socket-1_0-SerialNumberRemoved::urn:Belkin:service:basicevent:1

```

WeMo devices will also all responsd to a SSDP M-SEARCH message. The response is very similar to the NOTIFY message.
```http
HTTP/1.1 200 OK
CACHE-CONTROL: max-age=86400
DATE: Mon, 08 Feb 2021 01:53:36 GMT   
EXT:
LOCATION: http://192.168.1.100:49152/setup.xml
OPT: "http://schemas.upnp.org/upnp/1/0"; ns=01
SERVER: Unspecified, UPnP/1.0, Unspecified
X-User-Agent: redsonic
ST: upnp:rootdevice
USN: uuid:Socket-1_0-SerialNumberRemoved::urn:Belkin:service:basicevent:1

```

In both messages, the `LOCATION` header contains the URL for the UPnP description for the device.

### Default ports

WeMo devices do not have one standard TCP port for the local UPnP API. However WeMo devices typically use a small range of ports. This simplifies discovery when the IP address of the device is static. The ports typically used by WeMo are kept in the [PROBE_PORTS](https://github.com/pavoni/pywemo/blob/1253cdd32a4c0d63aa628c52cc0420308a1ce322/pywemo/ouimeaux_device/__init__.py#L18) variable.

## WeMo Local APIs

As mentioned above, the `LOCATION` header from discovery provides the URL for the device description. This URL is always of the format `http://{IP}:{PORT}/setup.xml`. The device description contains the device attributes (Name, Serial Number, Firmware Version) as well as a list of all UPnP services supported by the device.

pyWeMo will automatically parse this information and enumerate all the services provided by the device. The services and their methods and parameters can be printed by calling the `explain()` method.

```python
import pywemo
device = pywemo.discovery.device_from_description(
    pywemo.discovery.setup_url_for_address(WEMO_IP, 0), None
)
device.explain()
```

Different WeMo models have slightly different services & methods, so the output may look different, but this is the output.
```
WiFiSetup
---------
  GetApList(ApList)
  GetNetworkList(NetworkList)
  ConnectHomeNetwork(ssid, auth, password, encrypt, channel)
  GetNetworkStatus(NetworkStatus)
  CloseSetup()
  StopPair()

timesync
--------
  TimeSync(UTC, TimeZone, dst, DstSupported)
  GetTime()

basicevent
----------
  SetBinaryState(BinaryState, Duration, EndAction, brightness, fader, UDN, CountdownEndTime, deviceCurrentTime)
  SetLogLevelOption(Level, Option)
  GetFriendlyName(FriendlyName)
  ReSetup(Reset)
  SetHomeId(HomeId)
  GetHomeId()
  GetHomeInfo()
  SetDeviceId(SetDeviceId)
  GetDeviceId()
  GetMacAddr()
  GetSerialNo()
  GetPluginUDN()
  GetSmartDevInfo()
  ShareHWInfo(Mac, Serial, Udn, RestoreState, HomeId, PluginKey)
  ChangeFriendlyName(FriendlyName)
  SetSmartDevInfo(SmartDevURL)
  GetRuleOverrideStatus(RuleOverrideStatus)
  GetDeviceIcon(DeviceIcon)
  GetIconURL(URL)
  GetLogFileURL(LOGURL)
  ChangeDeviceIcon(PictureSize, PictureHeight, PictureColorDeep)
  GetBinaryState(brightness)
  SetMultiState(state)
  SetCrockpotState(mode, time)
  GetCrockpotState(mode, time)
  GetWatchdogFile(WDFile)
  GetSignalStrength(SignalStrength)
  SetServerEnvironment(ServerEnvironment, TurnServerEnvironment, ServerEnvironmentType)
  GetServerEnvironment(ServerEnvironment, TurnServerEnvironment, ServerEnvironmentType)
  GetIconVersion(IconVersion)
  SetAwayRuleTask(EnableAwayTask, RuleID, actionStatus)
  GetSimulatedRuleData()
  NotifyManualToggle()
  ControlCloudUpload(EnableUpload)
  SimulateLongPress(LongPress)
  SimulateOverTemp(overTemp, overTempStatus)
  ConfigureDimmingRange(minLevel, maxLevel, turnOnLevel, dimmingRangeStatus)
  SetBulbType(bulbType, minLevel, maxLevel, turnOnLevel)
  Calibrate(binaryState, level, fader, actionStatus)
  ConfigureNightMode(NightModeConfiguration, Status)
  GetNightModeConfiguration(startTime, endTime, nightModeBrightness, nightMode)
  ConfigureHushMode(hushMode, hushStatus)
  TestLEDs(TestEnable, Option, actionStatus)
  CheckResetButtonState(resetButtonStatus)
  StartIperf(ServerIP)
  GetHKSetupInfo(HKSetupKey, HKSetupCode)
  SetSetupDoneStatus()
  GetSetupDoneStatus(SetupDone)
  setHKSetupState(HKSetupDone)
  getHKSetupState(HKSetupDone)
  setAutoFWUpdate(enableAutoUpdate)
  SetEnforceSecurity(SecurityEnabled)   
  GetEnforceSecurity(SecurityEnabled)   
  removeHomekitData()

firmwareupdate
--------------
  UpdateFirmware(NewFirmwareVersion, ReleaseDate, URL, Signature, DownloadStartTime, WithUnsignedImage)
  GetFirmwareVersion(FirmwareVersion)

rules
-----
  UpdateWeeklyCalendar(Mon, Tues, Wed, Thurs, Fri, Sat, Sun)
  EditWeeklycalendar(action)
  GetRulesDBPath(RulesDBPath)
  SetRulesDBVersion(RulesDBVersion)
  GetRulesDBVersion(RulesDBVersion)
  SetRuleID(RuleID, RuleMsg, RuleFreq)  
  DeleteRuleID(RuleID)
  SimulatedRuleData(DeviceList, DeviceCount)
  FetchRules(ruleDbPath, ruleDbVersion, errorInfo)
  StoreRules(ruleDbVersion, processDb, ruleDbBody, errorInfo)

metainfo
--------
  GetMetaInfo(MetaInfo)
  GetExtMetaInfo(ExtMetaInfo)

remoteaccess
------------
  RemoteAccess(DeviceId, dst, HomeId, DeviceName, MacAddr, pluginprivateKey, smartprivateKey, smartUniqueId, numSmartDev, ArpMac)

deviceinfo
----------
  GetDeviceInformation(UTC, TimeZone, dst, DstSupported, DeviceInformation, Payload, HKSetupState, CountdownTime, TimeSync)
  GetInformation(UTC, TimeZone, dst, DstSupported, Information, TimeSync)
  OpenInstaAP()
  CloseInstaAP()
  GetConfigureState(ConfigureState)
  InstaConnectHomeNetwork(ssid, auth, password, encrypt, channel, brlist)
  UpdateBridgeList(BridgeList)
  GetRouterInformation(mac, ssid, auth, password, encrypt, channel)
  InstaRemoteAccess(DeviceId, dst, HomeId, DeviceName, MacAddr, pluginprivateKey, smartprivateKey, smartUniqueId, numSmartDev)

smartsetup
----------
  PairAndRegister(PairingData, RegistrationData, PairingStatus)
  GetRegistrationData(SmartDeviceData, RegistrationData)
  GetRegistrationStatus(RegistrationStatus, StatusCode)

manufacture
-----------
  GetManufactureData(ManufactureData)   
```

Within the [WeMo firmware](WeMo-Firmware) the local API is contained within the `libUPnPHndlr.so` library.