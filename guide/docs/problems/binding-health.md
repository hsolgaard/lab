# What a Binding Health finding means

**Binding Health**, at the top of the Bindings tab, checks every binding for problems and explains each in plain English: what's wrong, why it matters, and what to do. Select a finding to read it.

It's a **structural** check: it verifies that what a binding refers to still exists in {{ system }}. It doesn't prove the devices can hear each other, or that they use the binding. For that, see [A binding looks right but does nothing](binding-does-nothing.md).

Findings come in three levels: **errors** (it can't work), **warnings** (it probably doesn't do what you think) and **info** (worth knowing, usually fine). Lost bindings are shown alongside.

| Finding | Level | What it means | What to do |
|---|---|---|---|
| Looks structurally valid | Valid | The source, target, endpoint and cluster all check out. | Nothing. |
| Lost | Lost | The device had this binding before and doesn't now, and it wasn't removed in {{ product }}. | **Put back**, or **Removed on purpose**. See [A remote stopped working](remote-stopped-working.md). |
| Target device no longer exists | Error | The binding points at a device that's been removed. Its commands go nowhere, and it uses a binding slot. | Pairing it again? Leave it. Gone? **Unbind** it, or **Unbind all** above the table. |
| The source device no longer exists | Error | Leftover saved data from a device that's been removed. | **Forget** it. The next full scan clears it too. |
| The target endpoint no longer exists | Warning | Usually after the target was re-paired or reconfigured. | Unbind it and bind again to a valid endpoint. |
| The destination no longer supports … | Warning | The target doesn't accept that cluster on that endpoint, so it won't understand the commands. | Check the device's capabilities, or bind again. |
| Duplicate binding | Warning | The same binding twice. Harmless, but uses a slot. | Unbind one. |
| No device in the group supports … / the group has no members | Warning | A group binding where no member accepts that cluster, or the group is empty. | Add the right devices to the group, or remove the binding. |
| Some devices in the group support … | Info | Only some members accept that cluster, so only they react. | Fine if that's what you want. |
| Group isn't a Home Assistant group | Info | A binding to a group {{ system }} doesn't know, often made by a remote's Find & Bind. Members still get the commands. | **Groups → Groups only on devices → Add to Home Assistant**, or remove it if unused. |
| Standard coordinator reporting binding | Info | Devices bind to the coordinator so Home Assistant gets their updates. Normal. | Nothing. Hidden by default. |
| Unusual binding | Info | Structurally fine but uncommon, such as a Basic binding, or one the source can only report on. | Check it's what you meant. |
| Manufacturer-specific cluster | Info | A maker's own cluster (0xFC00 and up). It isn't checked. | Nothing. |
| Did not respond during the scan | Info | The device didn't answer, so this binding couldn't be checked. It may be fine. | Wake it and rescan. |
| Only part of the table could be read | Info | A later page of the binding table timed out; what was read is valid. | Rescan the device. |

Each finding has a **Rescan** button for the device involved, so you can check whether it's still true.
