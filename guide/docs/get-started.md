# Get started

## 1. Install

{% if zha %}You need Home Assistant 2024.7 or newer with **ZHA**, and [zha-toolkit](https://github.com/mdeweerd/zha-toolkit) installed and working.

1. In **HACS**, search for **ZHA Bindings Manager**. Choose the entry of type **Integration** and select **Download**.
2. **Restart Home Assistant.**
3. Go to **Settings → Devices & services → Add integration**, search for **ZHA Bindings Manager** and confirm. There's nothing to fill in.
{% else %}You need Home Assistant 2024.7 or newer, with Zigbee2MQTT connected through Home Assistant's **MQTT integration**.

1. In **HACS**, open **⋮ → Custom repositories**, add `{{ integration_repo }}` with type **Integration**, then download **Zigbee Network Manager**.
2. **Restart Home Assistant.**
3. Go to **Settings → Devices & services → Add integration**, search for **Zigbee Network Manager** and confirm. Change the base topic only if yours isn't `zigbee2mqtt`.
{% endif %}
**{{ sidebar }}** now appears in the sidebar, for administrators.

!!! tip "Card or integration?"
    There's also a version that's just a dashboard card, for people who'd rather not add an integration. Most features on this site need the integration. See [Card or integration?](reference/card-or-integration.md)

## 2. Scan your bindings

Open **{{ sidebar }}** and select **Scan bindings**. It reads every device's binding table, one at a time. On a network of 60 devices that takes a minute or two.

Battery-powered remotes and sensors are usually asleep and won't answer. That's normal: press a button on one to wake it, then use its own **Rescan**. More in [Scanning, the toolbar and ⚙ settings](reference/toolbar-and-settings.md).

## 3. Find your way around

| Tab | What it's for |
|---|---|
| **Map** | Every device, group and binding as a diagram. Drag one device onto another to create a binding. |
| **Floor Plan** | The same, on a picture of your house. |
| **Bindings** | Every binding in a table, with **Binding Health** and any lost bindings at the top. |
| **Devices** | Every device: when it was last scanned, how many bindings it has,{% if zha %} where it gets firmware updates,{% endif %} and any other columns you choose. |
| **Groups** | Your {{ system }} groups, their lights and the remotes bound to them. |
| **Zigbee Capability Explorer** | What devices can really do, from the community database. |
| **Advanced** | One binding at a time, with any endpoint and cluster, to a device, group or the coordinator. |
| **Network** *(beta)* | Link quality and routes.{% if zha %} Appears when you turn on Experimental features.{% endif %} |

Click any device's name, anywhere, to open its **side panel**. Most of what you can do to a device starts there. See [Device side panel](features/side-panel.md).

## 4. Make your first binding

Drag a remote or switch onto a light on the **Map**, or open the remote's side panel and choose **Set up what this controls…**. See [Create a binding](how-to/create-a-binding.md).

## 5. Have a look at the options

**Settings → Devices & services → {{ product }} → Configure** has a handful of switches, most of them on by default. See [Options](reference/options.md).

## What next?

- [Create a binding](how-to/create-a-binding.md)
- [Make a remote control some lights](how-to/remote-controls-lights.md)
- [What a Binding Health finding means](problems/binding-health.md)
- [Back up a device before you reset it](how-to/re-pair-a-device.md)
