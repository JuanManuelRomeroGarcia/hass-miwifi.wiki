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



## Configure automatic MAC replacement (v3.9.0 and later)

The administrator-only action miwifi.configure_mac_replacement replaces the entire saved clients object. Include all rules to keep; an empty clients object disables replacement. The panel provides the same action without YAML. See [configuration examples, deletion effects and safeguards](Random-MAC-addresses#yaml-action).

## Selective inactivity purge (v3.9.0 and later)

The optional macs field restricts miwifi.purge_inactive_devices to a non-empty list of explicit MACs. Inactivity checks still apply; recent activity on any loaded node protects a client. With explicit MAC selection and orphan cleanup, matching old client sensors can also be removed. Simulate with apply: false before applying. Purged MAC suppression persists across reloads and restarts, until a real connection is reported.

## DHCP reservations in the panel (v3.10.0)

Use MiWiFi → DHCP for administrator-only reservation management on the confirmed main router. The page uses dedicated validated websocket commands rather than asking users to build raw LuCI writes or rewrite a complete reservation list. Initial write support is BE10000 / RC01 firmware 1.1.56; see [DHCP reservations](DHCP-reservations) for capability limits, conflict checks and ambiguous-write recovery. This is separate from private-MAC replacement.

## Optional purge MAC filter (v3.12.0)

In `miwifi.purge_inactive_devices`, `macs` is an optional non-empty list of MAC addresses. Omit it to check all clients; provide it to restrict eligible candidates. Inactivity checks and other safeguards remain in force. With orphan cleanup enabled, matching client sensors without a tracker can also be considered. `apply: false` remains the preview default; adding a MAC never bypasses safeguards.
