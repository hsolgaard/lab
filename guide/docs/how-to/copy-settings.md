# Copy settings to another device

Set up one wall switch the way you like (power-on behaviour, detached relays, network LED) and copy it to others.

1. Open the side panel of the device that's set up, and under **Configuration** select **Back up now**.
2. Select **Apply to another device…**.
3. Choose the target. Devices of the same model are listed first, but any device works: only settings the target also has are offered.
4. The table shows each saved setting next to what the target has now. Settings that differ are ticked; untick anything you don't want.
5. Select **Write** (it says how many, such as **Write 2 settings**). Each setting is written and read back, and you see per setting whether it was **restored**, **refused** by the device, or **didn't stick**.

<figure markdown>
![Copying a wall switch's detached-relay settings to another of the same model](../assets/zbm/copy-settings.png){ width="760" }
</figure>

If the firmware has changed since the backup, a note says so: a setting can mean something different, or be refused, on other firmware. Settings the target didn't answer for show as *couldn't read* and aren't ticked.

If the two devices have different endpoints, you're asked which endpoint on the target matches each one on the source.

## Keep a backup as a file

**Export** saves a backup as a file, and **Import…** loads one into a device's backups, for example to keep a known-good setup, or to move it to another Home Assistant.

## What isn't copied

{% if zha %}Only settings ZHA has a definition for are saved, because there's no safe way to write the others. Identity, groups, scenes, time and firmware-update settings are never copied.{% else %}Only settings Zigbee2MQTT lists for the device are saved, because there's no safe way to write the others. Controls such as on/off and brightness are never copied.{% endif %} See [Settings backups](../features/settings-backups.md).
