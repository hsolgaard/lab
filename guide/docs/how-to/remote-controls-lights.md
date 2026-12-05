# Make a remote control some lights

The guided setup binds a remote or wall switch to the devices it should control, checks the remote stored the bindings, and asks you to test it. It works for lights, plugs, blinds and curtains.

## Steps

1. Open the remote's side panel (click its name anywhere) and choose **Set up what this controls…**. You can also start from the Groups tab with **Add a remote…** or **New group for a remote…**.
2. **Tick the devices** it should control. For a multi-gang switch, first choose which **Button (endpoint)**. A device without the Groups cluster is marked *can't join groups*.
3. **Choose how it controls them:**
    - **Directly**: a binding from the remote to each device. Best for one device, or for remotes that don't support group bindings.
    - **Through a group**: one binding to a {{ system }} group, and the devices join the group. Best for several devices: one message switches them all at once, and you can change the group later without touching the remote.

    The card marks one as *suggested*, based on how many devices you chose and what other owners of the same remote reported.

    ![Choosing the devices and how to control them](../assets/zbm/setup-choose.png)
4. **Review and confirm.** It creates or reuses the group, binds the remote's On/Off, Level Control and Colour Control (leaving out any the devices can't use), then reads the remote's binding table to check they're there.

    A battery remote is usually asleep: press one of its buttons when asked, then **Bind now**. While the card checks the remote's table, press a button again so it answers. If the devices already respond, **It already works: skip the check** goes straight to the test. If the remote didn't answer, **Check again**, or **It already works: test it**.

    ![Review: what other users found, and the clusters to bind](../assets/zbm/setup-review.png)

    ![Wake a battery remote just before binding](../assets/zbm/setup-bind.png)
5. **Test it.** Press the remote's buttons, and say whether **all**, **some** or **none** of the devices responded.

    ![The result, with Share result](../assets/zbm/setup-result.png)

Want full control over endpoints and clusters instead? **Use the Advanced tab instead** at the first step takes you to the [Advanced tab](../features/advanced.md) with the remote filled in.

## If it didn't work

"Stored" isn't the same as "working". Some remotes store a binding and then never use it, for example remotes that only send to groups, or ignore groups.

- **None responded:** the result offers **Remove what this set up**, which removes only the bindings this run added, checks they're gone, and can delete the group it created. Then try the other method: directly instead of a group, or the other way round.
- **Some responded:** check the ones that didn't are powered and on the network. [A binding looks right but does nothing](../problems/binding-does-nothing.md) has more.

## Share what you found

At the end you can share the result with the community database: the remote's model and firmware, the method you used, and whether it worked. That's how the *suggested* method gets better for the next person. See [Help the community database](share-with-the-community.md).
