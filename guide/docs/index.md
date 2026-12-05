# {{ product }}

**See what controls what in your Zigbee network, and keep it working.**

A direct Zigbee binding lets a switch or remote control a light without Home Assistant in between. It's fast, and it keeps working if Home Assistant is down. But bindings are {% if zha %}invisible: ZHA doesn't show them{% else %}hard to see: Zigbee2MQTT shows them one device at a time{% endif %}, they can silently disappear, and when something stops working there's nothing to tell you why.

{{ product }} makes them visible and looks after them. It's a Home Assistant integration with its own **{{ sidebar }}** page in the sidebar.{% if not zha %} It's built from the same code as {{ other_product }}, which does the same for ZHA, and it's in beta.{% endif %}

![The Map: every device, group and binding on a real network of 43 devices](assets/zbm/map.png)

## What it does

<div class="grid cards" markdown>

-   **See everything**

    ---

    Every device, group and binding on a map or your own floor plan, and in a searchable table with a plain-English health check.

    [:octicons-arrow-right-24: Map](features/map.md) · [Bindings](features/bindings.md)

-   **Create and remove bindings**

    ---

    Drag one device onto another, or let the guided setup bind a remote to its lights. Every change is checked on the device itself.

    [:octicons-arrow-right-24: Create a binding](how-to/create-a-binding.md) · [Tidy up](how-to/remove-bindings.md)

-   **Notice what breaks**

    ---

    It remembers what each device was bound to and tells you when a binding disappears, with one click to put it back, or puts it back by itself.

    [:octicons-arrow-right-24: Lost bindings](features/lost-bindings.md)

-   **Set things up step by step**

    ---

    Make a remote control some lights, directly or through a group, with a test at the end to check it really works.

    [:octicons-arrow-right-24: How to](how-to/remote-controls-lights.md)

-   **Back up and restore devices**

    ---

    Saves each device's own settings, groups and bindings, and puts them back after a reset or re-pair. Not the same as a Zigbee network backup, which holds nothing from inside each device.

    [:octicons-arrow-right-24: Settings backups](features/settings-backups.md)

-   **Replace a device**

    ---

    Moves everything from an old or dead device to its replacement, after checking the new one can do the same job.

    [:octicons-arrow-right-24: Replace a device](how-to/replace-a-device.md)

-   **Look after the network**

    ---

    Link quality on your floor plan, the route each device's messages take,{% if zha %} firmware update servers,{% endif %} and devices flooding the network.

    [:octicons-arrow-right-24: Network tab](features/network.md){% if zha %} · [Update servers](features/ota-servers.md){% endif %}

-   **Know what a device can really do**

    ---

    Ask a device {% if zha %}which commands its firmware supports{% else %}which clusters and attributes it supports{% endif %}, and see what other owners found in the community database.

    [:octicons-arrow-right-24: Capability Explorer](features/capability-explorer.md)

</div>

## Where to start

- **New to it?** [Get started](get-started.md): install it, scan, and find your way around.
- **Want to do something?** [How do I…](how-to/index.md) has step-by-step guides.
- **Something not working?** [Something's wrong](problems/index.md) starts from the symptom.
- **Curious what's there?** The [feature tour](features/index.md) goes tab by tab.

## Requirements

{% if zha %}- Home Assistant 2024.7 or newer, using **ZHA**
- [zha-toolkit](https://github.com/mdeweerd/zha-toolkit), which ZHA Bindings Manager uses to read and change binding tables

It's free and open source, and in the default HACS store. From 1.15 the card is under the GNU AGPL v3.0 and the integration under MIT.

This guide is kept up to date with the latest release, currently **1.15**. The version shown at the top right is the latest on GitHub.{% else %}- Home Assistant 2024.7 or newer
- Zigbee2MQTT, connected to Home Assistant through Home Assistant's **MQTT integration**. Nothing to install in Zigbee2MQTT.

It's free and open source, under the GNU AGPL v3.0. It's installed from HACS as a custom repository.

This guide follows the latest release, currently the **1.15 beta**. The version shown at the top right is the latest on GitHub.{% endif %}
