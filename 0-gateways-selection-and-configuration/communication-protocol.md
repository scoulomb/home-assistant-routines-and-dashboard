# Smart Home Communication Protocols

Overview of wireless protocols used in this Home Assistant setup, and which gateways handle each one.

## Protocol Comparison

| Technology | Range | Power | Data rate | Mesh | Frequency | Use case |
|---|---|---|---|---|---|---|
| **IR** (Infrared) | ~1-8m (line of sight) | N/A (wired emitter) | N/A | No | ~38kHz modulated light | Legacy AV remotes (TV, soundbar, AC) |
| **BLE** (Bluetooth Low Energy) | ~10-30m | Very low (coin cell for years) | ~1 Mbps | No (but can use proxies) | 2.4 GHz | Sensors, beacons, wearables |
| **Classic Bluetooth** | ~10-100m | Medium | ~2-3 Mbps | No | 2.4 GHz | Audio streaming, keyboards |
| **Zigbee** | ~10-30m (mesh extends) | Very low | 250 kbps | Yes | 2.4 GHz (802.15.4) | Smart home (lights, switches, sensors) |
| **Z-Wave** | ~30-100m (mesh extends) | Low | 100 kbps | Yes | ~868 MHz (EU) / 908 MHz (US) | Smart home (locks, sensors) |
| **Thread** | ~10-30m (mesh extends) | Very low | 250 kbps | Yes (IPv6-based) | 2.4 GHz (802.15.4) | Smart home (Matter transport layer) |
| **Wi-Fi** | ~30-50m | High | 100+ Mbps | No | 2.4 / 5 GHz | Cameras, streaming, ESP32 comms |
| **io-homecontrol** | ~20m (one-way: ~200m) | Low | Proprietary | No (but 1-hop relay) | 868 MHz | Somfy/Velux blinds, awnings |
| **LTE/4G/5G** | km-scale (cellular) | High | 10-1000+ Mbps | No (infrastructure) | Licensed bands | Mobile phones, remote IoT with (e)SIM |

## Protocol → Gateway Mapping

| Protocol | Gateway / Hardware | Folder |
|---|---|---|
| **IR** | ESP32 + IR LED (GPIO sender/receiver via ESPHome) | [`esp32/`](./esp32/) |
| **BLE** | ESP32 (built-in BLE radio, acts as BLE proxy for HA) | [`esp32/`](./esp32/) |
| **Wi-Fi** | ESP32 (built-in Wi-Fi, used for ESPHome API + OTA) | [`esp32/`](./esp32/) |
| **Zigbee** | SLZB-MR3 — Radio 2 (CC2652P10, Zigbee Coordinator via Z2M) + Tahoma| [`slzb/`](./slzb/) |
| **Thread / Matter** | SLZB-MR3 — Radio 1 (EFR32MG24, OpenThread Border Router) | [`slzb/`](./slzb/) |
| **io-homecontrol** | Somfy TaHoma (cloud gateway) | [`Tahoma/`](./Tahoma/) |

## Protocols in Detail

### IR (Infrared)

Not a radio protocol — IR uses modulated light at ~38kHz. Requires direct line of sight. Used to control legacy AV equipment (TVs, soundbars, projectors, ACs) that only accept IR remote commands.

In this setup, an **ESP32 with an IR LED** acts as a universal remote. ESPHome receives and replays IR codes on demand from Home Assistant.

👉 Full wiring, configuration, and protocol details: [`esp32/README.md`](./esp32/)

### BLE (Bluetooth Low Energy)

Short-range, ultra-low-power protocol. Devices advertise data packets (temperature, humidity, battery level) that can be picked up by any BLE receiver within range.

The **ESP32** has a built-in BLE radio and can act as a **BLE proxy** — forwarding BLE advertisements from nearby sensors to Home Assistant over Wi-Fi, without needing a Bluetooth adapter on the HA host.

```yaml
# ESPHome BLE proxy config
esp32_ble_tracker:
  scan_parameters:
    interval: 1100ms
    window: 1100ms
    active: true

bluetooth_proxy:
  active: true
```

> BLE proxy and IR sender/receiver coexist on the same ESP32 — they use independent hardware (Bluetooth radio vs GPIO pins).

