# Device side panel

<figure markdown>
![A device's side panel](../assets/zbm/side-panel.png){ width="360" }
</figure>

Click a device's name anywhere (the Map, the Bindings or Devices tab, a group) and its side panel opens. It brings together everything about that device, and most of what you can do to it.

**About it:** area, model, power source, when its bindings were read, whether the community database knows its model, how many messages it sends to Home Assistant, and its network address and how often that's changed.

**Controls** and **Controlled by:** the devices and groups it's bound to, both ways. **Show its bindings** filters the Bindings tab to them.

**Lost bindings:** any it's lost, with **Put back**, and what to do next time: **Off**, **Tell me** or **Put back automatically**. For a remote, **Switch the lights from Home Assistant if a press doesn't reach them**. See [Lost bindings](lost-bindings.md).

**Set up what this controls…** for remotes and switches. See [Make a remote control some lights](../how-to/remote-controls-lights.md).

**Configuration:** settings backups, with **Back up now**, **View and restore…**, **Apply to another device…**, **Export** and **Import…**. See [Settings backups](settings-backups.md).

{% if zha %}**Firmware updates:** its OTA server, with **Check**. See [Firmware update servers](ota-servers.md).
{% endif %}
**Network**{% if zha %} (with Experimental features){% else %}{% endif %}: its links, **Read this router**, **Route to the coordinator…** and, for a remote, **Check route…**.

**Replace this device…** See [Replace a device](../how-to/replace-a-device.md).

**Show endpoints…** opens [Endpoints and supported commands](endpoints.md). **Open in Home Assistant** opens the device's own page.

**How does it behave? Help the next person:** a few questions for the community database. See [Help the community database](../how-to/share-with-the-community.md).
