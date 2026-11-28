# Bind two devices by hand

For anything the guided setup doesn't cover, you can create a single binding yourself.

## On the Map

1. Open the **Map** (or the **Floor Plan**).
2. **Drag the source device** (the one that sends commands, such as a remote) **onto the target** (such as a light), or onto a group.
3. Choose the **source endpoint**, **target endpoint** and **cluster**. The card suggests clusters the source sends and the target receives.
4. Confirm. The card binds it with zha-toolkit, then **reads the source's binding table again** to check the binding is really there.

A battery remote that's asleep can't be read straight away, so its new binding shows as **not confirmed yet**, as a dashed line on the Map. Click the line to check again once you've woken the remote. Unconfirmed bindings are remembered for up to 14 days.

## On the Advanced tab

For multi-endpoint devices, unusual clusters, coordinator bindings or a cluster ID of your own, use the **Advanced** tab. It gives you every endpoint and cluster, and judges the result by the device's binding table afterwards, as the Map does.

## Things to know

- A binding only works if the source actually **sends** that command and the target **accepts** it. A binding can be stored and still do nothing. [Endpoints and supported commands](../features/endpoints.md) shows what a device's firmware really supports.
- Devices have limited room for bindings, often 8 to 16. A binding that doesn't fit shows as failed.
