# Tidy up bindings I don't want

Old bindings use up room in a device's binding table (often only 8 to 16 slots), and a binding to a device that's gone sends commands to nobody.

## Remove one binding

On the **Bindings** tab select **Unbind** on its row, or click the line on the **Map** and choose **Remove binding**. For a binding on a particular endpoint or cluster, the [Advanced tab](../features/advanced.md) has **Unbind** too. The card reads the device's table again to confirm it's gone. Wake a battery remote first by pressing a button.

<figure markdown>
![Remove binding, after clicking a line on the Map](../assets/zbm/binding-details.png){ width="560" }
</figure>

Unbinding in {{ product }} is never reported as a [lost binding](../features/lost-bindings.md). If you remove one some other way, select **Removed on purpose** when it shows up as lost.

## Bindings to a device you've removed

When you remove a device that others are still bound to, Home Assistant shows a notification naming them.

- **Pairing it again?** Ignore the notice: a re-paired device keeps its address, so the bindings work again, and the notice goes by itself.
- **Gone for good?** On the **Bindings** tab, select **Unbind all** in the banner above the table, after waking any battery devices. Or **Move to a new device…** if it's been replaced.

## A group you no longer need

On the **Groups** tab, **Delete group…** first lists any bindings that still point at the group. **Unbind them, then delete** removes those bindings and only then deletes the group. If some can't be removed, it says why for each device, such as a battery remote that's asleep.

## Leftover rows

A full **Scan bindings** forgets saved data for devices that are no longer in {{ system }}. Until then, each leftover row has a **Forget** button, and the banner above the Bindings table has **Forget all**. This only tidies the card's own saved data; nothing is sent to your devices.

Search for a removed device and the banner offers the clean-up for just that one: forget its saved data, or unbind what still points to it.
