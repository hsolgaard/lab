# Devices tab

![The Devices tab](../assets/zbm/devices.png)

Every {{ system }} device in one table. By default: type, make and model, area, power source, how many bindings it has,{% if zha %} when its bindings were last read (and how quickly it answers), and its **OTA server**.{% else %} and when its bindings were last read (and how quickly it answers).{% endif %}

- Click a name to open the device's [side panel](side-panel.md).
- **Rescan** reads that device's binding table again. For a battery device that didn't answer, the button becomes **Wake & rescan**, with a reminder to press a button on it first.
- Sort by any column; empty cells always go last.

## Choose your columns

**Columns…** above the table lists every column with a tick box. Tick the ones you want, and drag the rows (or use the arrows) to put them in your order. **Name** always comes first, and **Reset to default** puts the table back as it was. Your choice is saved in Home Assistant, so it's the same in every browser.

![Choosing the Devices tab's columns](../assets/zbm/columns.png)

Columns you can add:

| Column | Shows |
|---|---|
| Floor | The floor of its area, from Home Assistant's floors. |
| Role | Coordinator, router (passes messages on) or end device (talks through a parent router). |
| Lost | How many bindings it's lost. Needs Watch for lost bindings. |
| If it loses one | Its lost-binding setting: Off, Tell me or Put back automatically. Needs Watch for lost bindings. |
| Firmware | Its firmware version, from Home Assistant's device registry. |
{% if zha %}| Quirk | The ZHA quirk that adapts it, if any. Point at it for the full name. |
| LQI, RSSI | Link quality and signal strength of the last message ZHA received from it. |
| Last seen | When ZHA last heard from it. |
{% endif %}| Available | Whether {{ system }} considers it available. |
| Parent | For a battery device, the router it talks through, from the last network scan.{% if zha %} Needs Experimental features.{% else %}{% endif %} |
| Community database | Whether its model is in the [community database](capability-explorer.md). |
| IEEE, Network address, Manufacturer code | Its addresses and the manufacturer code it reports. |

Most of these come from {{ system }}'s own device list, so showing them sends nothing to your devices.

!!! tip
    {% if zha %}Sort by **LQI** or **Last seen** to find devices with a weak signal, or ones ZHA hasn't heard from in a while. {% endif %}Sort by **Firmware** to spot devices of the same model on different versions.

{% if zha %}## OTA server

Which device each device asks for its firmware updates. It should be the coordinator: in amber, it's another device, and that device's updates will time out. Click a cell to check that device, or **Check update servers** to read them all. See [Firmware update servers](ota-servers.md).
{% endif %}
