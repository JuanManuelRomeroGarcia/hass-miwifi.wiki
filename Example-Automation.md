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
  name: MiWiFi - Schedule WAN Blocking
  description: Automatically blocks or unblocks WAN access for a MiWiFi device at defined times.
  domain: automation
  input:
    miwifi_device:
      name: MiWiFi Device
      description: Select the MiWiFi device to apply WAN access control to.
      selector:
        device:
          integration: miwifi
          entity:
            domain: device_tracker
          multiple: false
    unblock_time:
      name: Unblock Time
      description: Time at which WAN access will be allowed again.
      default: "07:00:00"
      selector:
        time: {}
    block_time:
      name: Block Time
      description: Time at which WAN access will be blocked.
      default: "23:00:00"
      selector:
        time: {}

trigger:
  - platform: time
    at: !input unblock_time
    id: unblock
  - platform: time
    at: !input block_time
    id: block

condition: []

action:
  - choose:
      - conditions:
          - condition: trigger
            id: unblock
        sequence:
          - service: miwifi.block_device
            data:
              device_id: !input miwifi_device
              allow: true   # ✅ unblocks / allows WAN
      - conditions:
          - condition: trigger
            id: block
        sequence:
          - service: miwifi.block_device
            data:
              device_id: !input miwifi_device
              allow: false  # ✅ blocks WAN

mode: single


```

📎 Note:
You can import this blueprint directly from the Home Assistant UI or place it manually in your blueprints/automation/miwifi/ folder.