Practical use cases: Xiaomi/Switchbot sensors, BLE presence detection, iBeacon/ESPresense triangulation.

👉 ESP32 setup: [`esp32/README.md`](./esp32/)

### Zigbee

Low-power mesh protocol on 802.15.4 (2.4 GHz). Devices form a self-healing mesh — routers (mains-powered devices) relay messages for end devices (battery sensors). Requires a **coordinator** to manage the network.

In this setup, the **SLZB-MR3 Radio 2** (CC2652P10) runs as a Zigbee Coordinator, managed by **Zigbee2MQTT** (Z2M). Supports IKEA, Hue, Xiaomi, Tuya, and thousands of other Zigbee devices.

👉 Z2M setup, device pairing, adapter choice: [`slzb/slzb-zigbee.md`](./slzb/slzb-zigbee.md)

### Thread / Matter

Thread is an IPv6-based mesh protocol (also on 802.15.4). It provides the **transport layer** for **Matter** — the application-level smart home standard that enables multi-controller setups (HA + Apple Home + Google Home on the same device).

A **Thread Border Router** bridges between the Thread mesh (802.15.4 radio) and your IP network (Wi-Fi/Ethernet). In this setup, the **SLZB-MR3 Radio 1** (EFR32MG24) acts as the OpenThread Border Router.

Devices paired via Matter-over-Thread: IKEA MYGGBETT, Eve Weather, newer Hue bulbs (late 2025+).

👉 Full Matter/Thread setup, multi-fabric architecture, device pairing: [`slzb/slzb-matter.md`](./slzb/slzb-matter.md)

### io-homecontrol

Proprietary protocol by Somfy (868 MHz). Used for motorized blinds, roller shutters, and awnings (Somfy, Velux, Atlantic). Not a mesh — one-way range can reach ~200m in open air.

Controlled via the **Somfy TaHoma** cloud gateway, which exposes devices to Home Assistant through the TaHoma integration (cloud-polled, not local).

👉 TaHoma setup: [`Tahoma/README.md`](./Tahoma/)

### Z-Wave

Mesh protocol on sub-GHz frequencies (868 MHz EU / 908 MHz US). Better wall penetration than 2.4 GHz protocols (Zigbee/Thread). Popular for locks, sensors, and older smart home devices.

Not currently used in this setup. The SLZB-MR3 does not have a Z-Wave radio (the SLZB-MRW-10 variant does — see [shopping guide](./slzb/shopping-guide.md)).

### Wi-Fi

Used by the ESP32 for its ESPHome native API connection and OTA updates. Also used by many commercial smart home devices (Tuya, Shelly, etc.) but those are outside this gateway setup.

### LTE / Cellular

Long-range cellular connectivity. Irrelevant for local smart home — only useful for remote IoT devices that need internet access anywhere (GPS trackers, agricultural sensors with a SIM). Included here only for comparison.

## Key Distinctions

**BLE vs Zigbee vs Thread** — All use 2.4 GHz, but:
- BLE: point-to-point (or star with a proxy), optimized for small data bursts
- Zigbee: mesh with its own application layer, needs a coordinator, vendor-fragmented
- Thread: mesh with IPv6 (internet-native), designed as a transport for Matter (unified standard)

**Zigbee vs Thread on the same hardware** — Both use 802.15.4, so the same radio chip can run either (but not both simultaneously on the same radio). The SLZB-MR3 solves this with two radios: Radio 1 for Thread, Radio 2 for Zigbee.

**Matter is not a protocol** — Matter is an application layer that runs *over* Thread, Wi-Fi, or Ethernet. A "Matter device" still needs one of these transports. "Matter-over-Thread" = Matter commands sent over the Thread mesh. "Matter-over-Wi-Fi" = Matter commands sent over Wi-Fi (e.g. Hue Bridge's Matter bridging).

**IR is not wireless networking** — IR is line-of-sight, one-directional light. It doesn't participate in any mesh or IP network. The ESP32 bridges it into the smart home by translating HA button presses into IR signals.


<!-- OK Concluded -->
<!-- OK:19 jul 3:20 am fully ccl -->