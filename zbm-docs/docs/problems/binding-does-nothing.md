# A binding looks right but does nothing

The binding is in the table and Binding Health says it's valid, but pressing the button does nothing, or only some things happen (on/off works, dimming doesn't).

Binding Health checks that everything a binding refers to exists. It can't check that the devices actually use it. These are the usual reasons they don't.

## The light doesn't support the command

A binding to Level Control does nothing if the light's firmware doesn't accept the dimming commands the remote sends. Open the **light's** side panel, then **Show endpoints…** and **Check supported commands**: it asks the device which commands its firmware really supports. Unsupported commands are listed as such.

The [Zigbee Capability Explorer](../features/capability-explorer.md) shows what other owners found for the same model and firmware.

## The remote doesn't use that binding

Some remotes only send to groups, and ignore direct bindings. Others ignore groups. Some only send on one endpoint. The [guided setup](../how-to/remote-controls-lights.md) tests this for you, and suggests the method other owners found works for that remote.

## It's bound on the wrong endpoint

Multi-gang switches have an endpoint per button or relay. A binding from endpoint 1 is used by the first button only. **Show endpoints…** shows each endpoint's bindings.

## The message doesn't arrive

A weak link can lose commands, especially from a battery remote with a poor parent. See [A device keeps dropping off](device-drops-off.md) and the [Network tab](../features/network.md)'s **Check route…**.

## It stops working now and then

If removing and re-adding the binding fixes it, see [Address changes and missed presses](../features/experimental.md#address-changes-and-missed-presses).
