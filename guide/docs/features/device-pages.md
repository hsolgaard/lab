# Bindings on device pages

Each {{ system }} device that controls, or is controlled by, another device or a group gets two extra entities on its normal Home Assistant device page, under **Diagnostic**:

- **Bindings:** for example *Controls 2 · Controlled by 1*. Click it, then **⋮ → Details**, to see the names, such as *Kitchen spots (On/Off, Level Control)*, when it was last rescanned, and a link to the device in {{ product }}.
- **Rescan bindings:** reads the device's binding table again. For a battery device, press a button on it first.

<div class="grid" markdown>

![The Diagnostic card on a wall switch's device page](../assets/zbm/device-page-sensor.png)

![The Bindings sensor's details](../assets/zbm/device-page-details.png)

</div>

Devices whose only bindings are the routine ones to the coordinator get nothing, to keep the number of entities down. Switch it off with **Show bindings on each device's page** under Configure.
