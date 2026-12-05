# Experimental and evidence features

{% if zha %}## Experimental features

Turn on **Experimental features** under the integration's **Configure** for the [Network tab](network.md), a route check for each binding, and a count of messages per device. They're still being tested, and may change or go away.{% else %}## Messages per device

**Count messages per device** (on by default) counts the messages Zigbee2MQTT publishes for each device, so a device flooding the network stands out on the [Network tab](network.md). The counts are kept in memory only.{% endif %}

## Address changes and missed presses

Some remotes stop controlling a light although the binding is still in their table, and removing and re-adding it fixes it. One theory is that the light's short network address changed, and the battery remote, which never heard the new address, keeps sending to the old one.

**Record address changes and missed presses** (on by default) collects the evidence to test that:

- every device's network address is recorded over time, from {{ system }}'s own data, with no extra radio traffic;
- when a remote's On, Off or Toggle doesn't reach a light it's bound to directly within 2 seconds, it's logged, with whether the light's address changed since the last press that worked;
- a notice on the Bindings tab when either happens, with **Share anonymously…**.

The shared report has every device's make, model, firmware, power source and role, the address changes and the missed presses, with devices numbered and no addresses, names, areas or times of day. You review it before it's sent, as a GitHub issue to the community database.

It's read-only: nothing is sent to your devices.
