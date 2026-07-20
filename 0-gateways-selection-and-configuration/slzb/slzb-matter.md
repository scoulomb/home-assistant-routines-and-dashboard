# SLZB Matter-over-Thread Setup

> **Prerequisite:** Read [slzb-zigbee.md](slzb-zigbee.md) first, which covers the Zigbee setup with Z2M on Radio 2.

Reference: https://smlight.tech/manual/slzb-06/guide/thread-matter/

## Prerequisites

- Home Assistant OS running
- SLZB-MR3 connected via Ethernet (IP: `192.168.8.192`)
- A Matter-over-Thread end device to pair
- An Android smartphone (iOS pairing may not work reliably)

## Step 1 — Flash the Radio to Matter-over-Thread Mode

1. Go to the SLZB Mode page: http://192.168.8.192/mode
2. Under **Radio 1 [EFR32MG24]**, select **Matter-over-Thread**
3. The device will reflash the radio firmware automatically — wait for it to complete

After flashing, Radio 1 settings should be:
- Socket Port: `6638`
- Serial Speed: `460800`

> **Our setup (configured at http://192.168.8.192/mode):**
>
> | Radio | Chip | Mode | Port | Serial Speed |
> |-------|------|------|------|--------------|
> | Radio 1 | EFR32MG24 | **Matter-over-Thread** | `6638` | `460800` |
> | Radio 2 | CC2652P10 | **Zigbee Coordinator** (Z2M) | `7638` | `460800` |
>
> **Available modes per radio:**
>
> | Mode | Description |
> |------|-------------|
> | Zigbee Coordinator | Acts as the central Zigbee controller (used by Z2M or ZHA) |
> | Zigbee Router | Extends an existing Zigbee network as a relay node |
> | Matter-over-Thread | Acts as an OpenThread Border Router radio for Matter devices |
> | Zigbee Hub (beta) | Radio 2 only — built-in Zigbee hub managed by the SLZB firmware itself |
>
> Both radios support Matter-over-Thread mode, but each can only run one mode at a time. In our setup, Radio 1 handles Matter-over-Thread while Radio 2 remains on Zigbee Coordinator for Z2M usage — see [slzb-zigbee.md](slzb-zigbee.md).



## Step 2 — Install the OpenThread Border Router App (formerly called add-ons)

1. Go to http://homeassistant.local:8123/config/apps/available
2. Search for **OpenThread Border Router** and click **Install**
3. Wait for the installation to complete
4. Set this configuration:

```yaml
device: /dev/ttyAMA10
baudrate: "460800"
flow_control: false
otbr_log_level: notice
firewall: false
nat64: false
beta: false
network_device: 192.168.8.192:6638
```

5. Start the add-on

> Here we connect over the network (not via USB). USB is usually recommended.

> **Note:** Hostname is `core-openthread-border-router` and we use the default port `8081`.

## Step 3 — Install the Matter Server Add-on and Integration

1. Go to **Settings → Devices & Services** http://homeassistant.local:8123/config/integrations/dashboard
2. Click **Add Integration** and search for **Matter**
3. Keep the checkbox **Use the official Matter Server Supervisor add-on** and click **Submit**
4. Wait for installation to complete
5. Go to **Settings → Add-ons → Matter Server**, start it, and enable **Start on boot** and **Watchdog**

## Step 4 — Configure Thread Integration

1. Go to **Settings → Devices & Services**
2. Both **Thread** and **OpenThread Border Router** integrations should be auto-discovered — configure/add them
3. For **OpenThread Border Router** — no configuration needed, just add it
4. For **Thread** — click **Configure** and verify that `OpenThread Border Router` appears under **Preferred network** with a key+phone icon. If not:
   - Click the three dots next to `OpenThread Border Router` → **Add to preferred network**
   - Then click the three dots again → **Use router for Android + iOS credentials**
   - See comment [below](#general)
   - and [credentials note in the table](#local-and-remote-access-home-assistant-vs-hue-app-remote-access-connection-direction)


## Step 5 — Reboot Home Assistant

Reboot via **Settings → System → Restart** to ensure all components initialize properly.

## Step 6 — Prepare your Phone

1. Install the **Home Assistant** app on your Android phone
<!-- Install the **Google Home** app (recommended by HA devs; pairing may fail without it) -->
2. Open the HA app and connect it to your server (phone and HA must be on the same Wi-Fi)
3. In the app go to **Settings → Devices & Services → Thread** and tap **Send credentials to phone** (not ~~Companion App → Debug~~)


We also see there Google Nest Border router.

> **Note:** Don't confuse apps (formerly called add-ons), integrations, and HACS (which is itself installed via an app).

## Step 7 — Add a Matter Device (Thread)

(Example of Ikea MYGGBETT Capteur fenêtre/porte, Eve Weather (thread))

Done in iPhone via companion app.

Ensure SLZB well configured in [router](../gl-iNet-router-conf.md)

1. Enable Bluetooth on your phone
2. In the HA app go to **Settings → Devices & Services → Devices** tab
3. Tap **+ ADD DEVICE → Add Matter device**
4. For a **standard Matter device**: say new device and scan the QR code on the device
5. Device-specific pairing instructions:
   - **IKEA Thread/Matter device** (e.g. MYGGBETT — even if new and unpaired):
     1. Factory reset the device first (hold the reset button ~10 seconds until it blinks red)
     2. Select **Yes, it's already in use** → **Other controllers** (which is weird as this should nomrally mean we have another router)
     3. Enter the setup code printed on the device

   - **Eve device** (e.g. Eve Weather):
     1. Factory reset the device first (press and hold the button until the screen blink, it will displays "Hi")
     2. Select **New device**
     3. On the "Add accessory" panel, do **not** scan the QR code — tap **More options**
     4. The device will appear in the nearby devices list — select **Eve Weather**
     5. Enter the setup code printed on the device
     6. There is a spinning on screen but click OK at bottom

     > **How does the "nearby devices list" work?** When a Matter device is in pairing mode, it broadcasts BLE (Bluetooth Low Energy) advertisement packets. By tapping "More options" instead of scanning the QR code, the HA app falls back to a BLE scan and lists all nearby Matter devices that are currently advertising. After you select the device and enter the setup code, your phone establishes a secure BLE session, delivers the Thread network credentials (from the OTBR), and the device joins the Thread mesh — BLE is no longer needed after that.
   

> If the device doesn't pair, it may need a factory reset to re-enter pairing mode. Also try turning off any Google Home / Nest Hub devices before starting the OTBR add-on.


## Verify

Once paired, the device should appear in your HA Dashboard and under **Devices**. You can control it from there.
> **Settings** → http://homeassistant.local:8123/config/dashboard — check either **Matter** or **Devices & Services** → Matter


## Notes

- This setup uses **Radio 1 (EFR32MG24)** for Thread/Matter on port `6638`, while **Radio 2 (CC2652P10)** stays on Zigbee Coordinator for Z2M on port `7638` (see [slzb-zigbee.md](slzb-zigbee.md)). Both radios run simultaneously. But each radio can be set to either Zigbee or Thread mode, but not both at the same time — see [Step 1](#step-1--flash-the-radio-to-matter-over-thread-mode) for configuration details.
- HA Thread/Matter docs: https://www.home-assistant.io/integrations/thread/
- SMLIGHT video tutorial: https://www.youtube.com/watch?v=WwYVRuVpAJI

- See https://www.youtube.com/watch?v=6NqeShjuBuU (with MRW-10 which I did not use mine here, which support z-wave)

## Note on devices

### IKEA Devices

#### Second generation of Ikea devices

Some IKEA devices support both Matter-over-Thread and Zigbee (e.g. **MYGGBETT** contact sensor) (Radio 1).

For Matter-over-Thread pairing, see [Step 7 — Add a Matter Device](#step-7--add-a-matter-device-thread).

These could alternatively be converted to Zigbee mode and paired via Z2M on Radio 2 — see [slzb-zigbee.md](slzb-zigbee.md) for the Zigbee setup. 

#### First generation of Ikea devices

Older IKEA devices are **pure Zigbee** and cannot use Matter at all:
- **RODRET** (E2201) — wireless dimmer/power switch, 1 x AAA battery (1.2V rechargeable recommended)
- **SOMRIG** (E2213) — shortcut button, 1 x AAA battery (1.2V rechargeable recommended)
<-- I will use hue button -->

These pair directly via Z2M on Radio 2 (port `7638`), not through the Matter flow described above. See [SLZB Zigbee](./slzb-zigbee.md#ikea-zigbee-devices) (they use [radio 2](#notes))

### Eve devices

Eve Weather is a Matter-over-Thread device. For pairing to Home Assistant, see [Step 7 — Add a Matter Device](#step-7--add-a-matter-device-thread).

#### Multi-fabric and Apple Home

After Step 7, the Eve Weather has **one fabric** — Home Assistant only. Despite the pairing being done from an iPhone, iOS does **not** automatically add the device to Apple Home during the HA commissioning flow in this case.

| Fabric | Controller | How it was added |
|--------|-----------|------------------|
| 1 | Home Assistant (Matter Server) | Explicitly — you chose to add a Matter device in HA |

Apple Home gets the device later — through the Eve app (see below).

> **Note:** The Home Assistant UI can be accessed remotely via external access (see [external access guide](https://github.com/scoulomb/home-assistant/blob/main/2025-new-gen-setup/external-access/cert-terminology/README.md)). This is distinct from adding secondary Matter controllers — see [Adding more controllers](#adding-more-controllers-eg-google-home-with-nest-hub-secondary).


#### Adding the Eve app (firmware updates & history)

The Eve app does **create a second fabric** for Apple Home. When you add the Eve Weather in the Eve app, it commissions the device onto Apple's HomeKit/Matter fabric — and the device then appears in Apple Home automatically as a result.

Adding it in Eve also gives you a better interface for firmware updates and detailed sensor history.

Steps: open the Eve app → **Add Accessory** → grant access to your home (or follow the welcome panel if it's your first device) → **More options** → the device will appear listed twice — select it under **Other Matter Accessories** to avoid re-entering the pairing code.

After this step, the Eve Weather has **two fabrics**:

| Fabric | Controller | How it was added |
|--------|-----------|------------------|
| 1 | Home Assistant (Matter Server) | Step 7 — initial pairing |
| 2 | Apple Home | Implicitly — the Eve app commissioned it onto Apple's fabric |

> **Note:** It is also possible to add the device to Apple Home directly via the Apple Home app (without the Eve app), but doing so means losing Eve app features (firmware updates, detailed sensor history). Using the Eve app is the recommended path as it adds the Apple Home fabric as a side effect.

#### Apple home details 


**Apple Home (via iPhone):**

- **Local, without HomePod/Apple TV** *(our setup if Apple TV off)*: ✅ Works — the SLZB OTBR is the only Thread border router present, so the iPhone reaches the device through it: `iPhone → Wi-Fi → SLZB OTBR → Thread → Eve Weather` (implicity [done in step above](#adding-the-eve-app-firmware-updates--history))
- **Local, with HomePod/Apple TV**: ✅ Works — when both the HomePod/Apple TV and the SLZB OTBR are available, Apple's framework prefers the HomePod/Apple TV (its own infrastructure) as the border router: `iPhone → Wi-Fi → HomePod/Apple TV → Thread → Eve Weather`. The SLZB OTBR remains on the same Thread network as a fallback. Note that HA's Matter Server always uses the SLZB OTBR regardless — each controller uses its own registered border router.

  > **How to add a HomePod/Apple TV to this setup:**
  > 1. Ensure the Apple TV is signed in with the **same Apple ID** as your iPhone (Apple TV: **Settings → Users and Accounts**)
  > 2. Turn on the Apple TV and open the **Home app** on your iPhone — automations become available in the Home app, confirming the Apple TV is acting as a home hub
  > 3. iOS automatically shares the SLZB Thread network credentials with the Apple TV — no manual action needed, because the iPhone already holds those credentials from [Step 4](#step-4--configure-thread-integration)
  > 4. No re-pairing of the Eve Weather is needed — the Apple TV simply joins the existing Thread network as an additional border router
- **Remote, without HomePod/Apple TV**: ❌ Not possible — Apple's remote relay requires a home hub; the SLZB OTBR cannot serve as Apple's remote relay
- **Remote, with HomePod/Apple TV**: ✅ Works — the home hub stays on your local network and relays remote requests via Apple's cloud: `iPhone → Apple servers → HomePod/Apple TV → Thread → Eve Weather`. The Apple TV must be on, connected, and acting as home hub (automations available = confirmed home hub active). The SLZB OTBR is not in this remote path — only the Apple TV talks to the Thread mesh locally. Tested and working once the Apple TV home hub condition is met (see step above).

> Note: for the HomePod/Apple TV to reach the device, it must be on the **same Thread network** as the SLZB OTBR — this is exactly what [Step 4](#step-4--configure-thread-integration) ensures (credential sharing, same situation as the Google Nest Hub below).

> ✅ Remote access via Apple Home is also working because Fabric 2 (Apple Home) was added via the Eve app — see [Adding the Eve app](#adding-the-eve-app-firmware-updates--history).


#### Adding more controllers (e.g. Google Home with Nest Hub) (secondary)

##### General

In HA, go to the device's Matter settings and **generate a new pairing code/QR code**. This opens a commissioning window for another controller to add its own fabric to the device. The device stays on the same Thread network — only a new fabric is added.

However, adding a fabric alone is not enough — the new controller also needs a **path to reach the device** over Thread. This depends on whether the controller has a Thread border router on the same network:

- **Google Home (with a Google Nest Hub):** The Nest Hub is itself a Thread border router. For it to reach the device, it must be on the **same Thread network** as the SLZB OTBR — this is exactly what [Step 4](#step-4--configure-thread-integration) ensures (credential sharing). Without Step 4, the Nest Hub forms its own Thread network and can't reach the device, even though the fabric was successfully added.
- **Google Home (without a Nest Hub):** No Thread border router on Google's side — Google Home has no path to communicate with the device. The fabric exists but is useless.

> **Note — Thread networks vs Matter fabrics (two different layers):**
>
> | Layer | What it is | Defined by |
> |-------|-----------|------------|
> | **Thread network** (transport) | The wireless mesh the device communicates over | Shared network credentials (key, PAN ID, channel) |
> | **Matter fabric** (application) | A controller's authorization to talk to the device | Controller identity and keys |
>
> These are independent: a device on one Thread network can have multiple fabrics (multiple controllers), and multiple border routers can share the same Thread network by sharing credentials (that's what "Send credentials to phone" and "Use router for Android + iOS credentials" do in [Step 4](#step-4--configure-thread-integration)).
>
> If Step 4 was done correctly, all border routers already share the same Thread network — so the "generate pairing code" feature is only for adding new Matter controllers (new fabrics), not for fixing Thread connectivity.

> **Without a Thread border router** (SLZB, Apple HomePod/TV, Google Nest Hub, etc.), a Thread-only device like Eve Weather would be unreachable from your phone — because the phone has no Thread radio. A border router is always required to bridge between your IP network and the Thread mesh.


Let's add the device to google nest hub 

##### Adding Eve Weather to Google Home (via Nest Hub) (secondary)

Prerequisites:
- A Google Nest Hub (2nd gen) or Nest Hub Max on the same local network
- [Step 4](#step-4--configure-thread-integration) completed — Thread credentials shared so the Nest Hub is on the same Thread network as the SLZB OTBR
- The **Google Home** app installed on your phone (Android or iOS 16.5+)
- IPv6 enabled on your home Wi-Fi router ([Google requirement](https://support.google.com/googlenest/answer/6361450))

Steps:

**On the Home Assistant side (generate a share code):**
1. In HA, go to **Settings → Devices & Services → Devices** → select the **Eve Weather**
2. Click the three dots (⋮) → **Matter** → **Share device** 
3. HA generates a new **pairing code** (11 digits) and a **QR code** — keep it visible



> **Note:** This code is **single-use and expires after ~15 minutes**. It is not the same as the code printed on the device (that one was used during the initial pairing in Step 7 and cannot be reused). If Google Home doesn't commission in time, go back to HA and generate a new one.

> ⚠️ **UI status (2026):** The "Share device" option is no longer visible in the current HA UI. It was available in a previous version and is documented in the [HA Matter integration docs](https://www.home-assistant.io/integrations/matter/#:~:text=of%20the%20features.-,Sharing%20a%20device%20across%20platforms,device%20you%20want%20to%20share.), but may have been removed in recent releases. (or moved?) <!-- stop here -->

**On the Google Home app side:**
4. Open the **Google Home** app
5. Tap **+** → **Set up device** → **Add different way**
6. Look for `eve weather` and enter the pairing code manually (no need to include dashes)
7. Google Home commissions the device onto its own fabric via the Nest Hub
8. Verify: check climate data in the Google Home app 

Tested and OK

> Reference: [Google support — Set up, manage, and control Matter-enabled devices](https://support.google.com/googlenest/answer/13127223)

After this, the Eve Weather has **three fabrics**:

| Fabric | Controller | Border router used | How added |
|--------|-----------|-------------------|-----------|
| 1 | Home Assistant | SLZB OTBR | Step 7 — initial pairing |
| 2 | Apple Home | SLZB OTBR (or Apple TV if present) | Via the Eve app (see above) |
| 3 | Google Home | Google Nest Hub | Manually via "Share device" in HA + Google Home app |

**What you see in the Apple Home app** (device settings → connected services) — requires Fabric 2 to be added first, i.e. the Eve app step above must be done:
- **Apple Home**, **Google LLC**, and **Home Assistant** are all listed as connected services
- The manufacturer shows as **Eve** with a link to the Eve app
- Automations become available once the Apple TV is on and acting as home hub

> **Note on setup order:** We chose HA as the primary controller (Step 7) and added Apple Home and Google Home as secondary fabrics afterward. We could equally have paired to Apple Home first (via a HomePod/Apple TV as the primary Thread border router) or to Google Home first (via the Nest Hub) — see [Alternative flows](#alternative-flows-not-tested-and-will-not). The end result is the same multi-fabric setup regardless of order. What is always required is **a Thread border router** — whether that is the SLZB OTBR, a HomePod/Apple TV, or a Google Nest Hub — because no phone has a Thread radio and the device cannot be reached without one.


Same apply for [Alexa](#how-alexa-works-with-hue-bulbs-all-generations)

#### Architecture with all fabrics and border routers



```
┌──────────────────────────────────────────────────────────────────────────┐
│                         IP Network (Wi-Fi/Ethernet)                       │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────┐    ┌───────────────┐    ┌────────────────────────┐    │
│  │ Home Assistant│    │  Apple Home   │    │     Google Home        │    │
│  │ (Matter Srv) │    │  (iPhone)     │    │  (phone / Nest Hub)    │    │
│  │              │    │               │    │                        │    │
│  │  Fabric 1    │    │  Fabric 2     │    │     Fabric 3           │    │
│  └──────┬───────┘    └───┬───────┬───┘    └───────────┬────────────┘    │
│         │                │       │                    │                  │
│         │  local(TV off) │       │ local(TV on)/remote│                  │
│         │                │       │                    │                  │
│         ▼                ▼       ▼                    ▼                  │
│  ┌────────────────────────┐  ┌────────────────┐  ┌────────────────────┐ │
│  │      SLZB OTBR         │  │ HomePod /      │  │  Google Nest Hub   │ │
│  │ (Thread Border Router) │  │ Apple TV       │  │ (Thread Border     │ │
│  │      Radio 1           │  │ (Thread BR +   │  │  Router)           │ │
│  │                        │  │  Home Hub for  │  │                    │ │
│  │                        │  │  remote access)│  │                    │ │
│  └───────────┬────────────┘  └───────┬────────┘  └─────────┬──────────┘ │
│              │                       │                      │            │
└──────────────┼───────────────────────┼──────────────────────┼────────────┘
               │                       │                      │
               ▼                       ▼                      ▼
┌──────────────────────────────────────────────────────────────────────────┐
│            Thread Network (shared via Step 4 credential sharing)          │
│                                                                          │
│                         ┌────────────────┐                               │
│                         │  Eve Weather   │                               │
│                         │ (Thread device)│                               │
│                         └────────────────┘                               │
└──────────────────────────────────────────────────────────────────────────┘

(a) Local access — Apple Home, Apple TV off:
  iPhone ──IP──→ SLZB OTBR ──Thread──→ Eve Weather

(b) Remote access — Apple Home, no Apple TV (no home hub):
  ❌ Not possible — Apple requires a home hub for remote relay; SLZB OTBR cannot serve as Apple’s remote relay

(c) Local access — Apple Home, Apple TV on:
  iPhone ──IP──→ HomePod/Apple TV ──Thread──→ Eve Weather

(d) Remote access — Apple Home (requires Apple TV as home hub):
  iPhone ──Internet──→ Apple servers ──→ HomePod/Apple TV ──Thread──→ Eve Weather

(e) Local access — Home Assistant (always via SLZB OTBR):
  HA Matter Server ──IP──→ SLZB OTBR ──Thread──→ Eve Weather

(f) Remote access — Home Assistant via Nabu Casa:
  iPhone ──Internet──→ HA (Nabu Casa relay) ──IP──→ SLZB OTBR ──Thread──→ Eve Weather

(g) Remote access — Home Assistant via NAT/VPN:
  Phone ──Internet──→ port forward / VPN ──→ HA ──IP──→ SLZB OTBR ──Thread──→ Eve Weather

(h) Google Home access — local (direct via Nest Hub, same Wi-Fi):
  Google Home app ──IP──→ Nest Hub ──Thread──→ Eve Weather

(i) Google Home access — remote (via Google servers):
  Google Home app ──Internet──→ Google servers ──→ Nest Hub ──Thread──→ Eve Weather

(j) Alexa access — local (Echo with Thread BR, same Wi-Fi):
  Alexa app ──IP──→ Echo (Thread BR) ──Thread──→ Eve Weather

(k) Alexa access — remote (via Amazon servers):
  Alexa ──Internet──→ Amazon servers ──→ Echo (Thread BR) ──Thread──→ Eve Weather
```

All controllers reach the same Eve Weather over the **same Thread network**. The SLZB OTBR, HomePod/Apple TV, and Nest Hub are all border routers on that mesh (thanks to Step 4 credential sharing). Each controller has its own fabric (its own authorization keys), but the device only needs one Thread radio connection.

> **Note:** Apple border routers (HomePod/Apple TV) are known to block or filter mDNS traffic, which can prevent HA from discovering and communicating with Thread devices — including for OTA firmware updates that HA initiates. This doesn't affect Eve devices specifically (Eve firmware updates come through the Eve app via Apple's fabric), but it matters for devices where HA is the only controller handling OTA (e.g. IKEA devices paired only to HA). In any case, with the SLZB OTBR as the primary border router, HA has its own direct path to the Thread mesh and doesn't depend on Apple's infrastructure. The SLZB OTBR remains the best option for a fully local, vendor-independent setup.


#### Remote access (away from local network)

In our setup (HA as primary controller, SLZB OTBR as primary border router):

> - **Eve app / Apple Home with a HomePod/Apple TV at home:** Eve app → Apple servers (cloud) → HomePod/Apple TV (Thread border router on your local network) → Thread mesh (802.15.4 radio, same network as SLZB OTBR thanks to Step 4 credential sharing) → Eve Weather. Works from anywhere.

> - **Eve app / Apple Home without a HomePod/Apple TV:** Cannot reach the device remotely. The SLZB OTBR is on the local network but Apple's framework can't use it as a remote relay — only Apple's own home hubs support remote access.

> - **Home Assistant (via Nabu Casa or VPN or port fw), no EVE app here** Works from anywhere — your phone connects to the HA web interface remotely (Nabu Casa provides a cloud relay, VPN puts you back on your home network). HA's Matter Server runs locally and talks to the SLZB OTBR over the local network regardless of where your phone is. No Apple home hub needed: see https://github.com/scoulomb/home-assistant/tree/main/2025-new-gen-setup/external-access

> - **Google Home (via Nest Hub):** Google Home app → Google servers (cloud) → Nest Hub (Thread border router on your local network) → Thread mesh → Eve Weather. Works from anywhere — no additional setup needed beyond having the Nest Hub plugged in and connected.

#### Alternative flows (not tested, and will not)

#### General

> **Alternative flow — Nest Hub as primary controller:**
>
> Instead of pairing to HA first, you could pair the Eve Weather to Google Home first (via the Nest Hub), then share it with HA:
>
> 1. Factory reset the Eve Weather
> 2. In the **Google Home** app: tap **+** → **Set up device** → **New device** → scan the device's original QR code (printed on the device)
> 3. Google Home commissions the device onto its fabric via the Nest Hub — the device joins the Nest Hub's Thread network
> 4. In the Google Home app: go to the device → **Settings** (⚙️) → **Linked Matter apps & services** → **Link apps or services** → select **Home Assistant**
> 5. Google Home generates a new **share code / QR code** for HA to commission onto a second fabric
> 6. In the HA Companion App: go to **Settings → Devices & Services → + Add Integration → Matter → Add Matter device** → scan the QR code from Google Home
> 7. HA commissions the device onto its own fabric
>
> In this case, [Step 4](#step-4--configure-thread-integration) credential sharing is still required for HA's SLZB OTBR to reach the device on the same Thread network as the Nest Hub. The end result is the same multi-fabric setup — just with the primary/secondary roles reversed.
>
> Not tested in this setup.

> **Alternative flow — Apple Home (HomePod/Apple TV) as primary controller:**

> 1. Open the **Eve app** on your iPhone
> 2. Tap **Add Accessory** → grant access to your home → tap **More options**
> 3. The Eve Weather appears listed twice — select it under **Other Matter Accessories** (avoids re-entering the pairing code)
> 4. The Eve app commissions the device onto Apple's HomeKit/Matter fabric — it appears in Apple Home automatically
>
> [Step 4](#step-4--configure-thread-integration) credential sharing is still required so the SLZB OTBR is on the same Thread network as the Apple TV (needed for local/remote Apple Home access when the Apple TV is plugged in). The result is the same two-fabric state: HA (Fabric 1) + Apple Home via Eve app (Fabric 2).
>

When adding the device to HA as a secondary controller, select **Yes, it's already in use** — HA will then ask for a sharing pairing code (the one generated by the primary controller/fabric, not the original code printed on the device). Thread credential sharing ([Step 4](#step-4--configure-thread-integration)) — i.e. what the SLZB OTBR did in Step 4 — also ensures the SLZB OTBR joins the same Thread network as the primary controller's border router. The sharing must happen on **both sides**, sequentially through the phone as intermediary: the primary controller's border router shares its Thread credentials with the phone first (Apple TV does this automatically via iOS; Nest Hub via the Google Home app (Android or iOS)), then Step 4's "Use router for Android + iOS credentials" makes the SLZB OTBR receive those credentials from the phone and join the same mesh.

We could also par directly via Apple home app but lose eve app.


## Hue devices

Hue bulbs have shipped with three different radio sets over time, so "generation" is ambiguous. What actually matters for this setup is **which radios a bulb has** — and specifically whether it has **Thread**. Bluetooth never mattered for Hue/HA routing; it only ever enabled app-only control of a single bulb without a bridge.

| Era | Radios | What it means here |
|-----|--------|--------------------|
| Pre-2019 | Zigbee only | Needs a bridge (or Z2M) for any control |
| Mid-2019 → 2025 | Zigbee **+ Bluetooth** | Bluetooth = app-only control without a bridge; still **Zigbee** for Hue Bridge / HA |
| Late 2025 → | Zigbee + Bluetooth **+ Thread** | Can do **Matter-over-Thread** directly — see below |

Sources: [Wikipedia — Philips Hue](https://en.wikipedia.org/wiki/Philips_Hue), [Signify 2019 Bluetooth launch](https://www.signify.com/en-us/our-company/news/press-releases/2019/20190627-signify-launches-philips-hue-with-bluetooth).


### Zigbee bulbs (everything before late 2025)

> **Note:** Whether or not a bulb also has Bluetooth, all pre-2025 Hue devices are **Zigbee** for our purposes — they have no Thread radio and no native Matter. (Bluetooth only lets the Hue app talk to one bulb directly; it can't join HA's Zigbee or Thread mesh.)

The Hue Bridge can expose these Zigbee devices to Matter controllers via **Matter bridging**, but we don't use that path here. The [native HA Hue integration](https://www.home-assistant.io/integrations/hue/) talks to the bridge directly and offers richer features (scenes, dynamic scenes, effects, entertainment zones).

To skip the bridge entirely, Hue devices (dimmer switches, motion sensors, bulbs) can be paired directly to [Z2M on Radio 2](#notes) — see [slzb-zigbee.md](slzb-zigbee.md).

> **Note — Hue Smart Plug:** the Hue Smart Plug is **Zigbee + Bluetooth** (no Thread, no native Matter), so it behaves exactly like the Zigbee bulbs above. Bluetooth is only for app-only control of the plug without a bridge; for Hue/HA it runs over Zigbee. Use it via the Hue Bridge (optionally Matter-bridged over IP) or pair it directly to [Z2M on Radio 2](#notes). There is no Thread/Matter-over-Thread Hue plug. ([product page](https://www.philips-hue.com/en-gb/p/hue-smart-plug/8719514342323))

> **Note — Matter transports:** Matter can run over different links. The Hue Bridge bridges its Zigbee devices to Matter **over IP** (Ethernet on the standard square Bridge V2; Bridge Pro adds Wi-Fi; the old round v1 Bridge never got Matter). By contrast, the [second-generation IKEA devices](#second-generation-of-ikea-devices) used here are **Matter-over-Thread**. See [Netatmo's Matter guide](https://www.netatmo.com/en-eu/smart-home-guide/matter-standard-smart-home) for an overview.


### Thread-capable bulbs (late 2025 onward)

> **Note (future):** Newer Hue bulbs ship with a **Thread** radio alongside Zigbee and Bluetooth.

Today you must choose **one** protocol at setup — Zigbee (via the Hue Bridge) **or** Matter-over-Thread (direct to a Thread border router).

Signify and Silicon Labs have announced **concurrent multiprotocol (CMP)**: a software update due later in 2026 will let a single bulb run **Zigbee and Matter-over-Thread simultaneously**, so a bulb can stay on the Hue Bridge *and* expose a direct Matter-over-Thread connection at the same time. See [Hueblog](https://hueblog.com/2026/06/23/hue-bulbs-will-soon-connect-simultaneously-via-thread-and-zigbee/) and [The Verge](https://www.theverge.com/tech/955767/philips-hue-thread-matter-zigbee-update-silicon-labs).

For these bulbs we therefore have three options:

1. **Hue Bridge (Zigbee)** — same as the [older Zigbee bulbs](#zigbee-bulbs-everything-before-late-2025) above - Native or with optional Matter bridging over IP if you want to expose them to other Matter controllers.
2. **Z2M on Radio 2 (Zigbee)** — same as the [older Zigbee bulbs](#zigbee-bulbs-everything-before-late-2025) above - paired directly, bypassing the Hue Bridge (see [slzb-zigbee.md](slzb-zigbee.md)).
3. **Matter-over-Thread** — paired directly to our SLZB OTBR (Radio 1) or any other Thread border router, exactly like the [second-generation IKEA devices](#second-generation-of-ikea-devices). The bulb becomes a Matter-over-Thread device.

> See [How Alexa works with Hue bulbs](#how-alexa-works-with-hue-bulbs-all-generations) for the Alexa access path for each of these three options, plus two bonus paths (Echo built-in Zigbee hub, Echo as Thread border router).

> **Important — the Hue Bridge is not a Thread border router:** Both the standard Hue Bridge and the newer **Bridge Pro** connect to lights over **Zigbee**, and bridge them to Matter over IP (the Bridge Pro adds Wi-Fi/bluetooth for its own uplink to your router, plus the same IP-based Matter bridging as the standard Bridge). Neither bridge acts as a **Thread border router**: a Thread-capable Hue bulb does **not** join the Hue Bridge over Thread. Its Matter-over-Thread connection goes to a *separate* Thread border router — our SLZB OTBR (Radio 1), or an Apple/Google/Amazon/Nanoleaf hub.
>
> The official [spec sheet](https://www.philips-hue.com/fr-fr/p/hue-bridge-pro/8720169155114) confirms that.

Reportedly Thread-capable models include the Hue Essential GU10/E27, current-gen E27, E12/E14 candle, and Hue Slim recessed, with more to follow (per [Hueblog](https://hueblog.com/2026/06/23/hue-bulbs-will-soon-connect-simultaneously-via-thread-and-zigbee/)).

> **Don't rely on the "Matter" logo to spot Thread bulbs:** *every* Hue bulb "works with Matter" — the older ones only via the bridge (Matter bridging over IP). So a Matter logo on the box says nothing about whether the bulb has a built-in **Thread** radio. To get a bulb that can do **Matter-over-Thread directly (no bridge)**, confirm explicit **Thread** support in the product specs — or check it's one of the new Thread-capable models listed above — rather than trusting the Matter badge alone.

### Hue Bridge generations

The bridge itself has gone through three hardware generations. Only the square v2 and the Bridge Pro matter today; both are **Zigbee** hubs that bridge to Matter over IP (neither is a Thread border router — see the note above).

| Generation | Shape | Released | Matter | Network uplink | Status |
|------------|-------|----------|--------|----------------|--------|
| **v1** | Round | 2012 | ❌ never | Ethernet only | **Ethernet + Zigbee only — no Bluetooth, no Wi-Fi.** End of support since 30 Apr 2020 — local control only, no updates/remote ([Hue dev blog](https://developers.meethue.com/important-news-about-bridge-v1/)) |
| **v2** | Square | 2015 | ✅ via free software update | Ethernet only | **Ethernet + Zigbee only — no Bluetooth, no Wi-Fi.** Also added HomeKit; even 7-year-old units got the Matter update |
| **Bridge Pro** | Square (larger) | 2025 | ✅ (via the bridge) | **Ethernet + Wi-Fi + Bluetooth + Zigbee — no Thread in the hub (only the bulbs can be Thread)** | First bridge with **Bluetooth + Wi-Fi**. "Hue Chip Pro", ~150 lights / 50 accessories, MotionAware ([spec sheet](https://www.philips-hue.com/fr-fr/p/hue-bridge-pro/8720169155114)) |

> **Note — the Bridge Pro's Bluetooth/Wi-Fi (new with this model):** the v1 and v2 bridges connect only over **Ethernet** and have no Bluetooth or Wi-Fi (Bluetooth on Hue was a *bulb/plug* feature from 2019, for bridge-free app control — not a bridge feature). The Bridge Pro is the first to add both, and its official [spec sheet](https://www.philips-hue.com/fr-fr/p/hue-bridge-pro/8720169155114) lists its protocols as **Bluetooth + Zigbee*** (compatibility) (no Thread; Matter is "via the bridge"). Bluetooth is for **setup**, not for running your lights — because the Bridge Pro can join the network over Wi-Fi instead of Ethernet, the Hue app uses Bluetooth during onboarding to hand the bridge its Wi-Fi credentials and complete guided setup. Day-to-day, lights still run over **Zigbee**. The absence of a Thread radio also confirms the Bridge Pro is **not** a Thread border router.<!-- assume OK -->

> **Note:** If you want Hue devices in Home Assistant via the native [Hue integration](https://www.home-assistant.io/integrations/hue/), you need a **v2 or Bridge Pro** (the v1 round bridge is out of support and has no Matter). Or skip the bridge entirely and pair devices to [Z2M on Radio 2](#notes).

> **Footnote — take Hue's roadmap statements with a grain of salt:** back in 2022, Hue's Head of Technology George Yianni said the company had no plans to build Thread bulbs — interview titled ["We don't have plans to build Thread light bulbs"](https://matter-smarthome.de/en/interview/we-dont-have-plans-to-build-thread-light-bulbs/). He hedged it ("I don't say never... very much a wait-and-see approach"), arguing that a bridge would still be needed as the system's local intelligence and that Thread at scale was unproven. By late 2025 they shipped Thread bulbs anyway — so treat any "no plans" / "coming later" claims (including the CMP update above) as subject to change.

<!-- recent e14 june 26 no thread written in box -->
<!-- OK CCL -->


#### How Alexa works with Hue bulbs (all generations)


The Alexa access path mirrors each of the three options above. Bulb generation compatibility is noted for each path — refer to the [era table](#hue-devices) above (Pre-2019 = Zigbee only; Mid-2019→2025 = Zigbee+Bluetooth; Late 2025→ = Zigbee+Bluetooth+Thread).



Complete list [here](#thread-capable-bulbs-late-2025-onward) with **(Bonus)**

1. **Via Hue Bridge (Zigbee)** — ✅ all generations (any Hue bulb can join the Hue Bridge over Zigbee), recommended:
   - **Cloud skill (classic/native):** The Alexa–Hue skill links Hue's cloud to Alexa. Flow: Alexa → Hue cloud → Bridge → Zigbee → bulb. Works with all Echo devices, but depends on both cloud services being up.
   - **Matter over IP (local, v2/Pro bridge):** The Bridge exposes all its Zigbee bulbs as a single Matter bridge on your LAN. Alexa discovers and controls them locally via Matter — no cloud hop required.
   - **(Bonus) Echo built-in Zigbee hub** — ✅ all generations (any Zigbee bulb). Echo Plus and 4th-gen Echo have a built-in Zigbee radio and can pair directly with any standard Zigbee device (Hue bulbs, IKEA, Sengled, etc.) — no Hue Bridge needed at all. Not Hue-specific. Hue-specific features (scenes, effects, entertainment zones) are not available this way; you get basic on/off/dim control only.

2. **Via Z2M on Radio 2 (Zigbee)** — ✅ all generations (all Hue bulbs are Zigbee). No native Alexa path — Alexa reaches these devices through Home Assistant (Nabu Casa cloud relay or local Alexa integration): Alexa → HA → Z2M → Zigbee → bulb.

3. **Via Matter-over-Thread** — ✅ late 2025→ only (requires a Thread radio in the bulb). If HA is already the primary controller, Alexa joins as a **secondary fabric** (HA generates a share code/QR code → Alexa commissions its own fabric, same flow as [adding Google Home](#adding-eve-weather-to-google-home-via-nest-hub-secondary)). Depends on your Echo device:
   - **(Bonus) Echo with Thread border router** (e.g. Echo 4th gen+, Echo Hub): Alexa commissions its fabric via its own Thread border router. The Echo must be on the same Thread network as the SLZB OTBR (credential sharing required, same commissioning as [Google Home](#adding-more-controllers-eg-google-home-with-nest-hub-secondary), requires [Step 4](#step-4--configure-thread-integration)). Control is: Alexa (can be remote) → Echo (as Thread BR) → Thread → bulb. No Hue Bridge needed.

     > **Alternative:** Alexa can also be the **primary** fabric — pair the bulb to Alexa first (via the Echo), then share it to HA as a secondary fabric, analogous to the [alternative flows](#alternative-flows-not-tested-and-will-not) described for Google Home and Apple Home.
   - **Echo without Thread:** no direct path to the bulb. Reach it through HA (Nabu Casa/VPN) → SLZB OTBR → Thread → bulb, same as option 2.


-----
### SwitchBot Curtain

The SwitchBot Curtain motor is a **Bluetooth** device — it has no Zigbee, Thread, or Wi-Fi radio of its own. This makes it structurally similar to the pre-2025 Hue bulbs: it needs a hub to reach any smart-home platform.

| Path | Hub needed | What it provides |
|------|-----------|-----------------|
| **Bluetooth only** | ❌ no hub | App-only control (SwitchBot app on your phone, short range) — same as Hue Bluetooth-only mode |
| **SwitchBot Hub (Hub 2 / Hub Mini Matter)** | ✅ yes | The Hub bridges the Bluetooth device to your LAN. Two local paths, one cloud path — mirroring exactly what the Hue Bridge offers: **①  Native HA integration** ([`switchbot`](https://www.home-assistant.io/integrations/switchbot/)): HA talks directly to the hub's local API — no Matter, no cloud. **② Matter over IP** *(Hub 2 / Hub Mini Matter Edition only — not the older Hub Mini)*: the Hub exposes all paired devices as a Matter bridge on your LAN; any Matter controller (HA, Alexa, Apple Home, Google Home) can discover and control them locally — same as the Hue Bridge's Matter bridging. **③ Cloud integration** ([`switchbot_cloud`](https://www.home-assistant.io/integrations/switchbot_cloud/)): HA calls the SwitchBot cloud API (token + secret from the app → **Profiles → Preferences → About → Developer Options**); cloud relays to the hub; hub forwards over Bluetooth locally |
| **HA native Bluetooth integration** | ❌ no hub | HA talks **directly to the Curtain over Bluetooth** using the [SwitchBot BLE integration](https://www.home-assistant.io/integrations/switchbot/). No hub, no cloud — fully local. Requires a Bluetooth adapter reachable by HA (built-in on Raspberry Pi, or a USB BT dongle). Range is limited to Bluetooth range from the HA host. How it works: HA's Bluetooth stack passively scans BLE advertisements to read the curtain's state (position, battery); for commands (open/close/set position), HA actively connects to the device and sends SwitchBot's proprietary BLE protocol directly |

> **The SwitchBot Hub is to the Curtain what the Hue Bridge is to Hue bulbs:** both are Bluetooth/Zigbee-to-Matter-IP bridges. Neither the Curtain nor the Hub has a Thread radio, so Matter-over-Thread is not applicable here — Matter runs over IP only (via the Hub on your LAN).

> **Note:** The Hub 2 and Hub Mini Matter Edition both support Matter bridging. The older Hub Mini (non-Matter) does not expose devices as Matter — it only enables cloud control and IR blasting.

<!-- ccl switch bot -->



<!-- here-->

## Local and Remote access, Home Assistant vs Hue app, remote access connection direction

This section combines [Matter](./slzb-matter.md) and [Zigbee](./slzb-zigbee.md).

See [communication protocol](../communication-protocol.md)

Comparing the three Hue bulb access paths from [Thread-capable bulbs (late 2025 onward)](#thread-capable-bulbs-late-2025-onward) (options 1, 2, 3 to connect a bulb) and linking them to [Architecture with all fabrics and border routers](#architecture-with-all-fabrics-and-border-routers) (which details option 3) in terms of remote access flow and socket direction (see `External-IP-TCP-socket-establishment-direction-and-message-flow-direction.md`)<!-- stop link here-->:

| Path | Local access flow | Remote access flow | Remote socket direction | Diagram ref. |
|------|------------------|--------------------|------------------------|---------------|
| **1. Hue Bridge (Zigbee) — Hue app** | Hue app → Hue Bridge (local API/mDNS) → Zigbee → bulb *(direct, no cloud)* | Hue app → Hue cloud → Hue Bridge → Zigbee → bulb | Outbound only — Hue Bridge keeps outbound connection to Hue cloud | — |
| **1. Hue Bridge (Zigbee) — Alexa cloud skill** | Same as remote — Alexa always routes via cloud even locally | Alexa → Hue cloud → Hue Bridge → Zigbee → bulb | Outbound only | — |
| **1. Hue Bridge (Zigbee) — Google Home cloud skill (pre-Matter)** | Same as remote — Google always routed via cloud even locally (before Matter) | Google Home → Google servers → Hue cloud → Hue Bridge → Zigbee → bulb | Outbound only | — |
| **1. Hue Bridge (Zigbee) — HA via Nabu Casa** | HA → Hue Bridge local API → Zigbee → bulb *(direct)* | HA app → Nabu Casa ↔ HA → Hue Bridge → Zigbee → bulb | Outbound (Nabu Casa relay) | — |
| **1. Hue Bridge (Zigbee) — HA via NAT/VPN** | HA → Hue Bridge local API → Zigbee → bulb *(direct)* | Phone → port forward / VPN → HA → Hue Bridge → Zigbee → bulb — see [external access](https://github.com/scoulomb/home-assistant/tree/main/2025-new-gen-setup/external-access) | **Inbound** port needed (port forward) or VPN tunnel | — |
| **1. Hue Bridge (Zigbee) — Matter (IP) consumer e.g. Apple Home** ¹ | Any Matter controller (Apple Home, Google Home, Alexa, HA…) → Hue Bridge (Matter/IP) → Zigbee → bulb *(direct, local)* | e.g. Apple app → Apple servers → Apple TV/HomePod → Hue Bridge (Matter/IP) → Zigbee → bulb | Outbound only (depends on controller — Apple TV/HomePod, Nest Hub, Echo, etc.) | — |
| **2. Z2M on Radio 2 (Zigbee) — HA via Nabu Casa** | HA → Z2M → Zigbee → bulb *(direct)* | HA app → Nabu Casa ↔ HA → Z2M → Zigbee → bulb | Outbound (Nabu Casa relay) | — |
| **2. Z2M on Radio 2 (Zigbee) — HA via NAT/VPN** | HA → Z2M → Zigbee → bulb *(direct)* | Phone → port forward / VPN → HA → Z2M → Zigbee → bulb | **Inbound** port needed or VPN tunnel | — |
| **3. Matter-over-Thread — Apple Home, no Apple TV** | iPhone → Wi-Fi → SLZB OTBR (Thread BR) → Thread → bulb | ❌ Not possible — Apple requires a home hub for remote relay | N/A | local: **(a)**, remote: **(b)** |
| **3. Matter-over-Thread — Apple Home + Apple TV** | iPhone → Wi-Fi → Apple TV (Thread BR) → Thread → bulb | Apple app → Apple servers → Apple TV → Thread → bulb | Outbound only — Apple TV keeps outbound connection to Apple servers | local: **(c)**, remote: **(d)** |
| **3. Matter-over-Thread — HA (local, always direct)** | HA Matter Server → SLZB OTBR → Thread → bulb *(always direct, no cloud)* | N/A — HA is always local; remote access is handled by the HA web UI (Nabu Casa/VPN), not the Matter path | N/A | local: **(e)**, remote: N/A |
| **3. Matter-over-Thread — HA via Nabu Casa** | HA → SLZB OTBR → Thread → bulb *(direct)* | HA app → Nabu Casa ↔ HA → SLZB OTBR → Thread → bulb | Outbound (Nabu Casa relay) | local: **(e)**, remote: **(f)** |
| **3. Matter-over-Thread — HA via NAT/VPN** | HA → SLZB OTBR → Thread → bulb *(direct)* | Phone → port forward / VPN → HA → SLZB OTBR → Thread → bulb | **Inbound** port needed or VPN tunnel | local: **(e)**, remote: **(g)** |
| **3. Matter-over-Thread — Google Home + Nest Hub** | Google Home app → Nest Hub (local) → Thread → bulb *(local control when on same Wi-Fi)* | Google app → Google servers → Nest Hub → Thread → bulb | Outbound only — Nest Hub keeps outbound connection to Google servers | local: **(h)**, remote: **(i)** |
| **3. Matter-over-Thread — Alexa + Echo (Thread BR)** | Alexa app → Echo (local, Thread BR) → Thread → bulb *(local control when on same Wi-Fi)* | Alexa → Amazon servers → Echo (Thread BR) → Thread → bulb | Outbound only — Echo keeps outbound connection to Amazon servers | local: **(j)**, remote: **(k)** |

> **Note:** "3. Matter-over-Thread — Apple Home + Apple TV" is preferred over "3. Matter-over-Thread — Apple Home, no Apple TV" if available. If no OTBR is present, the Apple TV is needed even for local control on older iPhones (pre-15 Pro) which have no Thread radio and need *some* border router to reach the Thread mesh. However, iPhone 15 Pro/Pro Max and the entire iPhone 16 line (except 16e) **do** have a built-in Thread radio — so these phones can reach Thread devices directly for on-demand local control without a separate border router. Apple still requires a home hub (Apple TV / HomePod) for automations, remote access, and persistent Thread BR functionality (the phone sleeps, leaves the house, etc.). This is not a double commissioning — iPhone and Apple TV share the **same Apple Home fabric**; Apple syncs Thread network credentials across all home devices via iCloud, so both act as border routers on the same Thread mesh (same concept as [Step 4](#step-4--configure-thread-integration) Thread credential sharing between BRs, but here within the same fabric rather than across different fabrics). Apple's framework dynamically picks which BR handles each command (iPhone if awake and local, Apple TV otherwise).

> For Hue device we use 1 except:
> ¹ This path was not used in our setup — Hue equipment was not added to Apple Home (or any other Matter controller) via the bridge's Matter (IP) bridging.
> We did not use 2. Z2M AND 3. Thread for Hue Ligths.

> **Note on Google Home pre-Matter vs Matter:** Before Matter, Google Home controlled Hue lights via the same cloud-to-cloud pattern as Alexa (Google servers → Hue cloud → Hue Bridge). With Matter (IP), Google Home can now control Hue lights locally via the Nest Hub acting as a Matter controller on the LAN — bypassing both cloud services entirely. The same applies to Alexa with Echo devices that support Matter.
<!-- wanted to detail what we use but use almost everythng so stop here -->

> For Ikea Zigbee device, ZS06 and other we use 2.

> I did not subscribe to Nabu Casa but setup ready.

> The table above also applies to Eve Matter and Ikea Matter devices — for the Eve Weather, we used option **3** (Matter-over-Thread): paired to [HA first](#step-7--add-a-matter-device-thread), then added [Apple Home (with Eve app but wihtout possible as mentioned)](#adding-the-eve-app-firmware-updates--history) and [Google Home](#adding-eve-weather-to-google-home-via-nest-hub-secondary) as secondary fabrics (google home not kep as missing feature in HA now), as described in the [sections above](#adding-more-controllers-eg-google-home-with-nest-hub-secondary). For Ikea device same apply except no Eve app (we have to pair apple home fabric via apple home app <!-- we will not test Apple home and Google additional fabric for Ikea devices -->))

> **Key takeaway:** All vendor cloud paths (Hue, Apple, Google) require only outbound connections from local devices — no port forwarding needed. HA via Nabu Casa also requires no inbound port forwarding, but uses a bidirectional relay (HA maintains a persistent outbound WebSocket to Nabu Casa; the phone connects through it). HA via direct port forwarding or VPN is the only option that opens an inbound port on your router.

> **Note:** In http://homeassistant.local:8123/config/dashboard → **Matter** you can see paired devices and the active Thread border routers (e.g. `ha-thread-xxxx`, `Home Assistant OpenThread Border Route`).

**Note**: Throughout this doc, "plugged in" for Apple TV means connected to power (it works in standby). When the Apple TV becomes available as a home hub, the Home app on iPhone receives a notification — but only after it has been seen for the first time (i.e., Apple TV powered on and Home app opened as done above).<!-- also when plug off apple TV -->
<!-- do not detail more -->

### Appendix — Thread device roles

Thread defines several roles within the mesh network:

| Role | What it does | Example in our setup |
|------|-------------|----------------------|
| **Border Router (BR)** | Bridges Thread mesh ↔ IP network (Wi-Fi/Ethernet) | SLZB OTBR, Apple TV, HomePod Mini, Nest Hub, Echo 4th gen, iPhone 15 Pro+ |
| **Leader** | Elected router that manages the network (assigns router IDs, distributes network data). Only one at a time, auto-elected | Any router can become leader (often the BR) |
| **Router** | Forwards packets within the mesh, extends range. Always powered on | Mains-powered devices (Hue Thread bulbs, smart plugs) |
| **REED** (Router-Eligible End Device) | Acts as end device but can self-promote to router if needed | Mains-powered devices not yet promoted |
| **End Device (SED/MED)** | Leaf node — sends/receives its own data only, doesn't forward. Can sleep to save power | Eve Weather, MYGGBETT (battery sensors) |
| **Commissioner** | Authenticates and authorizes new devices to join (temporary role during pairing) | Your phone during Step 7 |

```
Border Router (bridges to IP)  ←── also a Router + can be Leader
    │
    ├── Router (forwards mesh traffic, always-on, e.g. Hue Thread bulb)
    │       │
    │       └── End Device (sleepy sensor, e.g. Eve Weather)
    │
    └── Router
            │
            └── End Device
```

Key points:
- A BR is always also a Router (and can be the Leader). Multiple BRs can coexist on the same mesh (redundancy) — which is exactly what our setup does with SLZB + Apple TV + Nest Hub
- Routers form the mesh backbone (max 32 per network). Mains-powered Thread devices (like Hue bulbs) typically act as routers, extending the mesh for other devices
- End Devices (like Eve Weather) are battery-powered, sleep most of the time, and always communicate through their parent router
- The SLZB mode page ([Step 1](#step-1--flash-the-radio-to-matter-over-thread-mode)) offers **Zigbee Router** mode — which is a mesh extender (forwards packets, no coordination). The Thread equivalent would be a plain Router (no IP bridging). In our setup the SLZB always runs as a **Border Router** because it's Ethernet-connected with the OTBR add-on — the whole point is bridging Thread ↔ IP. The Zigbee Router/Coordinator distinction maps to Thread roles: Zigbee Coordinator ≈ Border Router (central node bridging to IP), Zigbee Router ≈ Router (extends the mesh, forwards packets)

<!--was in ppt iotmess too -->

## Other alternative

### Tuya devices via Wi-Fi and Zigbee gateway as alternatives

1. **Wi-Fi + Tuya app + HA integration:** pair the device directly in the Tuya app, then expose it to HA via the [Tuya integration](https://www.home-assistant.io/integrations/tuya/). Example: a Wi-Fi IR blaster such as the [Tuya Smart WLAN IR](https://www.amazon.fr/dp/B07MGR1YJX) — no Zigbee coordinator needed, but requires cloud connectivity.
2. **Tuya Zigbee gateway + ZS06 + Tuya integration:** pair a Zigbee IR blaster (e.g. ZS06) to a Tuya Zigbee gateway instead of the SLZB, then expose all paired devices to HA via the [Tuya integration](https://www.home-assistant.io/integrations/tuya/). This avoids Z2M but still requires the Tuya cloud for the HA integration. A local alternative is the [Tuya API](https://github.com/scoulomb/home-assistant/tree/main/Tuya-IR-controller).

### IKEA

Similarly, for IKEA devices we could use the TRÅDFRI gateway or Dirigera hub with HA. These are two different products:

| | **TRÅDFRI Gateway** | **DIRIGERA Hub** |
|---|---|---|
| **Released** | ~2017 | 2022 |
| **Status** | Legacy (still supported, no new features) | Current — IKEA's active hub |
| **Protocols (radio)** | Zigbee only | Zigbee + **Thread** |
| **Matter** | ❌ No | ✅ Yes — both a Matter bridge (exposes Zigbee devices over IP) and a Matter controller (can pair Matter devices from other brands) |
| **Thread border router** | ❌ No | ✅ Yes — supports Thread 1.4 credential sharing |
| **App** | IKEA Home smart 1 (old) | IKEA Home smart (new, redesigned) |
| **Remote access** | ❌ No (local only) | ✅ Yes — "Control Anywhere" feature |
| **HA integration** | ✅ Native [`tradfri`](https://www.home-assistant.io/integrations/tradfri/) integration (local API via CoAP) | ❌ No native HA integration — only usable as a Matter bridge (HA sees devices exposed via Matter over IP) |
| **Local API** | CoAP (used by HA integration + pytradfri) | REST API was available but **discontinued by IKEA** |
| **Device capacity** | ~100 devices | Higher capacity (more memory) |
| **Network uplink** | Ethernet only | Ethernet + Wi-Fi |
| **Future** | Dead-end — IKEA moving all-in on Thread/Matter from 2026 | Actively developed — full range revamp with Matter announced |

Comparing to the [table above](#local-and-remote-access-home-assistant-vs-hue-app-remote-access-connection-direction):

- **Zigbee (TRÅDFRI or Dirigera)** — similar to option **1** (Philips Hue Bridge). Options 1 and the bonus (Echo built-in Zigbee hub) are very close since both use Zigbee, but the TRÅDFRI/Dirigera gateway is closer to option 1 as it is a dedicated vendor hub. The TRÅDFRI gateway has a native HA integration; the Dirigera does not (only Matter bridging over IP).
- **Thread (Dirigera only)** — similar to option **3** (and bonus Echo as Thread BR). The Dirigera is a vendor-specific Thread border router. For Thread this doesn't change much in principle, except that the Dirigera is not as well integrated in HA as OTBR, Alexa (Echo), or Google (Nest Hub):
  - Dirigera supports **Thread 1.4 credential sharing**, but HA OS + OTBR does not support Thread 1.4 yet (only the Docker version does as of mid-2025) — so joining the Dirigera to the same Thread network as HA's OTBR is harder than with Google/Apple/Amazon border routers that use the phone-based credential sharing from [Step 4](#step-4--configure-thread-integration).
  - There is **no native HA integration** for the Dirigera hub (the old TRÅDFRI integration only works with the legacy TRÅDFRI gateway, not Dirigera), and IKEA discontinued their REST API for credential management.

> **Note:** In our setup we don't use either hub — IKEA Zigbee devices go directly to Z2M on Radio 2, and IKEA Matter-over-Thread devices go to HA's OTBR on Radio 1 (see [IKEA Devices](#ikea-devices) above). The TRÅDFRI/Dirigera comparison is included here as an alternative path analogous to the Hue Bridge and Tuya gateway sections.


### Tahoma (Somfy)

The Somfy TaHoma box supports **Zigbee**, **Somfy io** (proprietary bidirectional), and **Somfy RTS** (proprietary unidirectional). It can also control **Philips Hue lights** — not via its own Zigbee radio, but by connecting to the Hue Bridge over the local network API (you press the push-link button on the Hue Bridge to pair, same local LAN discovery mechanism as HA's Hue integration). See [Hue devices](#hue-devices) for more on the Hue Bridge.

We use it with the [HA Overkiz integration](https://www.home-assistant.io/integrations/overkiz/) (formerly Somfy TaHoma integration), which connects to Somfy's cloud to expose all paired devices in HA.

Similar to the Hue Bridge for Zigbee (option **1** in the [table above](#local-and-remote-access-home-assistant-vs-hue-app-remote-access-connection-direction)) — TaHoma is a dedicated vendor hub that bridges its proprietary protocols (io/RTS) and Zigbee devices to HA via the cloud integration.

See [above](#tahoma-somfy)

ETC...

<!-- given parallel well done with table above we are good -->

Also note; osram plug connected to hue hub (otption 1) and not z2m (option 2)
<!-- link meesage lbc and ZLL but do not link more stop, ppt iotmess remved as good recap here -->

## DIY devices — Wi-Fi, Zigbee, and Matter

This section combines [Matter](./slzb-matter.md) and [Zigbee](./slzb-zigbee.md).

See [communication protocol](../communication-protocol.md)

All three radio types can be built as DIY devices using ESP32 variants flashed with [ESPHome](https://esphome.io/):

### DIY Wi-Fi device (ESP32)

Use a standard **ESP32** with ESPHome — fully local, no cloud. Example: a custom IR blaster using the ESPHome `remote_transmitter` component. See [../esp32/README.md](../esp32/README.md) for the wiring and config used in this setup.

> This also shows that the Tuya WLAN IR blaster functionality can be replicated with an ESP32 without any cloud dependency.

### DIY Zigbee device (ESP32-H2 or ESP32-C6)

Use an **ESP32-H2** or **ESP32-C6** flashed with ESPHome's [Zigbee component](https://esphome.io/components/zigbee.html). The device pairs directly into **Z2M on Radio 2** — exactly like any commercial Zigbee device (ZS06, IKEA, Hue, etc.).

### DIY Matter-over-Thread device (ESP32-H2 or ESP32-C6)

Use an **ESP32-H2** or **ESP32-C6** flashed with ESPHome's [Matter component](https://esphome.io/components/matter.html). The device commissions into **HA Matter Server via the SLZB OTBR (Radio 1)** — exactly like the Eve Weather or IKEA MYGGBETT.

### Chip comparison

| | ESP32 (classic) | ESP32-S3 | ESP32-H2 | ESP32-C6 |
|---|---|---|---|---|
| **Radio** | Wi-Fi + BT | Wi-Fi + BT 5 LE | 802.15.4 only | Wi-Fi + 802.15.4 + BT |
| **DIY Wi-Fi** | ✅ | ✅ (more powerful) | ❌ | ✅ |
| **DIY Zigbee** | ❌ | ❌ | ✅ → Z2M Radio 2 | ✅ → Z2M Radio 2 |
| **DIY Matter** | ❌ | ❌ | ✅ → HA Matter Server / Radio 1 | ✅ → HA Matter Server / Radio 1 |
| **ESPHome support** | ✅ full | ✅ full | ✅ (~2024) | ✅ (~2024) |

> **ESP32-S3 vs classic ESP32:** same Wi-Fi + Bluetooth radio profile (no 802.15.4), but more powerful CPU/RAM — useful for heavier ESPHome tasks (voice, camera, display) but not for Zigbee or Matter-over-Thread.


<!-- OK:19 jul 3:20 am fully ccl -->
<!-- 3:36 pm FULLY reccl done -->

<!-- valid OK 3:42pm, doubt but addition OK in prev ci do not check: bd51fa82e9eb46dd0112da82b8bb4b00a4f3c459 OK-->

<!-- 20 jul 2:28am, addition on hue and DIY is OK and concluded OK CONFIRMED-->
<!-- 20 jul 5:42pm, addition ikea and co OK STOP CCL CONFIRMED: check commit cdd4cdb4c07270b8866f0cffbb5bc0cbea7a8751: 20 jul 5:42pm, addition ikea and co OK STOP CCL CONFIRMEDand well consisitent -->
<!-- OK CCL and addition does not invalidate the table it actually validates it -->
<!-- 20 jul 11:45pm: OK RECCL "add idea on apple local without OTBR, and consistent and appendice loc fine OK -->