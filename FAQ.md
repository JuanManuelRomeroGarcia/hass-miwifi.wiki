### ❓ Why can't I connect to the router?

- Make sure the router is on the same network as Home Assistant.
- Verify the IP address and password.
- If using a modified firmware, some features may not be available.

### ❓ Why is my device not tracked?

- Ensure "Track Devices" is enabled in the integration config.
- Check if the device is connected to a guest network.


### Why do old copies return after deleting a client?

Stored or offline router records can recreate an old MAC. The upcoming release persists suppression after purge/replacement, until a genuine reconnection. Unique-name replacement is opt-in and waits for exactly one connected MAC plus fresh data from all loaded nodes. [Private MAC guide](Random-MAC-addresses).

### Where is the panel frontend update entity?

The panel is bundled with the integration. The upcoming update removes the obsolete separate panel frontend updater; update MiWiFi through HACS. Router firmware update entities remain available.
