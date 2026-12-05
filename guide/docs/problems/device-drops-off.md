# A device keeps dropping off

A device that goes unavailable, responds late or misses commands usually has a poor link to the rest of the network.

!!! note "{% if zha %}Needs Experimental features{% else %}The Network tab is in beta{% endif %}"
    The Network tab is in beta.{% if zha %} Turn on **Experimental features** under the integration's **Configure**.{% endif %}

## Check its signal

{% if zha %}On the **Devices** tab, add the **LQI**, **RSSI** and **Last seen** columns with **Columns…**, and sort by them. Devices with a low LQI, or that ZHA hasn't heard from in a while, are the ones to look at first. For battery devices, add **Parent** to see which router each one talks through.{% else %}Zigbee2MQTT's own frontend shows each device's link quality and when it was last seen. On the **Devices** tab here, add **Parent** with **Columns…** to see which router each battery device talks through.{% endif %}

## Look at its links

1. Open the **Network** tab and select **Scan network**. {% if zha %}It reads each router's neighbour and routing tables, one at a time.{% else %}It asks Zigbee2MQTT for its network map.{% endif %}
2. Lines between routers are coloured by link quality (LQI): green is good, amber fair, red weak.
3. Under **Route to the coordinator**, choose the device. The hops its messages take to Home Assistant are drawn on the plan, and the **weakest hop** is named.

![Route to the coordinator](../assets/zbm/network-route.png)

**Suggestions** below point at devices that hang on a single weak link, and where an extra router would help.

## Battery devices

Battery devices don't route; each talks through a **parent** router. They're drawn as small dots joined to their parent. A battery remote with a weak link to its parent misses commands and drains its battery faster. A router nearer to it usually helps.

If a parent router is switched off at the wall, its battery devices lose contact until they find a new parent. The suggestions name routers that are the parent of several battery devices.

## Things to try

- Add a mains-powered router (a smart plug is often the easiest) between the device and its weakest link.
- Move the coordinator away from USB 3 ports, Wi-Fi routers and metal.
- After a change, select **Read these routers again** to see the new routes.

The tables are a snapshot: Zigbee re-chooses routes all the time. Treat the map as a guide, not proof.
