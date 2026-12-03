# Zigbee Capability Explorer

The **Zigbee Capability Explorer** tab answers *what can this device actually do?*, using real scans and owners' answers from the [community database](https://zigbee.solgaard.uk) rather than the maker's claims.

The database's own website also lists [known issues](https://zigbee.solgaard.uk/issues.html) by manufacturer, model and firmware, including which firmware fixed or broke each one, and explains [how to use the data](https://zigbee.solgaard.uk/about.html).

- **Explore my devices** matches your own devices against the database. Each one has a **Community confidence** panel and **Good for** tags such as *Switch things on/off* or *Act as a remote*, so you don't need to know what a cluster is.
- **Find a device** answers *which device should I buy for…?*, with quick searches for common needs (dimming, colour, motion, remotes) and full detail for experts.
- **Compare firmware** shows what changed between two firmware versions of a model, command by command. If someone has seen a newer firmware than yours, it says so.
- What owners answered about how a device behaves is shown alongside.

![Explore my devices: a remote's community confidence, what it can do, and the technical evidence](../assets/zbm/capexp-my-devices.png)

Coverage is limited to devices someone has shared. No result means nobody has scanned it yet, not that it can't do something. Your own devices that aren't in the database yet are listed with **Scan and share**, and a search with no results offers **Contribute a scan**. See [Help the community database](../how-to/share-with-the-community.md).

The database is fetched from GitHub by your browser, so this tab needs internet access. Results are cached for six hours; **⟳ Refresh** fetches them again now.
