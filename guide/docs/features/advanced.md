# Advanced tab

The **Advanced** tab creates and removes single bindings with full control: any source endpoint, any target endpoint, any cluster, and a device, group or the coordinator as the target. It's what the Map opens when you drag one device onto another. See [Create a binding](../how-to/create-a-binding.md) for when to use it rather than the guided setup.

![The Advanced tab](../assets/zbm/advanced-prefilled.png)

## The form

| Field | What to choose |
|---|---|
| **Source device** | The device that sends commands: a remote, switch or sensor. |
| **Source endpoint** | Which part of it. A 3-gang switch has three, one per rocker. |
| **Target type** | **Device**, **Group** (a {{ system }} group) or **Coordinator**. |
| **Target device** / **Target group** | Where the commands should go. |
| **Target endpoint** | For a device: which part of it should receive them, such as one relay of a 2-channel module. |
| **Cluster** | What kind of command: On/Off, Level Control (dimming), Colour Control, Window Covering and so on. |

The **Cluster** list follows the target you pick. It's split in two:

- **Commands it sends**: clusters the source endpoint sends (its output clusters) that the target can act on.
- **Readings it reports**: clusters the source endpoint holds (its input clusters) and can report, such as On/Off state or Metering. These are what bindings to the coordinator usually carry.

Each shows its ID. The list also has:

{% if zha %}- **zha-toolkit default**: leave it to zha-toolkit to bind its usual set of clusters.{% else %}- **Every cluster that fits**: leave it to Zigbee2MQTT to bind every cluster the two have in common.{% endif %}
- **Custom cluster ID…**: type any cluster ID, such as `0x0402` or `1026`. This is an expert option for clusters the device doesn't list as outputs. A device may accept the bind and still never send anything. Bindings like this are hidden on the Map unless you tick **Show reporting-only bindings**.

With a group as the target, a line under the cluster says how many of the group's members can act on that cluster, so you can see straight away if a group of plugs won't respond to Level Control.

![A group as the target: all its members support Level Control](../assets/zbm/advanced-group.png)

## Existing bindings

Next to the form, two lists show what's already there:

- **Existing bindings on this source endpoint**: everything that endpoint already sends to. If the source hasn't been scanned yet, **Scan this device** reads it.
- **Existing bindings pointing at this target**: everything else that already controls the target.

Check them before you bind, to avoid duplicates, or to see why a light responds to a switch you didn't expect.

## Bind and Unbind

**Bind** creates the binding; **Unbind** removes the one that matches the form. Either way, the card reads the source's binding table afterwards and tells you whether the change is really there, or not confirmed yet for a device that's asleep. See [What happens when you select Bind](../how-to/create-a-binding.md#what-happens-when-you-select-bind).

Removing a binding here is never reported as a [lost binding](lost-bindings.md).

## Binding to the coordinator

Most devices are bound to the coordinator when {{ system }} pairs them: that's how their button presses and state reports reach Home Assistant. A remote that's lost its coordinator binding still controls what it's bound to, but Home Assistant no longer hears it. To put one back, choose **Coordinator** as the target and the cluster it should report.

Coordinator bindings are hidden on the Map and the Bindings tab by default. Untick **Hide coordinator bindings** to see them.
