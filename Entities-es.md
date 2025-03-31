# Entidades

La integración **miwifi (XiaoHack Edition)** crea múltiples entidades en Home Assistant para representar diferentes aspectos del estado y funcionamiento de tu router.

---

## 🔍 Tipos de Entidades

- **Sensores:**  
  Estas entidades muestran métricas clave como:
  - Tiempo de actividad del router
  - Temperatura
  - Uso de memoria
  - Velocidad de descarga y subida por WAN
  - Intensidad de señal inalámbrica
  - Cantidad de dispositivos conectados (LAN, red de invitados, etc.)

- **Interruptores (Switches):**  
  Estas entidades permiten controlar funciones del router, como:
  - Estado del LED del router
  - Activación de QoS u otras funciones específicas del modelo

- **Entidad de Actualización:**  
  Esta entidad permite monitorizar y facilitar actualizaciones del firmware. Muestra:
  - Versión actual del firmware
  - Última versión disponible
  - Posibilidad de iniciar la actualización directamente desde Home Assistant

---

## 🆔 Identificación de Entidades

- Las entidades reciben un ID único basado en la dirección MAC o IP del router, combinado con el nombre de la entidad.
- Esto asegura una identificación consistente y evita conflictos en el registro de entidades de Home Assistant.

---

## 🎨 Personalización

- Todas las entidades creadas por la integración pueden personalizarse desde Home Assistant.
- Puedes modificar nombres, íconos y otras propiedades utilizando las opciones de personalización estándar.
- Además, se agrupan bajo un único dispositivo en el registro de dispositivos de Home Assistant.

---

## 💡 Notas Adicionales

- Algunas entidades pueden no estar disponibles dependiendo del modelo de router o la versión del firmware.
- En ciertas configuraciones (como modo repetidor o mesh), pueden aparecer entidades adicionales para representar dispositivos conectados o detalles de la señal.

---
