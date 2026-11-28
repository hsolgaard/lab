# Limitations

Good to know before you rely on it.

- **Scans are snapshots.** Bindings are read when you scan, at night and after button presses, not continuously.
- **Battery devices sleep.** They need waking (press a button) before they can be read or changed. Many actions queue for their next press.
- **Large binding tables** sometimes come back only partly. It's marked, and a rescan usually gets the rest.
- **Binding Health checks structure,** not whether devices can hear each other or actually use a binding.
- **Supported-command checks** depend on the device answering. Some don't, and an empty answer is inconclusive.
- **The community database only knows what's been shared.** A missing result is a gap, not proof a device can't do something. It needs internet access from your browser.
- **The Network tab is a guide.** Routing tables are a snapshot, and battery devices are only seen through their parent.
- **Settings backups** only cover settings ZHA has a definition for.
- **It needs zha-toolkit,** which it uses to read and change binding tables.
- **Administrators only:** the sidebar page is only shown to admins, because it can change your network.
