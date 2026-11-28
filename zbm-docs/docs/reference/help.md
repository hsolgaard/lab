# Get help or suggest an idea

## Something isn't working

1. Check [Something's wrong](../problems/index.md) and the [FAQ](faq.md).
2. Search the [existing issues](https://github.com/hsolgaard/zha-bindings-manager-integration/issues?q=is%3Aissue): someone may have reported it.
3. [Open an issue](https://github.com/hsolgaard/zha-bindings-manager-integration/issues/new). Include your Home Assistant and ZHA Bindings Manager versions, what you did, and what you expected.

For problems in the card, open the browser's developer console and look for lines starting `[ZHA Bindings Manager]`: they contain the full request and response. For the integration, turn on debug logging:

```yaml
logger:
  default: warning
  logs:
    custom_components.zha_bindings_manager: debug
```

## An idea for a new feature

Ideas are very welcome. Most of what's in ZHA Bindings Manager started as someone's suggestion. Check the [existing issues](https://github.com/hsolgaard/zha-bindings-manager-integration/issues) first, and give a 👍 to one that matches. Otherwise, [open a new one](https://github.com/hsolgaard/zha-bindings-manager-integration/issues/new) and say what you're trying to do, not just what to build.

## Talk about it

- [Home Assistant community forum thread](https://community.home-assistant.io/t/zha-bindings-manager-1-0-see-diagnose-and-manage-zigbee-direct-bindings-in-zha/1030616)
- Email: [lab@solgaard.uk](mailto:lab@solgaard.uk)
