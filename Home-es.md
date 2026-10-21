# MiWiFi para Home Assistant (XiaoHack Edition)

## Help test router compatibility / Ayuda a comprobar tu router

Run the optional tools on your PC and share reviewed reports in [Discussion #374](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/discussions/374).
Ejecuta las herramientas voluntarias desde el PC y comparte los informes revisados en la discusión.

- [English guide](Router-API-community) · [Guía en español](Router-API-community-es)
- No test integration installation required / No requiere instalar una integración de prueba en HA.


> ⚠️ En firmwares modificados, **es posible que no todas las funcionalidades funcionen correctamente**.  
> ✅ Esta integración es compatible con routers con firmware original o firmware original parcheado de MiWiFi.

La integración **miwifi (XiaoHack Edition)** permite monitorizar dispositivos y gestionar routers basados en [MiWiFi](http://miwifi.com/) directamente desde [Home Assistant](https://www.home-assistant.io/).

---

## 📚 Documentación

- [FAQ](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/FAQ-es)
- [Diagnósticos](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Diagnostics-es)
- [Automatización de iluminación](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Example-automation-es#automatización-de-iluminación)
- [Bloqueo de dispositivos](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Example-automation-es#bloqueo-de-dispositivos)
- [Ejemplos de automatización](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Example-automation-es)
- [Respuesta Luci](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Events-es#respuesta-luci)
- [Eventos](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Events-es)
- [Enviar solicitud](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Services-es#enviar-solicitud)
- [Calcular contraseña](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Services-es#calcular-contraseña)
- [Servicios](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Services-es)
- [Entidades](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Entities-es)
- [Conflictos](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Conflicts-es)
- [Routers compatibles](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Supported-routers-es)
- [Eliminar dispositivos automáticamente](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Config-es#eliminar-dispositivos-automáticamente)
- [Configuración avanzada](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Config-es#configuración-avanzada)
- [Configuración](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Config-es)
- [Instalación](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/wiki/Install-es)

---

👨‍💻 Mantenido por [Juan Manuel Romero García](https://github.com/JuanManuelRomeroGarcia)

## MiWiFi v3.9.0

- [MAC privadas y sustitución automática](Random-MAC-addresses-es)
- [Diagnósticos y soporte mesh](Diagnostics-es)

Estas funciones están disponibles en v3.9.0 y posteriores. Actualiza MiWiFi desde HACS y reinicia Home Assistant.

## MiWiFi v3.10.0

Reservas DHCP desde el panel integrado y mejoras de roles mesh y recuperación ante errores opcionales (#346). El principal carga automáticamente; los nodos no gestionan reservas. Las escrituras DHCP iniciales están verificadas para BE10000 / RC01 con firmware 1.1.56.

- [Reservas DHCP](DHCP-reservations-es)
- [DHCP reservations in English](DHCP-reservations)
- [Notas de v3.10.0](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/releases/tag/v3.10.0)

## Vistas del panel y soporte RD08 (v3.11.0)

- [Tarjetas, listas y tablas configurables](Panel-device-view-es), con comportamiento en móvil y preferencias del navegador.
- [Categorías y doble WAN en BE6500 Pro / RD08](BE6500-Pro-es): alcance verificado, sensor WAN2 y límites de RAM del firmware.
- [Notas de v3.11.0](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/releases/tag/v3.11.0). Actualiza desde HACS, reinicia HA y refresca el panel.
