
Aquí tienes algunas automatizaciones útiles que puedes implementar con la integración **miwifi (XiaoHack Edition)**.

---

## 💡 Automatización de iluminación

Enciende las luces cuando un dispositivo específico se conecte a la red:

```yaml
alias: "Encender luz al conectar teléfono"
trigger:
  - platform: state
    entity_id: device_tracker.tu_dispositivo
    to: "home"
condition: []
action:
  - service: light.turn_on
    target:
      entity_id: light.salon
```

---

## 🔒 Bloqueo de Dispositivos

Desactiva el internet de un dispositivo por la noche:

```yaml
alias: "Bloquear dispositivo por la noche"
trigger:
  - platform: time
    at: "23:00:00"
condition: []
action:
  - service: switch.turn_off
    target:
      entity_id: switch.device_mac_aa_bb_cc_dd
```

## 📖 Bloqueo automático de MiWiFi WAN: ejemplo de plan de automatización
```yaml
blueprint:
  name: MiWiFi - Programar bloqueo de WAN
  description: Bloquea o desbloquea el acceso a WAN de un dispositivo MiWiFi automáticamente en horarios definidos.
  domain: automation
  input:
    miwifi_device:
      name: Dispositivo MiWiFi
      description: Selecciona el dispositivo MiWiFi al que aplicar el control de acceso WAN.
      selector:
        device:
          integration: miwifi
          entity:
            domain: device_tracker
    block_time:
      name: Hora de bloqueo
      description: Hora a la que se bloqueará el acceso a WAN.
      default: "23:00:00"
      selector:
        time: {}
    unblock_time:
      name: Hora de desbloqueo
      description: Hora a la que se permitirá nuevamente el acceso a WAN.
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
              allow: true  # true = bloquear WAN (lógica XiaoHack)
      - conditions:
          - condition: time
            at: !input unblock_time
        sequence:
          - service: miwifi.block_device
            data:
              device_id: !input miwifi_device
              allow: false  # false = permitir WAN

mode: single

```
