# Scanning, the toolbar and ⚙ settings

## The toolbar

On the {{ sidebar }} sidebar page, **Guide** at the top right opens this guide's page for the tab you're on, in a new browser tab. For the card on its own, the ⚙ panel's **About** has a link to the guide.


| | |
|---|---|
| **Tabs** | Map, Floor Plan, Bindings, Devices, Groups, Zigbee Capability Explorer, Advanced, and Network (beta){% if zha %} when Experimental features are on{% endif %}. |
| **Search devices…** | Narrows the Map, the Bindings tab and the Devices tab to matching devices. Matches the names you gave devices as well as their {{ system }} names. Hidden on tabs it doesn't apply to; what you typed is kept for when you come back. |
| 🔒 / ☁ | Where the card's data is saved: **This browser only**, or **Shared in Home Assistant**. |
| **⟳ Devices** | Reloads the device list from {{ system }}, for a device you've just paired or renamed. Sends nothing to your devices. |
| **Scan bindings** | Reads every device's binding table. See below. |
| **⚙** | Scan settings, storage and version. See below. |
| **v1.x.x** | The version that's actually running. Click it for the changelog. |

## Scanning

**Scan bindings** reads each device's binding table over Zigbee, several devices at a time. On a network of 60 devices it takes a minute or two. The card remembers the result, so you only need to scan again after changing things outside {{ product }}, or to refresh old data. A full scan also forgets saved data for devices no longer in {{ system }}.

When it's done, a summary says how many devices answered. Battery devices that didn't are listed separately from mains-powered ones, because a sleeping remote is normal and a silent light isn't.

![The summary after a full scan](../assets/zbm/scan-summary.png)

- **A battery device didn't answer:** press a button on it, then use its own **Rescan** on the Devices tab (it says **Wake & rescan** after a failed read).
- **A device answered with part of its table:** it's marked as partial, and the rows it did return are kept. A rescan of that device usually gets the rest.
- **Nothing answered at all:** {% if zha %}check zha-toolkit is installed and working; the card can't read bindings without it.{% else %}check Zigbee2MQTT is running and connected to Home Assistant's MQTT integration, and that the base topic is right.{% endif %}

## ⚙ settings

![The ⚙ panel](../assets/zbm/settings-panel.png)

**Devices scanned at once (full network scan).** How many devices a full scan reads at the same time. Default **10**. Higher can finish sooner when several devices are asleep, but on a real network of about 64 devices, values above 10 to 12 made healthy devices miss answers now and then. Raise it carefully.

**Retries for single-device rescan.** How many times a single-device rescan tries before giving up. Default **2**. Each extra try adds about 45 seconds when a device really isn't answering.

**Storage.** Shows where data is saved, with **Use shared storage** or **Use this browser only** to switch. Switching to shared storage never overwrites data already shared: only what's missing is filled in from this browser.

**About.** The card's version and the integration's, with links to this guide and the changelog. If the two don't match, see [Card or integration?](card-or-integration.md).

## Links to a device or a tab

On the **{{ sidebar }}** sidebar page:

- **`/{{ url_path }}?device=`** followed by a device's IEEE address opens that device's side panel. The Bindings sensor on each device's own page uses this, and so do the Repairs notices.
- **`/{{ url_path }}#bindings`** opens a tab directly, and a reload keeps you on the tab you were on. The names are `map`, `floor-plan`, `bindings`, `devices`, `groups`, `capabilities`, `advanced` and `network`.

Handy for a dashboard button that goes straight to the Bindings tab.

## Small things worth knowing

- The side panel closes with **✕**, or a swipe to the right on a phone.
- **Esc** leaves full screen (the **⛶** button on the Map).
- The card works best full width. Outside the sidebar page, put it in a **Panel** view; a **Sections** view also works.
