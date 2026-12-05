# Card or integration?

{{ product }} comes in two forms that run the same card and share one version number. Install one, not both.

| | **Integration** (recommended) | **Card only** |
|---|---|---|
| Install | HACS (Integration{% if not zha %}, as a custom repository{% endif %}), restart, then **Add integration** | HACS (Dashboard{% if not zha %}, as a custom repository: `{{ card_repo }}`{% endif %}). No restart. |
| Where your data is saved | In Home Assistant, the same in every browser | Only in the browser you're using |
| Sidebar page | Added automatically | Set up yourself, on a dashboard |
{% if zha %}| Lost bindings, settings backups, replace, update servers, Network tab | Yes | No |{% else %}| Lost bindings, settings backups, replace | Yes | No |
| Network tab | Yes | Yes |{% endif %}
| Notices when a removed device leaves bindings behind | Yes | No |
| Bindings on device pages, Activity entries | Yes | No |
| After an update | Restart Home Assistant | Hard-refresh each browser |

Choose the **integration** unless you'd rather not add one and are happy with the map, table and health check in a single browser.

If you have both installed, the integration raises a Repairs notice: remove the card from **HACS → Dashboard** and restart.

## The card on your own dashboards

The sidebar page needs no dashboard. To put the card on one of your own dashboards as well, turn on **Load the card on every page** under the integration's Configure, then add:

```yaml
type: custom:{{ card_type }}
```

That option is off by default, because every dashboard page then loads the card, including on phones that never open it.
