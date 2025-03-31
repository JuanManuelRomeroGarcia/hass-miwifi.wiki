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

