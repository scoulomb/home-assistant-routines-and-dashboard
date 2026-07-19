# GL-iNet Router Configuration

## Wireless Networks

Admin UI: http://192.168.8.1/#/wireless

### Network Setup

A 2.4 GHz network was created for IoT devices with SSID `scoulomb-iot`, with the SSID not matching the main `scoulomb` SSID ( as the 5 GHz and 6 GHz bands).

In newer versions of GL-iNet firmware, the router adds an **IoT network** on top of the existing guest network.

### Network Isolation

The main, guest, and IoT networks are purely software-defined. They are virtual SSIDs (BSSIDs) running on the same physical radio hardware. Each SSID is mapped to a separate network interface and subnet:

| Network | Typical purpose | LAN access |
|---------|----------------|------------|
| Main (`scoulomb`) | Trusted devices | Full |
| Guest | Visitors | Internet only, isolated from LAN |
| IoT (`scoulomb-iot`) | Smart home devices | Internet only, isolated from main and guest |

Isolation is enforced at the software/firmware level via separate bridge interfaces and firewall rules — no additional hardware is required.


## Static IP for SLZB-M3

The device was initially reachable at http://192.168.8.192, but the GL-iNet clients page (http://192.168.8.1/#/clients) showed it had moved to a different IP (`192.168.8.234`).

To prevent this from happening again, a static IP lease was configured for the SLZB-M3 in the GL-iNet admin UI.

### Steps to assign a static IP in GL-iNet

1. Open the clients list at http://192.168.8.1/#/clients
2. Locate the SLZB-M3 device in the list (identify it by MAC address or hostname)
3. Click on the device to open its detail panel
4. Enable **Static IP**
5. Modify it to 192.168.8.192 at http://192.168.8.1/#/lanip (Step 4 is not mandatory if we add new entry in step 5)
6. Click **Apply** — the router will reserve that IP for the device's MAC address via DHCP
7. Plug/unplug key or reboot from the different IP (http://192.168.8.234), you will see `No response from the device, this may happen if the device changed IP address or if the USB mode was selected.`
8. You can connect to desired IP: http://192.168.8.192, 


### Why this matters

Keeping a stable IP for the SLZB-M3 resolves two downstream issues that appear when the device moves to an unexpected address:

- **Zigbee (Zigbee2MQTT)** — Z2M fails to start in Home Assistant, breaking IR automations. Fix: restart Z2M at http://homeassistant.local:8123/45df7312_zigbee2mqtt from dashbaord (or via apps:http://homeassistant.local:8123/config/apps/installed)
- **Matter (OTBR)** — the OpenThread Border Router add-on reports errors. Fix: go to http://homeassistant.local:8123/config/repairs and restart the affected component  (or via apps: http://homeassistant.local:8123/config/apps/installed)

<!-- OK:19 jul 3:20 am fully ccl -->

## Same applies to the Atoll web UI

The Atoll web UI (`http://192.168.8.140/webclient`) is embedded as an iframe in the HiFi dashboard — see [hifi-dashboard.yaml](../2-dashboards/hifi-dashboard/hifi-dashboard.yaml). It requires a stable IP for the same reasons as the SLZB-M3: if the Atoll device moves to a different address, the iframe breaks.

Apply the same static IP reservation steps described above. The static lease can be added directly at http://192.168.8.1/#/lanip without going through the clients list first. Don't forget to apply the change — the device needs a full restart (plug/unplug or button on back, no stand-by)

<!-- http://192.168.8.1/#/clients -> old IP not possible to reboot by softare unlike MRW -->
<!-- works -->