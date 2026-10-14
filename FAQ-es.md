# Preguntas Frecuentes

### ❓ ¿Por qué no puedo conectarme al router?

- Asegúrate de que el router esté en la misma red que Home Assistant.
- Verifica la IP y la contraseña.
- Si usas firmware modificado, algunas funciones pueden no estar disponibles.

### ❓ ¿Por qué no se detecta mi dispositivo?

- Asegúrate de tener activada la opción "Rastrear dispositivos" en la configuración.
- Verifica si el dispositivo está en una red de invitados.


### ¿Por qué vuelve una ficha antigua después de borrarla?

Los registros guardados o desconectados del router pueden recrear una MAC antigua. MiWiFi v3.9.0 conserva la supresión tras purgar o sustituir, hasta una reconexión real. La sustitución por nombres únicos es opcional y espera una MAC conectada y datos recientes de todos los nodos. [Guía de MAC privadas](Random-MAC-addresses-es).

### ¿Dónde está la entidad de actualización del panel?

El panel está integrado en MiWiFi. MiWiFi v3.9.0 retira su actualizador separado obsoleto; actualiza la integración desde HACS. Las entidades de actualización del firmware del router siguen disponibles.

### ¿Puedo gestionar reservas DHCP desde HA?

Desde v3.10.0, los administradores pueden usar MiWiFi → DHCP en el principal confirmado. Si solo hay uno, carga automáticamente. Las escrituras iniciales están habilitadas para BE10000 / RC01 con firmware 1.1.56. El AX1800 con firmware 3.0.34 sigue pendiente de verificar (#314). Los demás principales compatibles quedan en solo lectura y los nodos se excluyen. [Guía DHCP](DHCP-reservations-es).

### ¿La sustitución automática de MAC mueve una reserva DHCP?

No. Limpia los dispositivos antiguos de MiWiFi en HA, pero la reserva continúa ligada a una MAC del router. Gestiona su nueva reserva expresamente o utiliza una MAC estable para esa red. Guardar no fuerza la renovación de una concesión existente. Ante un cambio no verificado, actualiza la lista y comprueba el resultado antes de repetirlo.
