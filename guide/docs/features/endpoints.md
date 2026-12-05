# Endpoints and supported commands

![Endpoints and clusters of a 3-gang switch](../assets/zbm/endpoints.png)

Open a device's side panel, then **Show endpoints…**. The view is built from a live scan of the device:

- each endpoint's input and output clusters;
- what each endpoint controls, what controls it, and its groups;
- reporting-only and unclassified relationships;
- detached-relay state where Home Assistant exposes it;
- make, model,{% if zha %} quirk,{% else %}{% endif %} power source, addresses and firmware;
- a product photo where one is available, or a diagram of its endpoints;
- **Physically wired to**: an optional note per endpoint (Light, Fan, Outlet / socket, Heating / valve, Cover / curtain…), for your own reference. It's saved with the rest of the card's data and sends nothing to the device.

**Show device photo** fetches a product photo from zigbee2mqtt.io, which needs internet access. Untick it to use the diagram instead and make no outside requests. **Open in Home Assistant** opens the device's own page.

{% if zha %}## Check supported commands

A binding can be correct and still do nothing, because the receiving device's firmware doesn't implement the command the remote sends. **Check supported commands** asks the device directly. Each cluster then lists every known command as supported or not supported.

Each endpoint has its own **Check supported commands**; **Check all endpoints** runs them one after another. A battery device must be awake for the whole check: press a button just before starting, and every few seconds until it finishes. **Stop waiting** stops showing a check as in progress (nothing more is sent to the device).

Some devices don't answer this question at all; an empty answer is reported as inconclusive, not as "supports nothing".

## Is a firmware update worth it?

Once a check has read your device's firmware version, the view compares it with the [community database](capability-explorer.md). If someone has scanned the same model on newer firmware, it shows your version, the newest one seen, and **New capabilities since your version**: the commands the newer firmware accepts that yours doesn't. If nothing was added, it says so (a newer version may still fix bugs). If you're on the newest version anyone has shared, it says that too.

Home Assistant itself only tells you an update exists. This tells you what you'd gain from it.

!!! note "Use 1.13.5 or later for this"
    Before 1.13.5, this list could include commands your device already had: scans shared by older versions of the card recorded commands under different names, and the comparison matched them by name. It now matches them by number, so only real differences are listed.

To compare any two firmware versions of a model, use **Compare firmware** in the [Capability Explorer](capability-explorer.md).

{% else %}## Check supported commands

Each endpoint has **Check supported commands**, and **Check all endpoints** runs them one after another. With Zigbee2MQTT this reads the endpoint's clusters and attributes from the device. Zigbee2MQTT can't ask a device which commands it supports yet, so commands aren't checked, and the view says so.

A battery device must be awake: press a button just before starting, and every few seconds until it finishes.

To see what changed between firmware versions of a model, use **Compare firmware** in the [Capability Explorer](capability-explorer.md).

{% endif %}Completed {% if zha %}checks{% else %}scans{% endif %} can be shared with **Share scan to community database** at the bottom of the view. For a scan too big for a pre-filled GitHub issue, **Copy JSON & open issue** copies it so you can paste it in. See [Help the community database](../how-to/share-with-the-community.md).
