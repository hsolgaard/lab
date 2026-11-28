# Endpoints and supported commands

![Endpoints and clusters of a 3-gang switch](../assets/zbm/endpoints.png)

Open a device's side panel, then **Show endpoints…**. The view is built from a live scan of the device:

- each endpoint's input and output clusters;
- what each endpoint controls, what controls it, and its groups;
- reporting-only and unclassified relationships;
- detached-relay state where Home Assistant exposes it;
- make, model, quirk, power source, addresses and firmware;
- a product photo where one is available, or a diagram of its endpoints;
- an optional note of what each endpoint is wired to, for your own reference.

## Check supported commands

A binding can be correct and still do nothing, because the receiving device's firmware doesn't implement the command the remote sends. **Check supported commands** asks the device directly. Each cluster then lists every known command as supported or not supported.

Some devices don't answer this question at all; an empty answer is reported as inconclusive, not as "supports nothing".

**Compare My Device** compares your device's answer with what the community has seen for the same model and other firmware versions.

Completed checks can be shared with the community database. See [Help the community database](../how-to/share-with-the-community.md).
