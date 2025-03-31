# Services

The **miwifi (XiaoHack Edition)** integration provides useful Home Assistant services to interact with your router and perform various actions.

---

## 🛠 Available Services

### 🔁 `miwifi.send_request`

Sends a custom command to the router using the Luci API.

**Example service call:**

```yaml
service: miwifi.send_request
data:
  ip_address: 192.168.31.1
  method: wifi_diag_detail_all
```

| Parameter   | Required | Description                                |
|-------------|----------|--------------------------------------------|
| ip_address  | Yes      | The IP of your router                      |
| method      | Yes      | Luci method to call (e.g., `wifi`, `status`) |

> 🧠 Use with caution. This is a direct call to the router's backend API.

---

### 🔐 `miwifi.calculate_passwd`

Generates an encrypted password using the selected encryption algorithm.

**Example service call:**

```yaml
service: miwifi.calculate_passwd
data:
  password: your_password
  algorithm: sha1
```

| Parameter | Required | Description                     |
|-----------|----------|---------------------------------|
| password  | Yes      | The plain-text router password  |
| algorithm | No       | `sha1` (default) or `sha256`    |

This is useful for testing or debugging the encrypted password sent to the router.

---

## 💡 Tips

- Use **Developer Tools > Services** in Home Assistant to manually call these services.
- If your router behaves differently than expected, `send_request` can help diagnose issues.


