# A light responds to the wrong switch

A light that switches with a switch it shouldn't, or with two switches, almost always has a binding nobody remembers making, often left behind by re-pairing or by a remote's Find & Bind.

## Find what controls it

1. Open the light's side panel. **Controlled by** lists every device and group that's bound to it.
2. Or type the light's name in the search box on the **Bindings** tab: it filters to every binding the light is involved in, with a **Direction** column (Outbound, Inbound).

Don't forget **groups**: if the light is in a group, every remote bound to that group controls it. The **Groups** tab shows which remotes are bound to each group.

## Fix it

- An unwanted binding: **Unbind** it. See [Tidy up bindings](../how-to/remove-bindings.md).
- The light shouldn't be in a group: **Remove** it on the Groups tab.
- A group {{ system }} doesn't know about, made by Find & Bind: it's listed under **Groups only on devices** on the Groups tab.

## Wired to one switch, bound to another

Some devices, such as SONOFF switch modules, have a switch wired to them **and** take commands over Zigbee. If the wired switch toggles a light you didn't expect, check its **detached relay** setting in the [settings backup](../features/settings-backups.md) or on its Home Assistant device page. The side panel's **Show endpoints…** shows what each endpoint is wired to and bound to.
