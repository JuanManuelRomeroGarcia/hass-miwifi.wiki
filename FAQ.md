### ❓ Why can't I connect to the router?

- Make sure the router is on the same network as Home Assistant.
- Verify the IP address and password.
- If using a modified firmware, some features may not be available.

### ❓ Why is my device not tracked?

- Ensure "Track Devices" is enabled in the integration config.
- Check if the device is connected to a guest network.


### Why do old copies return after deleting a client?

Stored or offline router records can recreate an old MAC. MiWiFi v3.9.0 persists suppression after purge/replacement, until a genuine reconnection. Unique-name replacement is opt-in and waits for exactly one connected MAC plus fresh data from all loaded nodes. [Private MAC guide](Random-MAC-addresses).

### Where is the panel frontend update entity?

The panel is bundled with the integration. MiWiFi v3.9.0 removes the obsolete separate panel frontend updater; update MiWiFi through HACS. Router firmware update entities remain available.

### Can I manage static DHCP reservations from HA?

Starting in v3.10.0, administrators can use MiWiFi → DHCP on the confirmed main router. The single main loads automatically. Initial writes are enabled for BE10000 / RC01 firmware 1.1.56; AX1800 stock 3.0.34 still needs its native API verified (#314). Other compatible main-router responses are read-only, and mesh nodes are excluded. [DHCP guide](DHCP-reservations).

### Does automatic private-MAC replacement move a DHCP reservation?

No. It cleans up old MiWiFi entities in HA, while a reservation stays bound to one router MAC. Manage the new reservation explicitly, or use a stable client MAC for that network. Saving a reservation does not force renewal of an existing lease. After an unverified write, refresh and inspect the list before retrying. [Guía en español](DHCP-reservations-es).
