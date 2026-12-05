# See which remote switched a light

A remote bound to a light switches it directly, so Home Assistant's **Activity** (called the Logbook in older versions) normally just says *Spots turned on*, with no idea why.

Turn on **Say in the logbook which remote switched a light** under the integration's **Configure**. When a light changes within 3 seconds of a press on a remote bound to it, directly or through a group, the light's **Activity** says, for example:

> **Spots turned on by Hall dimmer (direct binding)**

## How it knows

Most remotes are also bound to the coordinator when {{ system }} pairs them; that's how their presses reach Home Assistant. A remote sends each command to everything bound for that cluster, so Home Assistant hears the press too.

## Limits

- Only On/Off, Level Control and Colour Control presses count. Holding a dimmer gives one *dimmed* entry, not one per step.
- Changes Home Assistant made itself, from the UI, a script or an automation, are never put down to a remote.
- A remote that isn't bound to the coordinator can't be heard. Turn off **Hide coordinator bindings** on the Bindings tab to see which ones are.
