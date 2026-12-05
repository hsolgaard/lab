# Manage groups

A {{ system }} group is a set of devices that switch together. A remote bound to a group controls all of them with one message, and you can change which lights are in it without touching the remote.

![The Groups tab](../assets/zbm/groups.png)

The **Groups** tab lists every group with its lights and the remotes bound to it.

- **Add lights…** and **Remove** change the members straight away, using {{ system }}'s own group commands. Every remote bound to the group controls the new set of lights.
- **Add a remote…** binds a remote to the group with the guided setup, the group already chosen.
- **New group for a remote…** picks a remote and its lights, and creates a group (or reuses one with exactly those lights).
- **Delete group…** removes the bindings to it first. See [Tidy up bindings](remove-bindings.md#a-group-you-no-longer-need).

## Groups only on devices

Some remotes create groups on the devices themselves with Find & Bind, so {{ system }} doesn't know them. These are listed under **Groups only on devices**. **Add to Home Assistant** creates a {{ system }} group with the same number; then add its lights with **Add lights…**.

## Lights that can't join groups

A device can only be in a group if it has the Groups cluster, and some relay modules don't (the SONOFF ZBMINIL2, for example). They're shown greyed out, with the reason, and the guided setup binds them directly instead.
