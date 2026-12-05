# Lost bindings

Bindings can vanish without anyone noticing: a device is reset or re-paired, loses its binding table after a firmware update, or just drops them now and then. A remote then simply stops working.

With the integration, **Watch for lost bindings** (on by default) watches for this.

## How it works

- It remembers the bindings each device had, starting from your scans.
- **Every** later read of the device is compared with that: a scan in the card, the nightly check, **Rescan bindings** on its device page, a check after a button press.
- A binding missing from a successful read is **lost** straight away. A device that doesn't answer never makes anything lost.
- Unbinding in {{ product }} is never counted as lost.

## When it checks

At 03:17 every night it reads each watched device. Battery devices are asleep then, so they're checked at their next button press instead, at most once every 20 hours.

![A lost binding in the table and the remote's side panel](../assets/zbm/lost-binding.png)

## Where it tells you

- At the top of the **Bindings** tab, as red rows with **Put back** and **Removed on purpose**, and a banner with **Put all back** and **Check again**.
- A **Lost** count in Binding Health, and dashed red lines on the Map.
- In the device's side panel.
- One issue under **Settings → System → Repairs**, whose **Submit** puts them all back.

## Putting them back

Putting back binds them again and reads the device to check. A battery device that's asleep is queued and done at its next button press.

<figure markdown>
![The If it loses a binding setting in a device's side panel](../assets/zbm/lost-setting.png){ width="560" }
</figure>

Per device, in its side panel: **Off**, **Tell me** (the default) or **Put back automatically**. Automatic put-back is logged, and stops after 3 times in a day with a Repairs issue instead: something keeps removing them.

## Bindings to the coordinator

Most devices are bound to the coordinator: that's how their readings and presses reach Home Assistant. By default these aren't watched, because {{ system }} sets them up again itself when a device is paired or reconfigured, so they come and go for routine reasons.

If one goes missing, though, Home Assistant stops getting that device's readings (a plug's energy, for example) and nothing tells you. To be told, switch on **Also watch bindings to the coordinator** under the integration's [options](../reference/options.md). Switching it off again forgets them, lost ones included.

Putting a coordinator binding back restores the binding, but not always the device's reporting settings. If readings still don't arrive, reconfigure the device {% if zha %}from its ZHA device page.{% else %}in Zigbee2MQTT (its **Reconfigure** button).{% endif %}

## Presses that don't reach the lights

**Switch the lights from Home Assistant if a press doesn't reach them** (per remote, off by default): when the remote sends On, Off or Toggle and a light it's bound to directly hasn't changed within 2 seconds, Home Assistant switches it, logs it, and checks the remote's bindings straight away.

It doesn't apply to group bindings (a light missing one group message hasn't lost a binding), and Toggle only counts when the lights were all on or all off before the press. It needs lights that report their state promptly.

## After a device is removed and paired again

When a device is paired again, it's noticed and offered **Restore everything**. See [Reset or re-pair a device](../how-to/re-pair-a-device.md).
