
La integración **miwifi (XiaoHack Edition)** proporciona servicios útiles en Home Assistant para interactuar con tu router y realizar diferentes acciones.

---

## 🛠 Servicios Disponibles

### 🔁 `miwifi.send_request`

Envía un comando personalizado al router usando la API Luci.

**Ejemplo de uso del servicio:**

```yaml
service: miwifi.send_request
data:
  ip_address: 192.168.31.1
  method: wifi_diag_detail_all
```

| Parámetro   | Obligatorio | Descripción                                       |
|-------------|-------------|---------------------------------------------------|
| ip_address  | Sí          | Dirección IP del router                          |
| method      | Sí          | Método Luci a ejecutar (por ejemplo `wifi`)      |

> 🧠 Usa este servicio con precaución. Envía llamadas directas a la API interna del router.

---

### 🔐 `miwifi.calculate_passwd`

Genera una contraseña cifrada usando el algoritmo de cifrado elegido.

**Ejemplo de uso del servicio:**

```yaml
service: miwifi.calculate_passwd
data:
  password: tu_contraseña
  algorithm: sha1
```

| Parámetro | Obligatorio | Descripción                            |
|-----------|-------------|----------------------------------------|
| password  | Sí          | Contraseña del router en texto plano   |
| algorithm | No          | `sha1` (por defecto) o `sha256`        |

Este servicio es útil para probar o depurar el cifrado de la contraseña que se envía al router.

---

## 💡 Consejos

- Usa **Herramientas para desarrolladores > Servicios** en Home Assistant para ejecutar estos servicios manualmente.
- Si el router no responde como se espera, `send_request` puede ayudarte a diagnosticar el problema.

## Configurar sustitución de MAC (v3.9.0 y posteriores)

La acción de administrador miwifi.configure_mac_replacement sustituye todas las reglas del objeto clients. Incluye las que quieras conservar; un objeto clients vacío desactiva la sustitución. El panel permite lo mismo sin YAML. Consulta [ejemplos, efectos de la eliminación y condiciones](Random-MAC-addresses-es#acción-yaml).

## Purga selectiva (v3.9.0 y posteriores)

El campo opcional macs limita miwifi.purge_inactive_devices a una lista no vacía de MAC explícitas. La antigüedad sigue aplicándose y la actividad reciente en cualquier nodo protege al cliente. Con selección de MAC y limpieza de huérfanos pueden eliminarse sus sensores antiguos. Simula con apply: false antes de aplicar. La supresión persiste tras recargar y reiniciar, hasta detectar una conexión real.

## Reservas DHCP en el panel (v3.10.0)

Usa MiWiFi → DHCP con una cuenta administradora para gestionar reservas en el principal confirmado. La vista utiliza comandos websocket específicos y validados; no hace falta construir escrituras LuCI manualmente ni sustituir toda la lista de reservas. El soporte inicial de escritura es BE10000 / RC01 con firmware 1.1.56. Consulta la [guía DHCP](DHCP-reservations-es) para conocer límites, conflictos de direcciones y recuperación tras un cambio no verificado. Es independiente de la sustitución de MAC privadas.

## Filtro opcional de MAC para la purga (v3.12.0)

En `miwifi.purge_inactive_devices`, `macs` es una lista opcional con una o más direcciones MAC. Si no se activa, se revisan todos los clientes; si se proporciona, solo se consideran los indicados. Se conservan los requisitos de inactividad y las demás protecciones. Si se incluyen huérfanos, también se consideran sus sensores sin tracker. `apply: false` sigue siendo el valor predeterminado de simulación; añadir una MAC no evita ninguna protección.
