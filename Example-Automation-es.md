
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

Este es un blueprint oficial para automatizar el bloqueo y desbloqueo del acceso WAN en cualquier dispositivo gestionado por la integración MiWiFi.

📌 Ubicación:
Cuando descargues el archivo, colócalo en:
blueprints/automation/miwifi/block_device.yaml

📌 ¿Qué hace?

Permite seleccionar cualquier device_tracker de MiWiFi.

Define la hora de bloqueo y desbloqueo.

Controla el acceso WAN usando el nuevo servicio miwifi.block_device disponible a partir de MiWiFi XiaoHack Edition v3.1.8.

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
          - condition: template
            value_template: "{{ now().strftime('%H:%M:%S') == block_time }}"
        sequence:
          - service: miwifi.block_device
            data:
              device_id: !input miwifi_device
              allow: true  # bloquear WAN
      - conditions:
          - condition: template
            value_template: "{{ now().strftime('%H:%M:%S') == unblock_time }}"
        sequence:
          - service: miwifi.block_device
            data:
              device_id: !input miwifi_device
              allow: false  # permitir WAN

mode: single


```
📎 Nota:
Puedes importar el blueprint desde el UI de Home Assistant o colocarlo directamente en el path blueprints/automation/miwifi/ dentro de tu configuración.