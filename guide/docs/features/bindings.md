# Bindings and Binding Health

![The Bindings tab](../assets/zbm/bindings.png)

The **Bindings** tab lists every binding from the last scan: **Source**, **Type**, **Area**, **Manufacturer / Model**, **Cluster**, **Target** and **Health**. Click a column heading to sort by it, and a source or target name to open that device's [side panel](side-panel.md).

Coordinator bindings are hidden by default, as on the Map. Untick **Hide coordinator bindings** on the Map to list them here too.

## Binding Health

The bar at the top counts every binding by its health: **Valid**, **Info**, **Warning**, **Error** and **Lost**. The chips above the table filter to **All**, **Problems Only**, **Errors**, **Warnings** or **Info**.

Click a binding's health to see **What's wrong**, **Why it matters** and **Next steps**, with **Rescan now** to read the device again, or **Forget** for leftovers from a removed device. Every finding is listed in [What a Binding Health finding means](../problems/binding-health.md).

<figure markdown>
![A binding's health details. For a problem, it also says what's wrong, why it matters and what to do.](../assets/zbm/health-detail.png){ width="560" }
</figure>

Binding Health is a structural check: it confirms that what a binding refers to still exists in {{ system }} and makes sense. It doesn't prove the devices can hear each other.

## Banners above the table

When there's something to act on, a banner says so:

- **Lost bindings**: bindings a device had before and doesn't now, with **Show**, **Check again** and **Put all back**. Each row has **Put back** and **Removed on purpose**. See [Lost bindings](lost-bindings.md).
- **Bindings to devices no longer in {{ system }}**: with **Show**, **Move to a new device…** (if you've replaced it) and **Unbind all**. See [Tidy up bindings I don't want](../how-to/remove-bindings.md).
- **Saved bindings from removed devices**: leftover data in the card, not on your network, with **Forget all**.
- **Changes not confirmed yet**: a bind or unbind a sleeping device hasn't confirmed, with **Check again** and **Dismiss**.

## One device's bindings

Type a device's name in the search box, or choose **Show its bindings** in its side panel. The table then shows every binding the device is involved in, with a **Direction** column and an **All** / **Outbound** / **Inbound** switch: outbound is what it controls, inbound is what controls it. **Add binding from** *the device* opens the [Advanced tab](advanced.md) with it as the source.

![The Bindings tab showing one remote's bindings](../assets/zbm/bindings-one-device.png)

## Remove a binding

Each row has **Unbind**. The card removes the binding, then reads the device again to confirm it's gone. Wake a battery remote first by pressing a button.

## Export and print

**Export CSV**, **Export JSON** and **Print / Save as PDF** take what the table currently shows, filters included. Handy for a record of your setup before a big change, or to attach to a question on the forum. Printing uses the browser's print window, which may need pop-ups allowed for Home Assistant.

## Scanning

**Scan bindings** in the toolbar reads every device's binding table. A device's own **Rescan** (in the Devices tab, or **Rescan now** in a health finding) reads just that one. Battery devices are usually asleep: press a button to wake them first. A device with a very large table may return only part of it; that's marked, and a rescan usually gets the rest. More in [Scanning, the toolbar and ⚙ settings](../reference/toolbar-and-settings.md).
