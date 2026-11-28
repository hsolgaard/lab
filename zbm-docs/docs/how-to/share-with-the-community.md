# Help the community database

The [Zigbee Capabilities database](https://zigbee.solgaard.uk) collects what devices can really do, so the next person knows before they buy. It's open to everyone (CC0) and only as good as the number of people who contribute. Two minutes of your time on a device helps.

Nothing is ever sent automatically. Each contribution is a pre-filled GitHub issue that you review and submit with your own GitHub account. No addresses, names or network details are included.

## Share a device's capabilities

1. Open the device's side panel, then **Show endpoints…**.
2. Select **Check supported commands**. The card asks the device which commands its firmware actually supports. For a battery device, press a button just before starting and every few seconds until it finishes.
3. Select **Share scan to community database**, review the issue and submit it.

The side panel says whether a model is in the database yet.

## Answer "How does it behave?"

A scan shows what a device says it can do, not whether it stays connected, what a press really sends, how it behaves after a power cut, or how long its batteries last. Every device's side panel has **How does it behave? Help the next person**: a minute of questions with preset answers.

It starts with what you use the device for, because a rocker wired to a light and the same rocker used as a remote get different questions. There's an optional 1 to 5 rating ("ignoring price, how good is it at what you use it for?") and room for a tip.

Answers are kept per firmware and per use. Free text is reviewed before it's shown.

You don't even need ZHA Bindings Manager: there's a [GitHub form](https://github.com/hsolgaard/zigbee-capabilities/issues/new?template=device-answers.yml) with the same questions.
