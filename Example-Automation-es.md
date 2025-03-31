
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

