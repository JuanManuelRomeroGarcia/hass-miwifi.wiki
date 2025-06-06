Here are some useful automations you can implement using the **miwifi (XiaoHack Edition)** integration.

---

## 💡 Lighting Automation

Turn on lights when a specific device connects to the network:

```yaml
alias: "Turn on light when phone connects"
trigger:
  - platform: state
    entity_id: device_tracker.your_device
    to: "home"
condition: []
action:
  - service: light.turn_on
    target:
      entity_id: light.living_room
```

---

## 🔒 Device Blocking

Turn off internet for a specific device at night:

```yaml
alias: "Block device at night"
trigger:
  - platform: time
    at: "23:00:00"
condition: []
action:
  - service: switch.turn_off
    target:
      entity_id: switch.device_mac_aa_bb_cc_dd
```
## 📖 MiWiFi Auto Block WAN — Automation Blueprint Example

This is an official blueprint to automate WAN access blocking and unblocking for any device managed by the MiWiFi integration.

📌 Location:
Once downloaded, place it in:
blueprints/automation/miwifi/block_device.yaml

📌 What does it do?

Allows you to select any device_tracker from MiWiFi.

Lets you define block and unblock times.

Controls WAN access using the new miwifi.block_device service available starting from MiWiFi XiaoHack Edition v3.1.8.


```yaml
blueprint:
  name: MiWiFi - Auto Block WAN Schedule
  description: Automatically block or unblock WAN access for a MiWiFi device at specific times.
  domain: automation
  input:
    miwifi_device:
      name: MiWiFi Device
      description: Select the MiWiFi device to control WAN access.
      selector:
        device:
          integration: miwifi
          entity:
            domain: device_tracker
    block_time:
      name: Block Time
      description: Time to block WAN access.
      default: "23:00:00"
      selector:
        time: {}
    unblock_time:
      name: Unblock Time
      description: Time to unblock WAN access.
      default: "07:00:00"
      selector:
        time: {}

trigger:
  - platform: time
    at: !input block_time
  - platform: time
    at: !input unblock_time

condition: []

action:
  - choose:
      - conditions:
          - condition: template
            value_template: "{{ now().strftime('%H:%M:%S') == block_time }}"
        sequence:
          - service: miwifi.block_device
            data:
              device_id: !input miwifi_device
              allow: true
      - conditions:
          - condition: template
            value_template: "{{ now().strftime('%H:%M:%S') == unblock_time }}"
        sequence:
          - service: miwifi.block_device
            data:
              device_id: !input miwifi_device
              allow: false

mode: single

```

📎 Note:
You can import this blueprint directly from the Home Assistant UI or place it manually in your blueprints/automation/miwifi/ folder.