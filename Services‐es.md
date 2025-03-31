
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
