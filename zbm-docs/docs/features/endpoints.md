# Endpoints and supported commands

![Endpoints and clusters of a 3-gang switch](../assets/zbm/endpoints.png)

Open a device's side panel, then **Show endpoints…**. The view is built from a live scan of the device:

- each endpoint's input and output clusters;
- what each endpoint controls, what controls it, and its groups;
- reporting-only and unclassified relationships;
- detached-relay state where Home Assistant exposes it;
- make, model, quirk, power source, addresses and firmware;
- a product photo where one is available, or a diagram of its endpoints;
- **Physically wired to**: an optional note per endpoint (Light, Fan, Outlet / socket, Heating / valve, Cover / curtain…), for your own reference. It's saved with the rest of the card's data and sends nothing to the device.

**Show device photo** fetches a product photo from zigbee2mqtt.io, which needs internet access. Untick it to use the diagram instead and make no outside requests. **Open in Home Assistant** opens the device's own page.

## Check supported commands

A binding can be correct and still do nothing, because the receiving device's firmware doesn't implement the command the remote sends. **Check supported commands** asks the device directly. Each cluster then lists every known command as supported or not supported.

Each endpoint has its own **Check supported commands**; **Check all endpoints** runs them one after another. A battery device must be awake for the whole check: press a button just before starting, and every few seconds until it finishes. **Stop waiting** stops showing a check as in progress (nothing more is sent to the device).

Some devices don't answer this question at all; an empty answer is reported as inconclusive, not as "supports nothing".

**Compare My Device** compares your device's answer with what the community has seen for the same model and other firmware versions.

Completed checks can be shared with **Share scan to community database** at the bottom of the view. For a scan too big for a pre-filled GitHub issue, **Copy JSON & open issue** copies it so you can paste it in. See [Help the community database](../how-to/share-with-the-community.md).
