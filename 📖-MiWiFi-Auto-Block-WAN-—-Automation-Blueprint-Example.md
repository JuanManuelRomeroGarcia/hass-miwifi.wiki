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
          - condition: time
            at: !input block_time
        sequence:
          - service: miwifi.block_device
            data:
              device_id: !input miwifi_device
              allow: true  # true = block WAN (XiaoHack logic)
      - conditions:
          - condition: time
            at: !input unblock_time
        sequence:
          - service: miwifi.block_device
            data:
              device_id: !input miwifi_device
              allow: false  # false = allow WAN

mode: single
