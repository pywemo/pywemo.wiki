pyWeMo is designed for local control of WeMo devices. For all features of pyWeMo to work as intended, it is expected that pyWeMo will operate on the same LAN as the devices to be controlled.

## Features that require pyWeMo to be on the same LAN

1. **Discovery:** pyWeMo can automatically discover devices on your network. It does this by sending a UPnP/SSDP request to the broadcast address on the subnet. WeMo devices on the same subnet will respond to this request and be used automatically by pyWeMo. See [Discovery](Local-Interface#discovery) for more details.

1. **Subscriptions:** WeMo devices can deliver push notifications when their state changes. pyWeMo uses these subscriptions to update the device state as soon as it changes. The push notifications differ based on the device. Switch/dimmer devices send push notifications when button on the device is pressed. Motion sensors send push notifications when motion is detected. The humidifier, link, insight, and maker devices similarly send push notifications when their state is changed. 

   WeMo devices only allow subscriptions for hosts that are on the same subnet as the WeMo device. As a result, only local polling will be possible when pyWeMo is not on the same subnet as the device. Polling is only able to retrieve the current state of the device, not historical events. This is known to not work well for the WeMo motion detector or the sensor on the WeMo Maker in particular because motion detection will only be received if the polling happens at the moment when motion is detected.

1. **Long-press support:** The button on WeMo wall switches/dimmers can be pressed for two seconds to trigger a long-press event. A long-press event can trigger a state change on another WeMo device. pyWeMo can also receive these state changes and such events can be useful for running automations. WeMo devices find one another by sending broadcast/multicast messages on the local subnet. pyWeMo will not be able to receive long-press events if it is not on the same subnet as the device.

## Tips for running on the same LAN

Here are some tips for running clients that use pyWeMo.

### With Docker

As long as the Docker host has an interface on the same LAN as the WeMo device, any Docker containers running on the host can also have an interface on the same LAN. The simplest way to do this is by configuring the Docker container with host networking: `--network host`.

Alternatively, Docker can use any bridge interface on the host for the container's network. Here is an example configuration for an Ubuntu host. In this example, the `enp4s0` interface is connected to a switch that supports VLANs. VLAN `100` is used for an `IoT` LAN. A host interface is added for the VLAN (`enp4s0.100`) and that interface is then added to a bridge (`br100`). Docker is also configured so it can add containers to the same bridge interface.

*/etc/network/interfaces* (Ubuntu host)
```
# IoT Network (vlan 100)
auto enp4s0.100
iface enp4s0.100 inet manual
    vlan-raw-device enp4s0

auto br100
iface br100 inet static
    address 192.168.100.1
    netmask 255.255.255.0
    bridge_ports enp4s0.100
```

The `hass` container is added to the IoT network, and two other networks that are setup in the same way. Static IPs are assigned to the container just outside of the range of the dynamic IPs assigned by Docker. These IP addresses should also be chosen to avoid the range of IPs allocated by any DHCP server on the subnet also.

*docker-compose.yaml*
```yaml
services:
  hass:
    ...
    networks:
      2_dmz:
      4_iot:
        ipv4_address: 192.168.100.15
      1_internal:
        ipv4_address: 192.168.1.15
      
networks:
  4_iot:
    ipam:
      driver: default
      config:
        - subnet: 192.168.100.0/24
          ip_range: 192.168.100.16/28
          gateway: 192.168.100.1
    driver_opts:
      com.docker.network.bridge.name: br100
      com.docker.network.bridge.host_binding_ipv4: 192.168.100.1
```

The key is to match the ipam & driver_opts up with the same interface & settings as the bridge interface on the host.