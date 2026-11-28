# Map and floor plan

![The Map](../assets/zbm/map.png)

The **Map** shows every ZHA device and group, and the bindings between them:

- arrows from the device that sends to the device (or group) that receives, coloured by cluster: On/Off, Level Control, Colour and so on;
- a group drawn as a box, with lines to its members;
- lost bindings as dashed red lines, and bindings not yet confirmed as dashed lines.

**Filters** narrow it down by role, entity type, manufacturer or area. By default, the routine bindings every device has to the coordinator are hidden, so you see only real control relationships.

## Do things on the Map

- **Click a line** to see the binding, unbind it, or (with the Network tab on) **Show route on the Map**: the hops its commands take, with the weakest one named.
- **Drag a device onto another**, or onto a group, to create a binding. See [Bind two devices by hand](../how-to/bind-by-hand.md).
- **Click a device** to open its [side panel](side-panel.md).

Where names would overlap, the less important ones are hidden (a note under the Map says how many). Hover over a device to see its name, or zoom in and they come back.

A small 🕹 badge means the device also switches something itself, such as a load wired to a relay, in addition to what its bindings show.

## Floor Plan

The **Floor Plan** tab shows the same on a picture of your house, one floor at a time if you use Home Assistant's floors. See [Use my floor plan](../how-to/floor-plan.md).
