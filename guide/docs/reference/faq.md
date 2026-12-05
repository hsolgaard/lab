# FAQ

{% if zha %}**Does it work with Zigbee2MQTT?**
Not this one: it's built on ZHA. [Zigbee Network Manager]({{ other_guide }}) is the same tool for Zigbee2MQTT, built from the same code, and is in beta. The [community database](https://zigbee.solgaard.uk) is useful whatever you use.{% else %}**Does it work with ZHA?**
Not this one: it's built on Zigbee2MQTT. [ZHA Bindings Manager]({{ other_guide }}) is the same tool for ZHA, built from the same code. The [community database](https://zigbee.solgaard.uk) is useful whatever you use.

**Do I still need Zigbee2MQTT's own frontend?**
For pairing devices, firmware updates and Zigbee2MQTT's settings, yes. {{ product }} changes bindings and groups through Zigbee2MQTT's own requests, so its frontend shows the same.{% endif %}

**Will scanning slow my network down?**
A full scan reads each device once, a few at a time. On a network of about 60 devices it takes a minute or two. Avoid running it repeatedly. The Network tab's scan reads only routers, one at a time, and only when you ask.

**Does it change anything on its own?**
Only if you ask it to: **Put back automatically** for lost bindings, and the weekly settings backup (which only reads). Everything else waits for you.

**What happens if I uninstall it?**
Your bindings stay on your devices; {{ product }} only reads and changes them. Its saved data is removed with it.

**Why do some devices show "Never scanned" or "Failed"?**
Usually a sleeping battery device. Press a button on it, then **Wake & rescan**.

**Why is my remote's binding to the coordinator hidden?**
Every device has those, so they're hidden by default. Untick **Hide coordinator bindings** to see them.

**Which devices support binding?**
It depends on the device and its firmware, and makers rarely say. Search the [community database](https://zigbee.solgaard.uk), and share your own devices to help.

**Is it free?**
{% if zha %}Yes. From 1.15 the card is under the GNU AGPL v3.0 (1.14 and earlier under MIT) and the integration under MIT. Both are in the default HACS store.{% else %}Yes, under the GNU AGPL v3.0. It's installed from HACS as a custom repository.{% endif %}
