# MiWiFi for Home Assistant (XiaoHack Edition)

## Help test router compatibility / Ayuda a comprobar tu router

Run the optional tools on your PC and share reviewed reports in [Discussion #374](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/discussions/374).
Ejecuta las herramientas voluntarias desde el PC y comparte los informes revisados en la discusión.

- [English guide](Router-API-community) · [Guía en español](Router-API-community-es)
- No test integration installation required / No requiere instalar una integración de prueba en HA.


> ⚠️ On modified firmware, **not all functionality may work properly**.  
> ✅ Supports routers with original or patched original MiWiFi firmware.

The **miwifi (XiaoHack Edition)** integration allows you to monitor devices and manage routers based on [MiWiFi](http://miwifi.com/) directly from [Home Assistant](https://www.home-assistant.io/).

---

## 📚 Documentation

- [FAQ](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/FAQ)
- [Diagnostics](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Diagnostics)
- [Lighting automation](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Example-automation#lighting-automation)
- [Device blocking](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Example-automation#device-blocking)
- [Example automation](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Example-automation)
- [Luci response](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Events#luci-response)
- [Events](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Events)
- [Send request](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Services#send-request)
- [Calculate password](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Services#calculate-passwd)
- [Services](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Services)
- [Entities](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Entities)
- [Conflicts](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Conflicts)
- [Supported routers](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Supported-routers)
- [Automatically remove devices](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Config#automatically-remove-devices)
- [Advanced config](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Config#advanced-config)
- [Config](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Config)
- [Install](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Install)

---

👨‍💻 Maintained by [Juan Manuel Romero García](https://github.com/JuanManuelRomeroGarcia)



































## MiWiFi v3.9.0

- [Private MAC addresses and automatic replacement](Random-MAC-addresses)
- [Diagnostics and mesh support](Diagnostics)

These features are available in v3.9.0 and later. Update MiWiFi through HACS and restart Home Assistant.

## MiWiFi v3.10.0

DHCP reservation management in the bundled panel and topology-based mesh role/recovery improvements (#346). The confirmed main router loads automatically; nodes cannot manage reservations. Initial DHCP writes are verified only for BE10000 / RC01 firmware 1.1.56.

- [DHCP reservations](DHCP-reservations)
- [Reservas DHCP en español](DHCP-reservations-es)
- [v3.10.0 release notes](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/releases/tag/v3.10.0)

## Panel views and RD08 support (v3.11.0)

- [Choose cards, lists or configurable device tables](Panel-device-view); includes mobile behavior and browser preferences.
- [BE6500 Pro / RD08 client categories and dual WAN](BE6500-Pro); verified scope, WAN2 sensor and firmware RAM limitations.
- [v3.11.0 release notes](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/releases/tag/v3.11.0). Update through HACS, restart HA and refresh the panel.
