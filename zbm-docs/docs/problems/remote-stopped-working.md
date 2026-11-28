# A remote stopped working

A remote or wall switch that used to control its lights and now doesn't can have several causes. The first one to rule out, because it's quick to check and fix, is that it has **lost its bindings**: it was reset, lost its binding table after a firmware update, or dropped them. If its bindings are still there, the cause is something else, such as its commands not reaching the lights; see the end of this page.

## 1. Look for lost bindings

Open the **Bindings** tab. If ZHA Bindings Manager has noticed a binding go missing, it's at the top, in red, struck through, with when it was noticed.

![A lost binding in the table and the remote's side panel](../assets/zbm/lost-binding.png)

Nothing there? The remote may not have been read since. Wake it (press a button) and select **Rescan** for it on the Devices tab, or select **Check again** on the banner.

## 2. Put it back

Select **Put back** on the row, or **Put all back**. The binding is recreated and the remote read again to confirm. A battery remote that's asleep is put back at its next button press.

If it was removed on purpose, select **Removed on purpose** instead, and it's no longer expected.

## 3. Stop it happening again

In the remote's side panel, under **If it loses a binding**, choose **Put back automatically**. Lost bindings are then restored as soon as they're noticed, and logged. If it keeps happening (more than 3 times in a day), it stops and tells you instead, because something keeps removing them.

For remotes that miss presses now and then, also tick **Switch the lights from Home Assistant if a press doesn't reach them**: if a light bound directly hasn't changed within 2 seconds of a press, Home Assistant switches it.

## Bindings are there, but it still doesn't work

Then it's not a lost binding. See [A binding looks right but does nothing](binding-does-nothing.md). If the remote stops working **without** losing anything, and removing and re-adding the binding fixes it, see [Experimental and evidence features](../features/experimental.md#address-changes-and-missed-presses): there's a theory about that, and you can help test it.
