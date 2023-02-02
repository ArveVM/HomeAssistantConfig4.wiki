As from my config-principles; addons and integrations are the enablers of functionality.
Only those with some level of config or interest for myself/others are documented.
<br />
<br />

**Quick overview:**

- [General](#general)
- [Integrations - HA-official](#integrations---ha-official)
- [Integrations - HACS](#integrations---hacs)
- [Frontend - HACS](#frontend---hacs)
---
<br />
<br />


# General: 
- HA setup with home-zone etc registered in GUI
- [HA-documentation; secrets.yaml](https://www.home-assistant.io/docs/configuration/secrets/#using-secretsyaml) - setup to store passwords/area/private info in file not shared - and use references to it in rest of config
---
<br />
<br />

# Integrations - HA-official: 

|Name/link   |Implementation | Why  |
|------------|---------------|------|
|[Deafult Config](https://www.home-assistant.io/integrations/default_config/) | [default_config.yaml](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/packages/integrations/default_config.yaml)| Adding/tweeeking default HA-functionality,, ,se yaml-file for config/comments |
|[Template](https://www.home-assistant.io/integrations/template/)|All over| Create sensors based upon all sorts of other sensor-data/entities <br /> [Advanced Templating](https://www.home-assistant.io/integrations/template/) - is also used directly in triggers/states in automations/script/dashboards etc |
|||
|[Bluetooth](https://www.home-assistant.io/integrations/bluetooth) |[[Int-Bluetooth]]|Enable Bluetoot-functionality for other integrations|
|[Inkbird](https://www.home-assistant.io/integrations/inkbird) |[[Int-Inkbird]]|Temp sensors for fridge/freezers|
|||
|[Bluetooth](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/packages/integrations/bluetooth.md)| Enabler for BT-functionality |
|Integration| [BTHome](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/packages/integrations/bt_home.md) | BTHome-firmware flashed sensors |
|Integration| [Inkbird](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/packages/integrations/inkbird.md) | BT-sensors from Inkbird |
|Integration| [Logitech Harmony Hub](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/packages/integrations/logitech_harmony_hub.md) | Hub for remote-control |



- [lovelace.yaml](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/packages/integrations/lovelace.yaml) - enable both GUI and YAML-dashboard [HA-documentation](https://www.home-assistant.io/dashboards/)
  - Documentation on how to combine GUI and YAML-dashboards: https://www.home-assistant.io/dashboards/dashboards/
- [AdGuard](https://www.home-assistant.io/integrations/adguard/) Integration to AdGuard docker in unRaid - see Adguard-solution for my usage

- BTHome - get sensor-data from BThome s
- ESPHome
- Glances
- Google Assistant
- Google Calendar
- Google Cast
- Supervisor
- Logitec Harmony Hub
- Meterologisk institutt
- Mobile App
- Mosquitto broker (MQTT)   (note that Mosquitto is both an add-on and an integration :))
- Netatmo
- [Shelly](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/packages/integrations/shelly.md) - Sun
- Uptime
- WLED



---
<br />
<br />

# Integrations - HACS:
HACS is acronym for Home Assistant Community Store - https://hacs.xyz/
[What can HACS do?](https://hacs.xyz/docs/basic/getting_started#what-can-hacs-do)

**PS; there are also repositories added manually and installed/maintained through HACS, but I still list them as HACS-integrations (since they are maintanied within that scope for me) - see readme for each HACS-integration for specifications on how to install etc etc**

- [PriceAnalyzer](https://github.com/erlendsellie/priceanalyzer) - Nordpool-spot prices with a bunch of analytical input - including blueprints etc for easy adoptation - [MyDocumentation](4.2-Func.HACS-PriceAnalyzer)
- [EnergyScore](https://github.com/knudsvik/EnergyScore) - Some wodo-calculation of how well we manage to utilize cheapest hours - [PwrCtrl_EnergyScore.yaml](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/packages/solutions/pwrctrl/pwrctrl_energyscore.yaml)
- [Lovelace_gen](https://github.com/thomasloven/hass-lovelace_gen) - enable passing of variables to cards (among othther brilliant functionality)
- [Browser_mod2](https://github.com/thomasloven/hass-browser_mod) used "everywhere" for pop-up functionality 
- [PowerCalc](https://github.com/bramstroker/homeassistant-powercalc) - Add power-sensors and power-aggregation - my implementation; [powercalc.yaml](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/packages/integrations/powercalc.yaml) 
- [Frigate](https://github.com/blakeblackshear/frigate-hass-integration)
- [Easee EV Charger](https://github.com/fondberg/easee_hass)
- [Volkswagenn We Connect ID](https://github.com/mitch-dc/volkswagen_we_connect_id)
- [Monitor Docker](https://github.com/ualex73/monitor_docker)
- [start_time](https://github.com/AlexxIT/StartTime) - used in HAstats-integrations (to count number of integrations loaded, and present their startup-times
- [OpenPlantbook](https://github.com/Olen/home-assistant-openplantbook)
- [Home Assistant Plant](https://github.com/Olen/homeassistant-plant)
- [Team Tracker](https://github.com/vasqued2/ha-teamtracker)
- [Norwegian Tide](https://github.com/tmjo/ha-norwegiantide)
Huge thanks to the creators of those integrations!! 
---
<br />
<br />
 
# Frontend - HACS: 
- [ApexCharts-card](https://github.com/RomRider/apexcharts-card)
- [Auto-entities](https://github.com/thomasloven/lovelace-auto-entities)
- [stack-in-card](https://github.com/custom-cards/stack-in-card) - add multiple card into one card (see exampes on room/area-cards)
- [tabbed card](https://github.com/kinghat/tabbed-card) - see example on any area heating card)
- 
- mini-graph-card
---
<br />
<br />

# Add-ons:

## Add-ons - HA official

- GoogleDrive backup
- Samba share
- Terminal & SSH
- File Editor - edit yaml-files
- ESPHome (depricated, replaced by ESPHome docker in unRaid
- Mosquitto broker (depricated, replaced by Mosquito docker in unRaid)
- DNSmasq (depricated, replaced by Adguard)
- Duckdns (depricated, replaced by ngnix)
- Let's encrypt (depricated, replaced by ngnix)

## Add-ons - HACS
- Studio Code Server - edit yaml-files, sync config to GitHub
- Chrony (depricated, replaced by ntp on unRaid

---
<br />
<br />

## Add-ons - unRaid Dockers:

- AdGuard
- Zigbee2mqtt
- Mosquitto (mqtt-broker)
- Ngnix-reverse-proxy
- Frigate (NVR)
- VS-code (for unRaid Dockers) 
  - with the [Home Assistant Configuration Helper extension](https://marketplace.visualstudio.com/items?itemName=keesschollaart.vscode-home-assistant)
  - and "sync/sharing" to my public GitHub-repo enabled  (this actal repo) :) 
<br />

OLD LISTING OF INTEGRATIONS/ADDONS (need a bit of a cleanup):

| Type      | Name                                       | Description/purpose |
| ----------| ------------------------------------------ | ------------------- |
| Integration | [NUT](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/packages/integrations/nut.md)  | UPS-integration
|Integration| [Shelly](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/packages/integrations/shelly.md) | Direct integration to puck's and plugs. Power monitoring, garage-doors etc |
|Integration| [Uptime](https://www.home-assistant.io/integrations/uptime/) | Show when Home Assistant was last started
|HACS-int   | [Plant](https://github.com/Olen/homeassistant-plant/) | Create devices of plants, get data from openplantbook, create thresholds, present in card
|HACS-int   | [ OpenPlantbook](https://github.com/Olen/home-assistant-openplantbook) | Let Plant get data from openplantbook, input to thresholds
|HACS-card  | [ Flower Card](https://github.com/Olen/lovelace-flower-card/) | Present plant in card, showing name, picture, thresholds
