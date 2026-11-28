# Devices tab

![The Devices tab](../assets/zbm/devices.png)

Every ZHA device in one table: type, make and model, area, power source, how many bindings it has, when its bindings were last read (and how quickly it answers), and its **OTA server**.

- Click a name to open the device's [side panel](side-panel.md).
- **Rescan** reads that device's binding table again. For a battery device that didn't answer, the button becomes **Wake & rescan**, with a reminder to press a button on it first.
- Sort by any column.

## OTA server

Which device each device asks for its firmware updates. It should be the coordinator: in amber, it's another device, and that device's updates will time out. Click a cell to check that device, or **Check update servers** to read them all. See [Firmware update servers](ota-servers.md).
