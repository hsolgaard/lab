# The network is slow or flooded

When commands arrive late or get lost across the whole network, one device sending far too many messages is a common cause. A plug reporting power every second, or a faulty device using the coordinator's address, can slow everything down.

!!! note "{% if zha %}Needs Experimental features{% else %}Needs Count messages per device{% endif %}"
    Turn on **{% if zha %}Experimental features{% else %}Count messages per device{% endif %}** under the integration's **Configure**.{% if not zha %} It's on by default.{% endif %}

## Find the chatty device

On the **Network** tab, **Messages to Home Assistant** shows how many messages each device sends a minute, now and over the last hour, {% if zha %}and which clusters they're mostly on.{% else %}(the messages Zigbee2MQTT publishes for it).{% endif %} It's flagged in red when:

- a device is sending far more than it usually does, or more than 60 a minute;
- messages come from **0x0000**, the coordinator's own address. A device is probably using it, which can confuse the whole network.

The coordinator's own counters (such as failed sends) are shown too, where the radio provides them.

It counts only what reaches the coordinator, not traffic between other devices, and keeps the counts in memory for an hour.

## Fix it

- A device reporting too often: change its reporting settings on its Home Assistant device page, or power it off for a minute to see if the network recovers.
- A device using 0x0000: unplug it, then reset it and pair it again. **Scan network** also flags two devices sharing a network address.
