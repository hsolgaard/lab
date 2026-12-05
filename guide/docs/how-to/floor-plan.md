# Use my floor plan

The **Floor Plan** tab shows devices and bindings on a picture of your house. The Network tab uses the same plan for link quality.

## Set it up

1. Put an image of your floor plan in Home Assistant's `www` folder, for example `config/www/floorplan.png`. PNG, JPG and SVG all work.
2. On the **Floor Plan** tab, enter `/local/floorplan.png` as the **Image URL** and select **Set image**.
3. **Drag each device** from the *Unplaced devices* list onto its spot. Drag a placed device to move it; click it (without dragging) to send it back to the list.

![The Floor Plan tab](../assets/zbm/floorplan.png)

**Marker size** makes the device markers bigger or smaller if they look out of scale on your plan.

## More than one floor

1. In Home Assistant, go to **Settings → Areas, labels & zones → Floors** and add a floor for each level, with its level number (0 for the ground floor, 1 for the first, and so on).
2. Under **Areas**, open each area and choose its floor. Devices take their floor from their area.
3. Reload the page. A **Floor** picker appears on the Floor Plan tab: choose a floor, set its image and place its devices.

<figure markdown>
![The Floor picker](../assets/zbm/floors.png){ width="360" }
</figure>

Your existing plan becomes the lowest floor's plan, so nothing is lost. The Network tab can then show one floor at a time, or **All floors** in one picture, with the links between floors.

With the integration's shared storage on, the plan and placements are the same in every browser.
