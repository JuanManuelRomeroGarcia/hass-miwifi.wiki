# Entities

The **miwifi (XiaoHack Edition)** integration creates multiple entities in Home Assistant to represent various aspects of your router’s state and functionality.

---

## 🔍 Types of Entities

- **Sensors:**  
  These entities display key metrics such as:
  - Router uptime
  - Temperature
  - Memory usage
  - WAN download and upload speeds
  - Wireless signal strengths
  - Counts of connected devices (e.g., on LAN, guest networks, etc.)

- **Switches:**  
  These entities allow you to control features such as:
  - The LED status of the router
  - QoS toggling and other router-specific functions

- **Update Entity:**  
  This entity monitors and facilitates firmware updates. It displays:
  - The current firmware version
  - The latest available firmware version
  - Provides the ability to initiate an update directly from Home Assistant

---

## 🆔 Entity Identification

- Entities are assigned unique IDs based on the router’s MAC address or IP address combined with the entity name.
- This unique identification ensures consistency and avoids conflicts within Home Assistant’s entity registry.

---

## 🎨 Customization

- All entities created by the integration can be customized in Home Assistant.
- You can adjust the names, icons, and other properties using the standard Home Assistant customization options.
- The integration also creates a device registry entry for your router, grouping all related entities under a single device.

---

## 💡 Additional Notes

- Some entities might not be available depending on the router model or firmware version.
- In certain configurations (e.g., when using repeater or mesh modes), additional entities may appear to represent connected devices or signal details.

---