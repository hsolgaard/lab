# Map and floor plan

![The Map](../assets/zbm/map.png)

The **Map** shows every {{ system }} device and group, and the bindings between them:

- arrows from the device that sends to the device (or group) that receives, coloured by cluster: On/Off, Level Control, Colour and so on;
- a group drawn as a box, with lines to its members;
- lost bindings as dashed red lines, and bindings not yet confirmed as dashed lines.

## Show and hide

The row above the Map has tick boxes for what to show: **Coordinator**, **Routers**, **End devices**, **Groups** and **Unbound devices** (devices with no bindings to show). Two more change which bindings are drawn:

- **Hide coordinator bindings** (on by default): almost every device is bound to the coordinator so Home Assistant hears it. Those are rarely what you're looking for, so they're hidden here and on the Bindings tab.
- **Show reporting-only bindings** (off by default): bindings a device uses to report its own state, such as a light reporting to a group it's in, rather than to control anything.

![The Map's tick boxes, with Filters open](../assets/zbm/map-filters.png)

**Filters ▾** narrows it further by **Type**, **Manufacturer** and **Area**; **Clear type / manufacturer / area filters** undoes them. The search box in the toolbar also narrows the Map to matching devices. Your choices are saved, and apply to the Floor Plan too.

**－**, **Fit** and **＋** zoom (so does the mouse wheel), and **⛶** goes full screen. Drag the background to move around.

Where names would overlap, the less important ones are hidden (a note under the Map says how many). Point at a device to see its name, or zoom in and they come back.

## Do things on the Map

- **Click a device** to open its [side panel](side-panel.md).
- **Drag a device** to move it. Positions are saved.
- **Drag a device onto another**, or onto a group, to create a binding. See [Create a binding](../how-to/create-a-binding.md).
- **Click a line** for **Binding details**: what it is, **Remove binding**, and (with the Network tab on) **Show route on the Map**: the hops its commands take, with the weakest one named. A line from a group to one of its lights is group membership, with **Open the Groups tab**.

<figure markdown>
![Binding details, after clicking a line](../assets/zbm/binding-details.png){ width="560" }
</figure>

A small 🕹 badge means the device also switches something itself, such as a load wired to a relay, in addition to what its bindings show.

## Floor Plan

The **Floor Plan** tab shows the same on a picture of your house, one floor at a time if you use Home Assistant's floors. See [Use my floor plan](../how-to/floor-plan.md).
