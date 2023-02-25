Functionality required 
1. HACS PowerCalc integration - for easy grouping energy- and utility-meter-sensors 
4. Dashboard yaml-dashboard (but you can copy dashboard-code to UI-dashboard/card How it works 
Create total usage based upon reading from power-meter (EvaHan - Zigbee - Mqtt) 
grouping what is under control (power-metering), 
calculating some fixed, 
and using PowerCalc on the rest that is possible to estimate based upon states. 
Will try to calculate ungrouped

---

                                                  ArveVM, February.2023
# Power Control Use
### Why??  
- Get control over instant usage, grouped by major consumption-groups
- Logg historic usage.
<br />


## How it works (for me):
- Created sensors to get total consumption
- Adding groups for type of consumption, adding all power-metered sensors to applicable group
  - Creating "unlogged" as the difference between total and specified in groups
- Created cards for presentation, both instant usage and breakdown on groups.
<br />
<br />

## Use overview
|Card preview | Card |Config  |
| --------| ------------ |----- |
|<img width="224" alt="image" src="https://user-images.githubusercontent.com/96014323/221350637-1ab5aa45-7484-4a27-83f6-f2546ca94904.png"> | pwrctrl_use_price_card.yaml |- n/a |
|<img width="252" alt="image" src="https://user-images.githubusercontent.com/96014323/221350710-f586fd62-60f6-4f4f-810a-1855be0b2094.png"> | pwrctrl_use_card.yaml |- n/a |


toDo:
- Rename tabbed card to use_main_card
- Rename use_card to use_grouped_card
- add screenshots and links to card-yaml



One tabbed card to gather sub-solutions in one view. Added one tab for documentation
<br />
<br />
<br />


## HAstats-Integrations
(sub-solution)
|Card preview | Card |Config  |
| --------| ------------ |----- |
|<img width="268" alt="image" src="https://user-images.githubusercontent.com/96014323/213888773-1a695b5d-7955-4c1c-b4b0-12a4e21f83d2.png"> |[HAstats_int_card](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/dashboard/solutions/hastats_integrations_card.yaml)|[HAstats_integrations.yaml](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/packages/solutions/hastats_integrations.yaml) |
|<img width="316" alt="image" src="https://user-images.githubusercontent.com/96014323/213888991-09ed22f6-dd4e-4095-8800-51b47aae3da1.png">|Popup "Integrations by startup-time"||

|Input    | Created      | 
| --------| ------------ |
|n/a      |sensor.hastats_db_size

Using history-explorer-graph with long-term statistics enabled, so the configured sensor with long term statistics enabled are visible.
<br />
<br />
<br />

## HAstats-Entities By Domain (ebd)
|Card preview | Card |Config  |
| --------| ------------ |----- |
|<img width="261" alt="image" src="https://user-images.githubusercontent.com/96014323/213890691-5e39a084-b6c3-403b-a264-cbd3fb7a9aeb.png"> |[HAstats_ebd_card](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/dashboard/solutions/hastats_entities_by_domain_card.yaml) |[hastats_ebd.yaml](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/packages/solutions/hastats_ebd.yaml)|
|<img width="301" alt="image" src="https://user-images.githubusercontent.com/96014323/213891309-5a815a73-2ceb-4997-a2c6-904856c35446.png">|Popup "Total"||
|<img width="301" alt="image" src="https://user-images.githubusercontent.com/96014323/213891466-fa4ceb80-8916-4471-9b60-ac3b88dd609f.png">|Popup "Sensors"||
|<img width="297" alt="image" src="https://user-images.githubusercontent.com/96014323/213891537-2f5b7a3b-3efd-4c7f-89aa-e55dd60b0765.png">|Popup "Automations"||
||etc on scripts and lights||


|Input    | Created      | 
| --------| ------------ |
|n/a      |tons of sensors named something sensor.hastats_ebd_* |
|         |sensor.hastats_ebd_total_checksum   - counts sum of grouped-sensors in sensors against total number of sensors and if not 0 then you are missing sensor-count for one "entity-type"|



