# Network tab (beta)

![Network tab with a route to the coordinator](../assets/zbm/network-route.png)

{% if zha %}Turn on **Experimental features** under the integration's **Configure**, and a **Network** tab appears. It's in beta: it may change.

**Scan network** reads each router's neighbour and routing tables, one at a time, only when you ask.{% else %}The **Network** tab is in beta: it may change.

**Scan network** asks Zigbee2MQTT for its network map, which reads each router's neighbour and routing tables, only when you ask. On a large network it can take a few minutes.{% endif %} The latest tables are saved, so it's the same in every browser.

## What it shows

- **Links** between routers on your floor plan (or in a circle without one), coloured by link quality: green good (LQI 150 or more), amber fair, red weak (below 80). You can change the thresholds under Configure.
- **Show:** each router's strongest links, every link heard, or the routes your bindings use.
- **Battery devices** as small dots joined to their parent router.
- **Floors:** one floor at a time, or **All floors** in one picture, with the links between floors.
- **Names** can be Small, Medium or Large; names that would overlap are hidden until you zoom in or point at a device.

## Route to the coordinator

Choose a device, and the hops its messages take to Home Assistant are drawn in their link-quality colour, with the **weakest hop** named. **Clear** removes it. In a device's side panel, **Route to the coordinator…** does the same, with **Show on the Network tab**.

In a remote's side panel, **Check route…** shows the likely path of each of its bindings, with a verdict, **Show on the Map** to draw it there (**Clear route** removes it), and **Scan network again** if the tables are old.

## Suggestions

Devices that hang on a single weak link, battery devices with a poor parent, routers that are the parent of several battery devices, and where an extra router would help.

## Messages to Home Assistant

How many messages each device sends a minute, now, over the last hour and usually{% if zha %}, and which clusters they're mostly on.{% else %}. With Zigbee2MQTT these are the messages it publishes for each device, so clusters aren't shown.{% endif %} A device flooding the network, or one using the coordinator's address, is flagged in red. See [The network is slow or flooded](../problems/network-flooded.md).

![Messages to Home Assistant: the busiest devices first](../assets/zbm/messages.png)

## Address conflicts

A device using the coordinator's address (0x0000), or two devices sharing an address, is flagged.

The tables are a snapshot: Zigbee re-chooses routes all the time. Treat the map as a guide, not proof.
