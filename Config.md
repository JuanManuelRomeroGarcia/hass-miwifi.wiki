# Configuration

After installation, you can configure the **miwifi (XiaoHack Edition)** integration with the following parameters:

---

## ⚙️ Basic Options

| Option               | Description                                                                 |
|----------------------|-----------------------------------------------------------------------------|
| IP Address           | IP of the router.                                                           |
| Password             | Administrator password of the router.                                      |
| Encryption Algorithm | SHA1 or SHA256 (based on your router firmware).                            |
| Track Devices        | Enable or disable device tracking.                                         |
| Stay Online          | Set the number of minutes to keep tracking a disconnected device.          |
| Scan Interval        | How often to poll the router (in seconds).                                 |
| Timeout              | Maximum wait time for router responses (in seconds).                       |

---

## 🧠 Advanced Options

Some extra options are available when editing the integration:

| Option            | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| Activity Days     | Number of days to keep inactive devices in memory.                          |
| Force Device Load | For repeater/mesh mode: force loading of all devices on first connection.   |

> 💡 The "Force Device Load" option is available only if your router is in repeater mode.

---

## 🧽 Automatically Remove Devices

Inactive devices will be removed automatically after the number of **Activity Days** has passed.

Set to `0` to disable this behavior and keep all devices indefinitely.

---

## 📝 Editing Options

You can edit the integration by going to:

**Settings > Devices & Services > MiWiFi > ⋮ > Configure**

---

## Automatic replacement of private MACs (v3.9.0 and later)

Configure individual clients in the main router's panel settings. Use one rule per unique physical client, with one router-name alias per line, and save. This is separate from activity-day purging. Read the [complete guide](Random-MAC-addresses) before enabling it: old MiWiFi entities are deleted and automation/person references are not transferred.

## DHCP reservations (v3.10.0)

Open MiWiFi → DHCP. The sole confirmed main router and its reservations load automatically, showing its name and IP. Administrator-only add/edit/delete operations are initially verified for BE10000 / RC01 firmware 1.1.56 with DHCP enabled; other compatible main-router responses are read-only. Mesh nodes are excluded, and multiple independent main routers require choosing the network. This does not change the DHCP pool or migrate reservations with private-MAC entity replacement. See the [DHCP guide](DHCP-reservations) and [Spanish guide](DHCP-reservations-es).

## Options menu from v3.12.0

Shared mesh settings and per-device settings now have separate steps. See [mesh settings, manual AP role and safe node cleanup](Mesh-options) ([español](Mesh-options-es)). A previously enabled force-load option remains visible even if the current role is temporarily unknown.
