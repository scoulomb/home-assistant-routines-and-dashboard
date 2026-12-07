# ESP32 IR Receiver & Sender with ESPHome

This tutorial explains how to build an IR (infrared) receiver and sender using an ESP32 and ESPHome, integrated with Home Assistant.

See [note on DIY](./../slzb/slzb-matter.md#diy-devices--wi-fi-zigbee-and-matter)

## Hardware Required

| Component | Description |
|-----------|-------------|
| ESP32 dev board | Any ESP32 (e.g. ESP32-WROOM-32, ESP32-DevKitC) |
| IR LED | 940nm IR transmitter LED (e.g. TSAL6200) |
| Resistor 100Ω | Current-limiting for IR LED — bands: **Brown Black Brown** (+ Gold for 5%). Alternative: 2× 220Ω in parallel = 110Ω ≈ 19mA (close enough) |
| Resistor 220Ω | Current-limiting for status LED — bands: **Red Red Brown** (+ Gold for 5%) |
| LED | Status LED (or use onboard GPIO2 LED) |
| IR receiver module | VS1838B or TSOP38238 (38kHz) |
| Breadboard & jumper wires | For prototyping |
| USB cable | To flash the ESP32 |

For longer range, additional components are needed — see [Range limitation & alternatives](#8-range-limitation--alternatives) and [Breadboard reminder](#breadboard-reminder).

**Additional components for longer range (transistor amplifier):**

See [below](#8-range-limitation--alternatives)

## Wiring

- Reference for IR: https://2smart.com/docs-resources/tutorials/the-esp32-based-ir-remote-control-for-household-appliances
- Reference for status led: https://docs.arduino.cc/built-in-examples/basics/Blink/

> **Note:** The IR receiver (GPIO19) and IR sender (GPIO26) use different GPIOs — you can wire both on the same breadboard simultaneously. A single config ([`esphome-ir-conf.yaml`](./esphome-ir-conf.yaml)) handles both receiving and sending. For production, comment out the `remote_receiver` block and unplug the IR receiver module.
>
> We could also have used separate config files (one for receiver, one for sender) and flashed them independently, but a single file is simpler to maintain.

### IR Receiver (VS1838B / TSOP38238) — Pinout

Here the pin order is wrong: https://2smart.com/docs-resources/tutorials/the-esp32-based-ir-remote-control-for-household-appliances

```
Facing the dome (sensor side toward you), legs pointing down:

     ┌───┐
     │ ○ │  ← dome/lens
     └┬┬┬┘
      │││
      ││└── Pin 3 (right):  VCC  → ESP32 3.3V
      │└─── Pin 2 (middle): GND  → ESP32 GND
      └──── Pin 1 (left):   OUT  → ESP32 GPIO19
```

> **Tip**: The GND pin is often connected to the metal case/shield. Use a multimeter in continuity mode to verify.

### IR Sender


https://2smart.com/docs-resources/tutorials/the-esp32-based-ir-remote-control-for-household-appliances



```
   ESP32 GPIO26 ───[100Ω]─── IR LED (Anode/long leg → Cathode/short leg) ─── GND
```

> Works for short range (~1-2m). The GPIO supplies ~20mA at 3.3V through the 100Ω resistor: (3.3V - 1.2V) / 100Ω ≈ 20mA.

> **Improvement**: For longer range, add a 2N2222 NPN transistor to drive the IR LED from 5V with ~100mA. See the [2smart reference](https://2smart.com/docs-resources/tutorials/the-esp32-based-ir-remote-control-for-household-appliances) for the transistor circuit.

### Status LED (blinks when IR signal received or sent)

```
   ESP32 GPIO2 ───[220Ω]─── LED (Anode/long leg → Cathode/short leg) ─── GND
```

https://docs.arduino.cc/built-in-examples/basics/Blink/

![](./media/circuit-led-arduino.png)

> GPIO2 is connected to the onboard blue LED on most ESP32 dev boards — no external LED needed.
> If using an external LED, any free GPIO works.

I will just use onboard led (and tested with receiver only with this diagram: https://docs.arduino.cc/built-in-examples/basics/Blink/).


### Initial wiring (no transistor)

Photo of the setup (which is working in low range) (note the 2 resistance in parallel)

![Initial wiring](./media/my-initial-wiring.jpg)



See also: [Breadboard reminder](#breadboard-reminder) | [Range limitation & alternatives](#8-range-limitation--alternatives)

## 

## ESPHome Configuration

### 1. Install ESPHome

In Home Assistant, go to **Settings → Add-ons → Add-on Store** and install the **ESPHome** add-on. Start it and open the Web UI.

> Alternatively, you can use the CLI: `pip install esphome`

### 2. Create the ESPHome YAML configuration

#### First configuration (New Device → New Device Setup)

##### Option 1: Via Home Assistant only

Requires:
- HTTPS enabled for Home Assistant
- A browser supporting Web Serial (e.g. Chrome)

To ensure secure external access via HTTPS, first configure Home Assistant accordingly.  
👉 Refer to the guide: [../external-access/README.md](../external-access/README.md)  
👉 See also: [Method 3 – Use HA Proxy](https://github.com/scoulomb/home-assistant/tree/main/2025-new-gen-setup/external-access#method-3-use-ha-proxy)

> **Troubleshooting notes:**
> - DynDNS was disabled — re-enable at: http://192.168.8.1/#/dynamicdns <!-- issue we had since a long time and doc is perfect, may want to add a note on HA repo -->
> - Domain was not resolving due to TTL propagation delay
> - Certificates were renewed at: http://homeassistant.local:81/nginx/certificates

##### Option 2: Using web.esphome.io

1. Go to https://web.esphome.io/?dashboard_wizard
2. Connect the ESP32 via USB-C serial cable
3. Follow the wizard to connect the device to your Wi-Fi network (update SSID if changed, as needed for Tahoma/Netatmo)

This generates the base configuration:  
[`esphome-ir-base.yaml`](./esphome-ir-base.yaml)

4. Return to the ESPHome Dashboard: http://homeassistant.local:8123/5c53de3b_esphome
5. The device should appear via auto-discovery — click **Take Control**

#### Subsequent configuration (3 dots → Install)

Both Option 1 and Option 2 are available when the device is plugged into the computer. If using Option 2, you need to download the compiled archive first.

You can also update wirelessly via OTA (over-the-air).

<!-- can upload when editing conf and save + intall -->

> **Tip:** If the device is not detected, unplug and replug the ESP32. If the UI shows an error during device setup, refresh and hold the **BOOT** button on the ESP32 while connecting to force it into flash mode.

#### Issue with credentials when using Option 2

**What happened:**

1. First flash (via `web.esphome.io` wizard): Wi-Fi credentials were entered directly and embedded in the firmware
2. Later re-flash (from ESPHome Dashboard in HA via OTA): It compiles using `!secret wifi_ssid` from `/config/esphome/secrets.yaml` — those values replaced the original ones
3. If the secrets don't match the actual network, the device becomes unreachable (OTA lost)

**Fix:** Re-flash by physically plugging the device into the computer (see "Subsequent configuration" above).

#### OTA upload failure: "Connection reset by peer"

```
ERROR Error receiving acknowledge chunk OK: [Errno 104] Connection reset by peer
WARNING Failed to upload to ['esphome-web-3383f4.local']
```

The ESP32 resets mid-upload (often at a very low percentage). Causes:
- Wi-Fi instability during transfer
- Watchdog timer triggering (firmware too large / device overloaded)
- Device not ready (just booted, or in a bad state)

**Fix:** Plug the ESP32 via USB and flash directly (3 dots → Install → Plug into this computer). OTA is unreliable when the device is marginal — USB always works.

I used option [2 with the download](#subsequent-configuration-3-dots--install). 

#### Update ESPHome add-on if needed

Go to: http://homeassistant.local:8123/config/apps/installed

### 3. Learn & Send — The General Concept

The ESP32 IR setup works in two phases:

1. **Learn** — Point your existing remote at the IR receiver. The ESP32 captures and logs the raw IR codes (protocol, address, command). The LED blinks to confirm reception.
2. **Send** — Once you know the codes, configure the IR transmitter to replay them on demand from Home Assistant (via automations, buttons, or scripts).

This lets you replace physical remotes with Home Assistant controls for any IR device (TV, soundbar, AC, projector, etc.).

```
┌─────────────┐         IR signal         ┌─────────────┐
│ Your remote │ ─────────────────────────► │ IR Receiver │
└─────────────┘                            │  (GPIO19)   │
                                           └──────┬──────┘
                                                  │ logs code
                                                  ▼
                                           ┌─────────────┐
                                           │  ESPHome    │
                                           │  (ESP32)    │
                                           └──────┬──────┘
                                                  │ replays code
                                                  ▼
┌─────────────┐         IR signal         ┌─────────────┐
│  Your TV /  │ ◄──────────────────────── │ IR Sender   │
│  Device     │                            │  (GPIO26)   │
└─────────────┘                            └─────────────┘
```

**Workflow:**
1. Flash the config (`esphome-ir-conf.yaml`) — includes both receiver and sender
2. Open the ESPHome logs (Dashboard → Logs)
3. Press buttons on your remote — each press logs the protocol and code (e.g. `Panasonic: address=0x2A4C, command=0x0285B433`)
4. Copy those codes into button definitions in the same config file
5. Re-flash to apply the new buttons
6. For production: comment out the `remote_receiver` block and unplug the receiver module (or use a separate sender-only config)
7. Trigger buttons from Home Assistant to control the device without the original remote

### 4. Configuration Explained

The full configuration is in [`esphome-ir-conf.yaml`](./esphome-ir-conf.yaml). Here's a breakdown:

#### IR Receiver

```yaml
remote_receiver:
  id: ir_receiver
  pin:
    number: GPIO19
    inverted: true
    mode:
      input: true
      pullup: true
  dump: all
  tolerance: 25%
  on_raw:
    then:
      - output.turn_on: status_led
      - delay: 200ms
      - output.turn_off: status_led
```

- `pin: GPIO19` — Data output from the IR receiver module
- `inverted: true` — IR receivers output active-low (LOW = signal detected)
- `dump: all` — Logs all received codes to the ESPHome log for learning
- `on_raw` — Blinks the LED on every received IR signal

#### Status LED output

```yaml
output:
  - platform: gpio
    pin: GPIO2
    id: status_led
```

Declares GPIO2 as a controllable output named `status_led`. On most ESP32 dev boards, GPIO2 is wired to the onboard blue LED.

<!-- we are here, all above is clear -->
screen short sender circuits


### 5. IR Sender Configuration Explained

Once you have learned the codes from your remote (see Section 3), add sender buttons to [`esphome-ir-conf.yaml`](./esphome-ir-conf.yaml).

#### IR Transmitter

```yaml
remote_transmitter:
  pin: GPIO26
  carrier_duty_percent: 50%
```

| Key | Purpose |
|-----|---------|
| `pin: GPIO26` | GPIO connected to the IR LED (through a 100Ω resistor) |
| `carrier_duty_percent: 50%` | Duty cycle of the 38kHz carrier wave — 50% gives maximum signal strength |

#### Buttons (exposed to Home Assistant)

Each button sends a specific IR code when pressed from the HA UI or an automation.

**Example with Panasonic protocol** (from actual captured log): (use AI)

```
[remote.panasonic:070]: Received Panasonic: address=0x2A4C, command=0x0285B433
```

Corresponding sender button:

```yaml
button:
  - platform: template
    name: "Soundbar Power"
    on_press:
      then:
        - remote_transmitter.transmit_panasonic:
            address: 0x2A4C
            command: 0x0285B433
        - output.turn_on: status_led
        - delay: 200ms
        - output.turn_off: status_led
```

**Example with NEC protocol:**

```yaml
button:
  - platform: template
    name: "TV Power"
    on_press:
      then:
        - remote_transmitter.transmit_nec:
            address: 0x04FB
            command: 0x08F7
        - output.turn_on: status_led
        - delay: 200ms
        - output.turn_off: status_led
```

| Key | Purpose |
|-----|---------|
| `platform: template` | Creates a virtual button entity in Home Assistant |
| `name` | The entity name shown in HA (e.g. `button.soundbar_power`) |
| `remote_transmitter.transmit_panasonic` | Sends a Panasonic-protocol IR code via the transmitter |
| `address` | Device address captured during the learn phase |
| `command` | Command code captured during the learn phase |

> **Note:** Use the protocol and values from the ESPHome log. The log may output multiple formats (Pronto, Panasonic, AEHA) for the same button press — pick the named protocol (e.g. Panasonic) over raw/Pronto when available.

#### LED blink on send

Same pattern as the receiver — after each IR transmission, the LED blinks for 200ms to visually confirm the code was sent.

#### Supported protocols

ESPHome supports many IR protocols beyond NEC. Replace `transmit_nec` with the appropriate action:

| Protocol | Action | Common devices |
|----------|--------|----------------|
| Panasonic | `remote_transmitter.transmit_panasonic` | Panasonic TVs, soundbars, ACs |
| NEC | `remote_transmitter.transmit_nec` | Samsung, LG TVs |
| Sony | `remote_transmitter.transmit_sony` | Sony TVs |
| RC5 | `remote_transmitter.transmit_rc5` | Philips |
| Samsung | `remote_transmitter.transmit_samsung` | Samsung ACs |
| Pronto | `remote_transmitter.transmit_pronto` | Any (uses Pronto hex format) |
| Raw | `remote_transmitter.transmit_raw` | Any (fallback — sends raw timings) |

If `dump: all` in the receiver logs shows `[remote.raw]` instead of a named protocol, use `transmit_raw` with the raw timing array.

### 6. Pro tips — Atoll Preamp — Batch Captured Codes

Codes captured from the Atoll preamp remote using the IR receiver (see [Workflow](#3-learn--send--the-general-concept)).

Use the following prompt (with AI or manually) to add buttons to [`esphome-ir-conf.yaml`](./esphome-ir-conf.yaml):

> I will give you the Atoll preamp IR command logs in this order:
> vol minus, vol plus, mute, sel minus, sel plus, power on.
> For each, add a button to `esphome-ir-conf.yaml` with LED blink.

| Button | Name in HA |
|--------|-----------|
| Volume - | `Atoll Vol Down` |
| Volume + | `Atoll Vol Up` |
| Mute | `Atoll Mute` |
| Source - | `Atoll Sel Down` |
| Source + | `Atoll Sel Up` |
| Power On | `Atoll Power On` |


<!-- Paste the 6 captured IR logs below (in order: vol down, vol up, mute, sel down, sel up, power on).-->
Tip: start new log and downlaod them




### 7. Using buttons in Home Assistant

The ESPHome config exposes `button` entities via the native API. To use them in HA:

#### Add the ESPHome integration

1. Go to **Settings → Devices & Services → Add Integration**
2. Search for **ESPHome**
3. Enter the device address: `esphome-web-3383f4.local` (or `192.168.8.167`)
4. The device and its button entities will appear

> The device may already appear as auto-discovered (HA registers the MAC address, of previous setup). In that case, just click **Configure** on the discovered device.

> The **add-on** compiles and flashes firmware. The **integration** connects HA to the running ESP32 so its entities show up in the UI and automations.

#### Trigger buttons

- **UI**: Settings → Devices → ESPHomeIR → click a button entity → press it
- **Developer Tools**: Services → `button.press` → pick the entity
- **Dashboard**: Add a Button card pointing to the entity (e.g. `button.atoll_vol_up`)
- **Automation**:
  ```yaml
  action:
    - service: button.press
      target:
        entity_id: button.atoll_vol_up
  ```


### 8. Range limitation & alternatives

The IR LED driven directly from GPIO26 at ~20mA only works at very close range (~30cm). The ESP32 must be placed right next to the target device's IR receiver.

For longer range, an external transistor is needed to drive the IR LED at higher current. Three options are described below.

#### Option A — 2N2222 transistor amplifier (reference design)

Add a 2N2222 NPN transistor + 22Ω resistor to drive the IR LED from 5V at ~100-160mA (5-8m range).

**2N2222 pinout** (flat side facing you, legs pointing down):

```
   ┌─────┐
   │     │  ← flat side
   └┬─┬─┬┘
    │ │ │
    │ │ └── Pin 3 (right):  Collector (C)
    │ └──── Pin 2 (middle): Base (B)
    └────── Pin 1 (left):   Emitter (E)
```

**Full circuit:**

```
                       ┌─────────────────────────────────────┐
                       │                                     │
ESP32 5V ─────────[22Ω]───── IR LED (Anode → Cathode) ──────┤ Collector
                                                             │
ESP32 GPIO26 ────[1kΩ]──────────────────────────────────────┤ Base      (2N2222)
                                                             │
ESP32 GND ──────────────────────────────────────────────────┤ Emitter
                                                             │
                       └─────────────────────────────────────┘
```

- GPIO26 → 1kΩ → Base: control signal (~2.6mA saturates the transistor)
- 5V → 22Ω → IR LED → Collector: power path (~160mA through the LED)
- Emitter → GND: completes the circuit
- Current: $(5V - 1.2V_{LED} - 0.2V_{CE}) / 22\Omega \approx 164mA$

**Resistor color codes (4-band):**

- 22Ω: Red, Red, Black, Gold (±5%)
- 1kΩ: Brown, Black, Red, Gold (±5%)

#### Option B — BC547B with available resistors

Equivalent design using available resistors (220Ω, 10kΩ, 36kΩ) and a BC547B transistor.

Available color codes:

- 220Ω: Red, Red, Brown, Gold (±5%)
- 10kΩ: Brown, Black, Orange, Gold (±5%)
- 36kΩ: Orange, Blue, Orange, Gold (±5%)

BC547B specs: max Ic = 100mA, hFE = 200-450 (saturation condition: $I_{base} > I_{collector} / h_{FE}$, with $h_{FE} \geq 200$):

| Option | LED resistor | Base resistor | $I_{LED}$ | $I_{base}$ | Need $I_b >$ | Total | Status |
|--------|---|---|---|---|---|---|---|
| A | 1× 220Ω | 1× 10kΩ | 16mA | 0.26mA | 0.08mA | **2** | ✓ works but barely better than no transistor |
| B | 2× 220Ω ∥ = 110Ω | 1× 10kΩ | 33mA | 0.26mA | 0.165mA | **3** | ✓ works with BC547B (hFE≥200) |
| C | 2× 220Ω ∥ = 110Ω | 2× 10kΩ ∥ = 5kΩ | 33mA | 0.52mA | 0.165mA | **4** | ✓ comfortable margin |
| D | 3× 220Ω ∥ = 73Ω | 2× 10kΩ ∥ = 5kΩ | 49mA | 0.52mA | 0.245mA | **5** | ✓ comfortable |

**Recommended: Option B (only 3 resistors)** — thanks to BC547B's high hFE, 1× 10kΩ is sufficient for the base:

```
                       ┌─────────────────────────────────────────────────┐
                       │                                                 │
ESP32 5V ─────────[2× 220Ω ∥]───── IR LED (Anode → Cathode) ───────────┤ Collector
                     (=110Ω)                                             │
ESP32 GPIO26 ────[1× 10kΩ]─────────────────────────────────────────────┤ Base      (BC547B)
                                                                         │
ESP32 GND ──────────────────────────────────────────────────────────────┤ Emitter
                                                                         │
                       └─────────────────────────────────────────────────┘
```

- Current: $(5V - 1.2V - 0.2V) / 110\Omega \approx 33mA$ (range ~2-3m)
- Base: $(3.3V - 0.7V) / 10k\Omega = 0.26mA > 0.165mA$ needed → saturated ✓

**BC547B pinout** (flat side facing you, legs down) — **different from 2N2222!**:

```
   ┌─────┐
   │     │  ← flat side
   └┬─┬─┬┘
    │ │ │
    │ │ └── Pin 3 (right):  Emitter (E)
    │ └──── Pin 2 (middle): Base (B)
    └────── Pin 1 (left):   Collector (C)
```

> ⚠️ Collector and Emitter are **swapped** compared to 2N2222. Wire accordingly.
> On a breadboard, wire 2× 220Ω sharing the same two rails = parallel.

**Breadboard layout (Option B with BC547B):**

##### Breadboard reminder

Rails = vertical power strips (continuous), rows = horizontal connected strips (5 holes each):

![Breadboard layout](./media/breadboard.jpg)

Reference: https://learn.sparkfun.com/tutorials/how-to-use-a-breadboard/all

##### Circuit on breadboard

```
+ rail: ─── ESP32 5V ──────────────────────────────────────────────────
           │              │
        [220Ω #1]     [220Ω #2]       ← each resistor's legs span + rail → Row 6 (no wire)
           │              │
Row 6:  ───┴──────────────┴──── IR LED Anode (+/long leg)
Row 7:  ─────────────────────── IR LED Cathode (−/short leg) ─── wire to Row 8
Row 8:  ─── BC547B pin 1 (left = Collector)
Row 9:  ─── BC547B pin 2 (middle = Base) ────────[10kΩ]──── ESP32 GPIO26
Row 10: ─── BC547B pin 3 (right = Emitter) ─── wire to − rail
− rail: ─── ESP32 GND ────────────────────────────────────────────────
```

> Place BC547B flat side facing you, legs in rows 8-9-10.
> The two 220Ω resistors bridge between the + rail and row 6 (parallel = same two rails).
> In Row 6, the two resistor legs and the IR LED anode share the same internal copper strip
> Orient the board in landscape (long side horizontal, + rail at top): rows are horizontal, spaced 2.54mm apart — a resistor's leads easily span from the + rail to Row 6.

**Same circuit, vertical rail view (portrait orientation):**

```
+ rail (ESP32 5V)                                    − rail (ESP32 GND)
     ║                                                    ║
     ║──[220Ω #1]──┐                                     ║
     ║              ├── Row 6 ── IR LED Anode (+)         ║
     ║──[220Ω #2]──┘                                     ║
     ║                     │                              ║
     ║              Row 7: IR LED Cathode (−)             ║
     ║                     │ wire                         ║
     ║              Row 8: BC547B pin 1 (Collector)       ║
     ║              Row 9: BC547B pin 2 (Base) ──[10kΩ]── ESP32 GPIO26
     ║              Row 10: BC547B pin 3 (Emitter) ───────╢
     ║                                                    ║
+ rail (5V)                                          − rail (GND)
```

> The `┐`/`┘` merging into Row 6 shows both resistors and the IR LED anode meeting at the same node (one copper strip).

##### Reference wiring photo

Consistent with diagram here: https://ciangallagher.me/2025/10/04/I-Built-My-Own-Infrared-Remote-To-Control-My-Smart-Home/ with the receiver added.

![IR wiring with transistor](./media/ir-wiring-transistor.png)

> Here the transistor is a BC547.

##### Transistor wiring (failure)

![Transistor wiring attempt](./media/my-transitor-wiring.jpg)

**Observation:** The transistor circuit (Option B) works but is less reliable than direct wiring — it only triggers the Atoll in a specific orientation/angle, whereas direct drive (GPIO26 → 100Ω → IR LED → GND) works consistently at close range.

To validate the transistor circuit does emit a valid IR signal, we confirmed:

- A normal (visible) LED lights up correctly in the circuit
- The IR LED emission is visible through a phone camera
- The ESP32's own IR receiver decodes the transmitted signal correctly
- The Atoll responds, but only when positioned at a specific orientation/angle

**Root cause:** Likely one of the two parallel 220Ω resistors has a bad breadboard contact, resulting in 220Ω instead of the intended 110Ω — yielding only ~16mA (actually less than direct drive's ~21mA, defeating the purpose of the transistor amplifier).

**Fix:** Reseat both resistors to ensure proper parallel contact, or replace with a single 100Ω resistor in the transistor circuit for a guaranteed ~36mA: $(5V - 1.2V - 0.2V) / 100\Omega = 39mA$.

We could take the original circuit with the 2N2222 and correct resistance, but that would require buying a big box of resistors and 2N2222 transistors, plus a mini breadboard. Instead, we found an alternative using an IR sender on a dedicated PCB.

#### Option C: Dedicated PCB

**Module:** [Diymore PCB0100 — 2-channel IR transmitter](https://fr.aliexpress.com/item/1005006411175069.html?spm=a2g0o.order_list.order_list_main.5.21ef5e5bWPpuhG&gatewayAdapt=glo2fra) (AliExpress order: 3074903986309382)

The PCB has an onboard transistor driver and exposes 3 pins: **DAT**, **VCC**, **GND**.

**Wiring:**

| PCB Pin | ESP32 Pin | Notes |
|---------|-----------|-------|
| GND | GND | Common ground |
| VCC | VIN (5V) | VIN and 5V are the same pin on ESP32 dev boards. Use 5V for best range; 3V3 also works for short range (~1-2m). The 3.3V DAT signal is sufficient to drive the onboard transistor even at 5V VCC |
| DAT | GPIO26 | IR signal — matches `remote_transmitter` pin in ESPHome config |

```
ESP32 VIN (5V) ──── VCC
ESP32 GND      ──── GND   (PCB module)
ESP32 GPIO26   ──── DAT
```

The ESPHome configuration is unchanged — `remote_transmitter` on GPIO26 as in Sections 4 & 5.

**Result:** Works reliably and more consistently than the DIY transistor circuit (Option B), but range remains limited — the ESP32 still needs to be within ~1-2m of the target device.

**Improving range:**

| Idea | Detail | Status |
|------|--------|--------|
| Increase `carrier_duty_percent` | Controls the fraction of each 38kHz cycle the IR LED is ON. Default 50%. `60%` improved range noticeably. **75% performs worse**: IR receivers (VS1838B, TSOP38238) have an internal AGC that reduces sensitivity when average IR energy is too high — 75% trips the AGC and actually hurts reception. Datasheets specify 33%–67% as the valid range. Sweet spot: **`65%`** (from my test). | ✅ `65%` best; avoid `75%` |
| Use multiple PCBs | PCB0100 has **1 DAT pin** that drives 2 IR LEDs internally. To increase power, use **2 PCB0100 modules**: wire both DAT pins to GPIO26, both VCC to VIN, both GND to GND — giving 4 IR LEDs total. GPIO26 can drive multiple DAT inputs simultaneously (negligible current draw per input). More modules = more IR power and wider coverage angle. | Not yet tried |
| Physical orientation | Aim the IR LEDs directly at the device's receiver window; a few degrees off-axis significantly reduces effective range. | Always apply |
| Use VIN (5V) for VCC | Ensures maximum drive current through the PCB's transistor. | ✅ Already applied |

Try 75% via serial update, see [Flasing issue](#ota-upload-failure-connection-reset-by-peer)

It has again the same issue of distance :(


#### Option D: Ready-made IR gateway (SMLIGHT SLWF-12)

Instead of building the circuit, use a ready-made ESPHome-compatible IR transmitter/receiver: the [SMLIGHT SLWF-12 (ESP8266, Wi-Fi, IR sender and receiver)](https://www.domadoo.fr/fr/domotique-wifi/9972-smlight-slwf-12-emetteur-et-recepteur-wifi-ir-esp8266-home-assistant-esphome.html).

| Aspect | Detail |
|--------|--------|
| Setup, flashing and config | See [ESP32 / SLWF-12 notes](../esp32-slwf-12/README.md) |
| Result | Same range limitation as Options A to C (the IR LED power is the bottleneck, not the wiring) |
| Status | Kept as the base device for the next experiments |

> The ESPHome concepts in this page (learn codes with the receiver, replay them with button entities, `carrier_duty_percent` tuning) still apply, only the pins and board definition differ.

We will learn however directly from manual when possible.

### 9. Alternative: ESPHome `climate_ir` for AC units

For AC units (e.g. Daikin), instead of raw button-based IR codes, ESPHome provides a `climate` platform that exposes a full thermostat entity in Home Assistant (mode, temperature, fan speed, etc.).

Reference: https://esphome.io/components/climate/climate_ir/

```yaml
climate:
  - platform: daikin
    name: "Living Room AC"
    transmitter_id: ir_transmitter
```

> Replace `daikin` with the appropriate platform (`mitsubishi`, `fujitsu_general`, `coolix`, etc.) depending on your AC brand. The transmitter GPIO config remains the same.


Use that instead of Onecta Integration (advantage to be local)

See also [Flasing issue](#ota-upload-failure-connection-reset-by-peer)

Did I cover all option?: ##### Option 1: Via Home Assistant only (edit file and install: http://homeassistant.local:8123/5c53de3b_esphome)

## Related: original Home Assistant repo (ESP32 / ESPHome)

Earlier ESP32 / ESPHome notes (e.g. temperature and humidity sensor, first flash, Wi-Fi credentials) live in the original [`scoulomb/home-assistant`](https://github.com/scoulomb/home-assistant) repo:

- [ESPHome notes](https://github.com/scoulomb/home-assistant/tree/main/espHome)
- [2025 new-gen setup: ESP](https://github.com/scoulomb/home-assistant/tree/main/2025-new-gen-setup/esp)

OK


## ESP32 & BLE (Bluetooth Low Energy)

👉 See protocol overview: [`../communication-protocol.md`](../communication-protocol.md#ble-bluetooth-low-energy)