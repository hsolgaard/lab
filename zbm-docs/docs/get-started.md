# Get started

## 1. Install

You need Home Assistant 2024.7 or newer with **ZHA**, and [zha-toolkit](https://github.com/mdeweerd/zha-toolkit) installed and working.

1. In **HACS**, search for **ZHA Bindings Manager**. Choose the entry of type **Integration** and select **Download**.
2. **Restart Home Assistant.**
3. Go to **Settings → Devices & services → Add integration**, search for **ZHA Bindings Manager** and confirm. There's nothing to fill in.

**ZHA Bindings** now appears in the sidebar, for administrators.

!!! tip "Card or integration?"
    There's also a version that's just a dashboard card, for people who'd rather not add an integration. Most features on this site need the integration. See [Card or integration?](reference/card-or-integration.md)

## 2. Scan your bindings

Open **ZHA Bindings** and select **Scan bindings**. It reads every device's binding table, one at a time. On a network of 60 devices that takes a minute or two.

Battery-powered remotes and sensors are usually asleep and won't answer. That's normal: press a button on one to wake it, then use its own **Rescan**.

## 3. Find your way around

| Tab | What it's for |
|---|---|
| **Map** | Every device, group and binding as a diagram. Drag one device onto another to create a binding. |
| **Floor Plan** | The same, on a picture of your house. |
| **Bindings** | Every binding in a table, with **Binding Health** and any lost bindings at the top. |
| **Devices** | Every device: when it was last scanned, how many bindings it has, where it gets firmware updates, and any other columns you choose. |
| **Groups** | Your ZHA groups, their lights and the remotes bound to them. |
| **Zigbee Capability Explorer** | What devices can really do, from the community database. |
| **Advanced** | Raw bindings for unusual cases: any endpoint, any cluster. |
| **Network** *(beta)* | Link quality and routes. Appears when you turn on Experimental features. |

Click any device's name, anywhere, to open its **side panel**. Most of what you can do to a device starts there. See [Device side panel](features/side-panel.md).

## 4. Have a look at the options

**Settings → Devices & services → ZHA Bindings Manager → Configure** has a handful of switches, most of them on by default. See [Options](reference/options.md).

## What next?

- [Make a remote control some lights](how-to/remote-controls-lights.md)
- [What a Binding Health finding means](problems/binding-health.md)
- [Back up a device before you reset it](how-to/re-pair-a-device.md)
