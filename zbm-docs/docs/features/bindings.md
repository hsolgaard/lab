# Bindings and Binding Health

![The Bindings tab](../assets/zbm/bindings.png)

The **Bindings** tab lists every binding: source, type, area, make and model, cluster, target and health. Search it, sort it, filter it to **Problems only**, **Errors**, **Warnings** or **Info**, and export it as CSV, JSON or a PDF.

## Binding Health

The bar at the top counts every binding by its health, and each row says what's wrong in plain English: what, why it matters, and what to do. See [What a Binding Health finding means](../problems/binding-health.md).

Binding Health is a structural check: it confirms that what a binding refers to still exists in ZHA. It doesn't prove the devices can hear each other.

## Lost bindings

Bindings a device had before and doesn't now are listed first, in red, with **Put back** and **Removed on purpose**. See [Lost bindings](lost-bindings.md).

## One device's bindings

Type a device's name in the search box, or choose **Show its bindings** in its side panel, and the table shows every binding it's involved in, with a **Direction** column: **Outbound** (what it controls) and **Inbound** (what controls it).

## Scanning

**Scan bindings** reads every device's binding table. A device's own **Rescan** reads just that one. Battery devices are usually asleep: press a button to wake them first. A device with a very large table may return only part of it; that's marked, and a rescan usually gets the rest.
