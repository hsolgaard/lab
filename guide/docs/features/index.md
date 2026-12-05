# Features

A tour of {{ product }}, tab by tab.

| Feature | In short |
|---|---|
| [Map and floor plan](map.md) | Every device, group and binding as a diagram or on your house plan. |
| [Bindings and Binding Health](bindings.md) | Every binding in a table, checked and explained. |
| [Devices tab](devices.md) | Every device, with the columns you choose: firmware,{% if zha %} quirk, signal, last seen{% else %} role, addresses{% endif %} and more. |
| [Device side panel](side-panel.md) | Everything about one device, and everything you can do to it. |
| [Lost bindings](lost-bindings.md) | Notices bindings that disappear, and puts them back. |
| [Settings backups](settings-backups.md) | Saves and restores each device's settings, groups and bindings. |
{% if zha %}| [Firmware update servers](ota-servers.md) | Which device each device asks for firmware updates. |
{% endif %}| [Groups tab](groups.md) | Groups, their lights and the remotes bound to them. |
| [Advanced tab](advanced.md) | Create or remove one binding with any endpoint and cluster, to a device, group or the coordinator. |
| [Endpoints and supported commands](endpoints.md) | A device endpoint by endpoint{% if zha %}, and what its firmware really supports.{% else %}, with what it really supports.{% endif %} |
| [Zigbee Capability Explorer](capability-explorer.md) | What devices can do, from the community database. |
| [Network tab (beta)](network.md) | Link quality, routes, and devices flooding the network. |
| [Bindings on device pages](device-pages.md) | A Bindings sensor and Rescan button on each device's own page in Home Assistant. |
| [Experimental and evidence features](experimental.md) | Address changes, missed presses{% if zha %}, and what's still being tested.{% else %} and messages per device.{% endif %} |

The toolbar, scanning and the ⚙ panel are in [Scanning, the toolbar and ⚙ settings](../reference/toolbar-and-settings.md).
