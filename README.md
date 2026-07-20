# Home Assistant Routines & Dashboard

Content originally in https://github.com/scoulomb/home-assistant/blob/main/2025-new-gen-setup/README.md, moved to this external repo.

## Table of Contents

- **0 — [Gateways Selection & Configuration](./0-gateways-selection-and-configuration/slzb/)**
- **1 — [Configuration](./1-configuration/)**
- **2 — [Dashboards](./2-dashboards/)**

## TODO

- **HiFi Dashboard**: Adjust PR300 volume step (long press causes large jumps)
- **Go to bed scenes**:
  - ~~"Go to Bed"~~ — done: [scene](./1-configuration/scene/readme-go-to-bed.md), [automation](./1-configuration/automation/go-to-bed-automation.yaml), [dashboard](./2-dashboards/global-dashboard/global-dashboard.yaml)
  - ~~"Wake-up"~~ — done: [scene](./1-configuration/scene/wake-up-scene.yaml), [automation](./1-configuration/automation/wake-up-automation.yaml), [dashboard](./2-dashboards/global-dashboard/global-dashboard.yaml)
- Other options:
  - ~~"Play random music"~~ — done: [script](./1-configuration/script/play-random-music-script.yaml), [dashboard](./2-dashboards/global-dashboard/global-dashboard.yaml) (uses [pyscript](./1-configuration/pyscript/heos-music-jukebox-button/play_qobuz_favorites_pyscript.py))
  - ~~"Stop all music"~~ — done: [script](./1-configuration/script/stop-music/stop-music-script.yaml), [dashboard](./2-dashboards/global-dashboard/global-dashboard.yaml)
  - ~~"Cut music plug"~~ — done: [script](./1-configuration/script/stop-music/stop-music-script.yaml), [dashboard](./2-dashboards/global-dashboard/global-dashboard.yaml)
  - ~~"Leave Home"~~ — done: [scene](./1-configuration/scene/readme-leave-home.md), [automation](./1-configuration/automation/leave-home-automation.yaml), [dashboard](./2-dashboards/global-dashboard/global-dashboard.yaml)
  - ~~"Cinema On" / "Cinema Off"~~ — done: [script](./1-configuration/scripts/cinema/cinema-script.yaml), [automation](./1-configuration/automations/cinema-automation.yaml), [dashboard](./2-dashboards/global-dashboard/global-dashboard.yaml)
    - ~~AVR control via HEOS/Denon AVR integration~~ — done: [script](./1-configuration/scripts/heos-avr/heos-avr-scripts.yaml), [dashboard](./2-dashboards/hifi-dashboard/hifi-dashboard.yaml) (replaces IR control)
- **Physical buttons**: rework button assignments (subtypes) for new routines
  - ~~Dimmer switch entrance (global)~~ — done: [play-random-music](./1-configuration/automations/play-random-music-automation.yaml), [stop-music](./1-configuration/automations/stop-music-automation.yaml), [leave-home](./1-configuration/automations/leave-home-automation.yaml) (also added a 2-second delay after plug turn-on for PR300 power-up in [play-random-music-script.yaml](./1-configuration/scripts/play-random-music/play-random-music-script.yaml))
  - TODO: assign remaining buttons
  -  (consider IKEA Zigbee or Matter buttons — see [IKEA devices](0-gateways-selection-and-configuration/slzb/slzb-matter.md#ikea-devices)) - Will not
- ~~**Sync**~~: done — [sync-to-ha.sh](./sync-to-ha.sh) copies repo to HA (see [sync-to-ha-README.md](./sync-to-ha-README.md))

- **AC / climate control** integration (via Tahoma or Onecta)  (see [1-configuration/README.md](./1-configuration/README.md#ha-ui))
 and netatmo sec out

- Improve dashboards 

- ~~SLZB [Zigbee](0-gateways-selection-and-configuration/slzb/slzb-zigbee.md#ikea-zigbee-devices) and  [Matter](0-gateways-selection-and-configuration/slzb/slzb-zigbee.md#ikea-zigbee-devices) are concluded~~
  - ~~Add matter: 2 EVE devices and Ikea door~~
  - ~~Zigbee: Ikea button, and also zs06~~
  - ~~Indepenent from f1dbb44ade87b6585897ea709c36a3933a1b827~~

- ~~second zs06 using [Zigbee](0-gateways-selection-and-configuration/slzb/slzb-zigbee.md#zs06-and-ufo-r11-ir-blasters) STOP (other device water leak not detailled OK)~~

- Leverage [ikea button script](0-gateways-selection-and-configuration/slzb/slzb-zigbee.md#ikea-zigbee-devices) (independent from f1dbb44ade87b6585897ea709c36a3933a1b827 as setup done)

- Leverage [IKEA device door](0-gateways-selection-and-configuration/slzb/slzb-matter.md#ikea-devices) (independent from f1dbb44ade87b6585897ea709c36a3933a1b827)
  - Matter setup only, [cf](0-gateways-selection-and-configuration/slzb/slzb-matter.md#second-generation-of-ikea-devices)

- Leverage [EVE](0-gateways-selection-and-configuration/slzb/slzb-matter.md) with Dashboard/Ulanzi

- Hue plug avec multi

- esp32 staging and led 
- esp32 climate

- Add tahoma, tuya, hue, esp32 gateway, netatmo sec
and external access

- comments apple notes

- All comments in [configuration.yaml](./1-configuration/configuration.yaml) are reviewed and up to date (includes pyscript)

CHECK ALL OK
<!--
Legacy conclusion:
- SLZB IR module: TODO FIX ONLY + optional AC => CCL: https://github.com/scoulomb/home-assistant/commit/52642e2fe2273d89791927f60d153c4ba326b888#commitcomment-162492611 
 - All ccl except new devices and mrw10 optional
 -->

<!--
move from http to ssh 

git remote rm origin 
git remote add origin git@github.com:scoulomb/home-assistant.git
git push --set-upstream origin main

[See also](../../../ACS-sre-manager/learn/git/README.md#note--why-gitgithubcom-may-still-work-by-accident) and 
[and commit identity is gmail](../../../ACS-sre-manager/learn/git/README.md#5-set-git-identity-per-repo)


same with repo home-assistant-routines-and-dashboard

-->

Forbidden to check ci before 8bad4e72731ca9ea804450388727dd159687d8b7
Outgoing change is what is not pushed
19july 26 5:20pm: OK check DONE STOP
Do not check before 63dfad814b55436587807f47221fce35ed000c1c, thenn 25eedefd54913e9c9a266e9f4ef42ed4a2b3a164 (can see commit in vs code if waiting on it)(atoll UI), and 9e55d11bbfd2bf97a9cdcebef32211f2b60ff178 (addition on hue, checked) and cdd4cdb4c07270b8866f0cffbb5bc0cbea7a8751 (20 jul 5:42pm, addition ikea and co OK STOP CCL CONFIRMED), c6342651f6313f6b07a9f841860e9ccb7cb64d6a (precision OK) and e8267e3baf01aa4e72a8193d733c752b0c0090e0 (add idea on apple local without OTBR, and consistent and appendice loc fine OK)

OK CONFIRMED

CCL OK
CCL OK AGAIN