# Bindings on device pages

Each ZHA device that controls, or is controlled by, another device or a group gets two extra entities on its normal Home Assistant device page, under **Diagnostic**:

- **Bindings:** for example *Controls 2 · Controlled by 1*. Its attributes list the names, such as *Kitchen spots (On/Off, Level Control)*, and a link to the device in ZHA Bindings Manager.
- **Rescan bindings:** reads the device's binding table again. For a battery device, press a button on it first.

Devices whose only bindings are the routine ones to the coordinator get nothing, to keep the number of entities down. Switch it off with **Show bindings on each device's page** under Configure.
