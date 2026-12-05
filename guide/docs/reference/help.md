# Get help or suggest an idea

## Something isn't working

1. Check [Something's wrong](../problems/index.md) and the [FAQ](faq.md).
2. Search the [existing issues]({{ integration_repo }}/issues?q=is%3Aissue): someone may have reported it.
3. [Open an issue]({{ integration_repo }}/issues/new). Include your Home Assistant and {{ product }} versions,{% if not zha %} your Zigbee2MQTT version and adapter,{% endif %} what you did, and what you expected.

For problems in the card, open the browser's developer console and look for lines starting `[{{ product }}]`: they contain the full request and response. For the integration, turn on debug logging:

```yaml
logger:
  default: warning
  logs:
    custom_components.{{ domain }}: debug
```

## An idea for a new feature

Ideas are very welcome. Most of what's in {{ product }} started as someone's suggestion. Check the [existing issues]({{ integration_repo }}/issues) first, and give a 👍 to one that matches. Otherwise, [open a new one]({{ integration_repo }}/issues/new) and say what you're trying to do, not just what to build.

## Talk about it

{% if forum %}- [Home Assistant community forum thread]({{ forum }})
{% endif %}- Email: [lab@solgaard.uk](mailto:lab@solgaard.uk)
