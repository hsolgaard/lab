# Replace a device

When a bulb, switch or remote is replaced, everything that pointed at the old one has to move to the new one: bindings on other devices, its own bindings, its groups and its settings. **Replace this device…** does all of it, after checking the new device can actually do the same job.

## Before you start

Pair the new device with {{ system }}. The old one can still be there, or already be dead and removed: the replace works from the saved scans either way.

## Steps

1. Open the **old** device's side panel and choose **Replace this device…**. For a device already removed from {{ system }}, use **Move to a new device…** on the banner above the Bindings table.
2. **Choose the new device.** Devices of the same model, and of the same kind, are listed first.
3. **Check.** Each binding and group is checked against the new device: a light must accept the commands, a remote must be able to send them. Where the community database has confirmed commands for the model, those are used too. You get a verdict:
    - it can do everything;
    - it can do most of it, with what it can't do unticked and explained (a bulb without dimming, a remote that can't send Level Control);
    - or it can't do the job.

    Multi-gang devices get a choice of endpoint.

    <figure markdown>
    ![The Check step: the new device can do everything, with each binding to copy ticked](../assets/zbm/replace-check.png){ width="760" }
    </figure>

4. **Copy.** Bindings on other devices are pointed at the new one, its own bindings are recreated, and it joins the old device's groups. Each is read back to confirm. Battery devices that are asleep get theirs at their next button press.
5. **Copy settings…** compares the old device's last [settings backup](../features/settings-backups.md) with the new device, and writes what you choose.
6. **Clean up.** Remove the bindings still pointing at the old device, take it out of its groups, and optionally remove it from {{ system }}.

Until you clean up, both devices stay bound, so nothing goes dark while you check the new one works.
