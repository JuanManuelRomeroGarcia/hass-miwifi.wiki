# Configuración

Después de la instalación, puedes configurar la integración **miwifi (XiaoHack Edition)** con los siguientes parámetros:

---

## ⚙️ Opciones Básicas

| Opción               | Descripción                                                                 |
|----------------------|------------------------------------------------------------------------------|
| Dirección IP         | IP del router.                                                               |
| Contraseña           | Contraseña de administrador del router.                                     |
| Algoritmo de cifrado | SHA1 o SHA256 (según el firmware de tu router).                             |
| Rastrear dispositivos| Habilita o deshabilita el seguimiento de dispositivos.                       |
| Mantener en línea    | Número de minutos para mantener un dispositivo desconectado como "activo".  |
| Intervalo de escaneo | Frecuencia de consulta al router (en segundos).                             |
| Tiempo de espera     | Tiempo máximo de espera para las respuestas del router (en segundos).       |

---

## 🧠 Opciones Avanzadas

Al editar la integración, están disponibles opciones adicionales:

| Opción              | Descripción                                                                 |
|---------------------|------------------------------------------------------------------------------|
| Días de actividad    | Número de días para mantener en memoria dispositivos inactivos.             |
| Carga forzada        | Para modo repetidor/mesh: fuerza la carga de todos los dispositivos.        |

> 💡 La opción "Carga forzada" solo aparece si el router está en modo repetidor.

---

## 🧽 Eliminación automática de dispositivos

Los dispositivos inactivos se eliminarán automáticamente una vez pasado el número de **días de actividad** definidos.

Puedes poner `0` para desactivar este comportamiento y mantener todos los dispositivos siempre.

---

## 📝 Editar opciones

Puedes editar la integración desde:

**Ajustes > Dispositivos y servicios > MiWiFi > ⋮ > Configurar**

---

## Sustitución de MAC privadas (v3.9.0 y posteriores)

Configura cada aparato en los ajustes del nodo principal del panel. Usa una regla por aparato físico único, un alias del router por línea y guarda. Es distinto de la purga por días de actividad. Lee la [guía completa](Random-MAC-addresses-es): se eliminan entidades MiWiFi anteriores y no se transfieren referencias de automatizaciones o personas.

## Reservas DHCP (v3.10.0)

Abre MiWiFi → DHCP. El único principal confirmado y sus reservas cargan automáticamente, mostrando nombre e IP. Las operaciones de añadir, editar y eliminar requieren administrador y están verificadas inicialmente para BE10000 / RC01 con firmware 1.1.56 y DHCP activo. Otros principales con respuestas compatibles quedan en solo lectura. Los nodos mesh se excluyen; si hay varias redes con su propio principal se elige la correspondiente. No cambia el rango DHCP ni migra reservas con las reglas de MAC privadas. [Guía completa](DHCP-reservations-es).

## Menú de opciones desde v3.12.0

Los ajustes globales de la malla y los de cada dispositivo se guardan por separado. Consulta [ajustes de malla, modo AP y limpieza de nodos](Mesh-options-es). Una carga forzada ya activada sigue visible aunque el rol actual sea temporalmente desconocido.
