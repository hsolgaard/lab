# Firmware update servers

![The OTA server column](../assets/zbm/devices.png)

Every Zigbee device that can be updated remembers one device as its **OTA (update) server**, and asks it for new firmware. It should be the coordinator. If it's another device, its updates time out.

## The OTA server column

The **Devices** tab's **OTA server** column shows it for every device:

| Shows | Means |
|---|---|
| **Coordinator** (green) | As it should be. |
| A device's name (amber) | Its update requests go to that device, so its updates will time out. |
| **Not set** | It hasn't found an update server yet. |
| **Didn't answer** | Try again; for a battery device, wake it first. |
| **Check** / **Check (battery)** | Not read yet. Click to read it. |
| **—** | The device doesn't take firmware updates over Zigbee. |

Click any cell to read it again. **Check update servers** reads every mains-powered device, one at a time, with a **Stop** button. Battery devices are skipped: wake one and click its cell.

## Devices that claim to be an update server

A device that wrongly says it's an update server can capture other devices' update requests. A one-line notice above the table says how many claim to be one, and how many devices get their updates from the wrong device. **Details** names them, with a button to open each one, and links to what to do. The side panel of each affected device says so too, with **Open it** to go to the device it's using.

<figure markdown>
![A plug whose update requests go to a wall switch instead of the coordinator](../assets/zbm/ota-side-panel.png){ width="560" }
</figure>

 The known case is the **SONOFF ZBM5-3C-80/86** on firmware 1.0.6. See [Firmware updates time out](../problems/firmware-updates-time-out.md) for what to do.
