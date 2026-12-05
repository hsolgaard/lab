# Options

**Settings → Devices & services → {{ product }} → Configure.** Changes apply straight away; refresh any open browser tabs afterwards.

![The integration's options, top and bottom](../assets/zbm/options.png)

| Option | Default | What it does |
|---|---|---|
| Show the {{ sidebar }} page in the sidebar | On | The card full-page, for administrators. |
| Load the card on every page | Off | Only needed to use the card on your own dashboards. |
| Shared storage | On | Saves scans, floor plans, layouts and settings in Home Assistant, the same in every browser. |
| Notify when a removed device still has bindings pointing to it | On | A notification naming the devices still bound to it. |
| Show bindings on each device's page | On | A [Bindings sensor and Rescan button](../features/device-pages.md) on device pages. |
| Watch for lost bindings | On | See [Lost bindings](../features/lost-bindings.md). |
| Also watch bindings to the coordinator | Off | Also tells you when a device's bindings to the coordinator go missing. See [Bindings to the coordinator](../features/lost-bindings.md#bindings-to-the-coordinator). |
| Say in the logbook which remote switched a light | Off | See [See which remote switched a light](../how-to/which-remote.md). |
| Record address changes and missed presses | On | See [Experimental and evidence features](../features/experimental.md#address-changes-and-missed-presses). |
{% if zha %}| Experimental features | Off | The [Network tab](../features/network.md), route checks and messages per device. |{% else %}| Count messages per device | On | Messages per device on the [Network tab](../features/network.md), so a device flooding the network stands out. Kept in memory only. |{% endif %}
| Link quality: good from / weak below | 150 / 80 | Colours on the Network tab. **Reset** goes back to the recommended values. |

Shared data is stored in Home Assistant's own storage (`.storage/{{ domain }}/`), so it's included in your backups.
