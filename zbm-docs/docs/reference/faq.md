# FAQ

**Does it work with Zigbee2MQTT?**
No, it's built on ZHA. The [community database](https://zigbee.solgaard.uk) is useful whatever you use.

**Will scanning slow my network down?**
A full scan reads each device once, a few at a time. On a network of about 60 devices it takes a minute or two. Avoid running it repeatedly. The Network tab's scan reads only routers, one at a time, and only when you ask.

**Does it change anything on its own?**
Only if you ask it to: **Put back automatically** for lost bindings, and the weekly settings backup (which only reads). Everything else waits for you.

**What happens if I uninstall it?**
Your bindings stay on your devices; ZHA Bindings Manager only reads and changes them. Its saved data is removed with it.

**Why do some devices show "Never scanned" or "Failed"?**
Usually a sleeping battery device. Press a button on it, then **Wake & rescan**.

**Why is my remote's binding to the coordinator hidden?**
Every device has those, so they're hidden by default. Untick **Hide coordinator bindings** to see them.

**Which devices support binding?**
It depends on the device and its firmware, and makers rarely say. Search the [community database](https://zigbee.solgaard.uk), and share your own devices to help.

**Is it free?**
Yes, MIT licensed, and in the default HACS store.
