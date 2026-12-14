# Independent access point configuration (Experimental)

[Leer en español](Independent-AP-Configuration-es)

Available in MiWiFi XiaoHack Edition **v3.13.9**.

> [!WARNING]
> This feature is experimental and disabled by default. Use it only with explicitly verified independent wired access points. Do not enable it for native Xiaomi Mesh or mixed native Mesh/AP groups. Make a full Home Assistant backup, including persistent storage, before testing. If presence controls critical automations, test in an isolated instance first.

## 1. Supported scenario

The physical pilot used a BE7000 principal router with a Mi Router 3 and Mi Router 4 connected by Ethernet as independent APs, not enrolled as native Xiaomi Mesh nodes. The goal is to preserve registered tracker identity while reporting the observed serving router separately, recover unavailable trackers and reduce conflicting observations. Other models and topologies are not automatically validated.

Before proceeding, verify the physical topology, confirm that an empty `parent` in the principal client census means the principal, and identify the exact `parent` MAC for each AP. Configure one MiWiFi integration entry per participating router and enable device tracking. Keep the existing working login, protocol, and scan settings. No router firmware changes, SSH or physical configuration changes are required for an already compatible setup.

## 2. Configure the principal router

In Home Assistant, open **Settings → Devices & services → MiWiFi → Configure → Settings for this device** for the principal entry.

| Option | Value |
|---|---|
| Track devices | On |
| Principal router for independent AP containment | Disabled |
| Confirm this is an independent AP (not native Mesh) | Off |
| AP parent MAC reported by the principal | Empty |
| Confirm an empty parent means this principal | On, only after verification |
| Confirm this router group contains no native Mesh nodes | On, only after verification |

Leave the principal's ordinary AP mode and other settings unchanged. Save the settings.

## 3. Configure each independent AP

Open **Settings for this device** for each AP entry.

| Option | Value |
|---|---|
| Track devices | On |
| Access point / mesh node (skip WAN and gateway endpoints) | On |
| Principal router for independent AP containment | Select the correct principal entry |
| Confirm this is an independent AP (not native Mesh) | On |
| AP parent MAC reported by the principal | Exact verified MAC alias, unique for this AP |
| Confirm an empty parent means this principal | Off |
| Confirm this router group contains no native Mesh nodes | Off |

Save and repeat for every participating AP. The tested R3/R4 setup did not require forced loading of devices; do not enable it merely for containment. Enroll the complete verified independent AP group: a partial or contradictory topology may prevent activation.

## 4. Verify the parent MAC alias

The alias is the MAC actually returned in the principal router's client `parent` field, not necessarily the AP's label, integration MAC or Wi-Fi BSSID. It must use the format `XX:XX:XX:XX:XX:XX` and be unique within the group.

Use the existing [Mesh support capture guide](Mesh-support-capture) and [router API community guide](Router-API-community) for read-only evidence. Compare a client with independently confirmed association (for example its current BSSID) against the principal's `misystem/devicelist` or `misystem/device_list` response. Check clients on each AP and on the principal, confirming the corresponding `parent` value and the empty-parent meaning. A client's presence in an AP radio list alone is not sufficient proof of association, since that list may be stale. Do not copy pseudonymized MACs from exported diagnostics into the configuration. If the alias or topology cannot be verified, keep containment disabled and ask for help.

## 5. Verify operation

Allow several complete polling cycles after saving all entries. Check that the router entries load, clients retain their original entity IDs, connected clients become `home`, disconnected clients become `not_home` after the configured presence grace period, and roaming does not create duplicates. Confirm the observed serving router against a real client association. Keep minimum stay online at least scan interval plus request timeout, with additional margin if polls are slow.

Relevant tracker attributes:

| Attribute | Meaning |
|---|---|
| `observed_router_mac` | Observed router MAC |
| `observed_entry_id` | Observed integration entry |
| `association_confirmed` | Whether fresh accepted evidence confirms the association |
| `signal` | Available signal measurement |
| `signal_source` | Measurement source |
| `first_seen` | Recorded first detection time |

An unconfirmed association does not automatically mean a client is disconnected. The registered device relationship can intentionally remain stable while the observed serving router changes. Missing signal values should not be treated as proof of absence. Do not rely on presence automations until the installation has been verified.

## 6. Known limitations

- Mi Router 4 signal may be intermittent; raw values above 100 from its quality API are not interpreted as percentages.
- Some legacy AP counters remain inaccurate or unavailable.
- `first_seen` may reset at Home Assistant startup due to a pre-existing persistence defect.
- Duplicate aliases, conflicting enrollment and incompatible topology prevent containment. Before topology becomes available the feature depends on the operator's correct manual assertions.
- Native wireless Mesh backhaul and physical rollback on this exact release candidate remain unverified.

## 7. Disable or recover

If tracking is unreliable, stop relying on affected presence automations. Disable the independent AP confirmation on each AP, set the principal selector to Disabled, clear the alias, then disable both experimental confirmations on the principal. Save all entries and check the normal integration behaviour. Do not delete registered devices or integration entries as a first recovery step. Restore any ordinary AP-mode setting you changed only if needed to return to the previous configuration.

If reverting the integration version is necessary, keep the full pre-update HA backup available. Code-only rollback may not recover previous persistent data or registry relationships; restore the full backup if required, recognizing that later HA changes will also be reverted.

## 8. Support

- [Report an issue](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/issues)
- [Original issue #396](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/issues/396)
- [Implementation #406](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/pull/406)
- [Mesh support capture guide](Mesh-support-capture)

Review and anonymize diagnostic exports before sharing. Never publish credentials, tokens, private network identifiers or full HA backups.

Special thanks to @carpshark for extensive real-world independent AP testing.
