# Solgaard Lab

Source of [lab.solgaard.uk](https://lab.solgaard.uk): my Home Assistant and Zigbee projects, and device reviews.

## The guides

Two guides are built with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) from the same pages in `guide/docs/`:

- [ZHA Bindings Manager](https://lab.solgaard.uk/zha-bindings-manager/), from `guide/zbm.yml`;
- [Zigbee Network Manager](https://lab.solgaard.uk/zigbee-network-manager/) (for Zigbee2MQTT), from `guide/znm.yml`.

Both inherit `guide/base.yml` (theme and extensions). Each sets its own name, menu (`nav:`) and words under `extra:`, used in the pages through [mkdocs-macros](https://mkdocs-macros-plugin.readthedocs.io/):

- `{{ product }}`, `{{ system }}`, `{{ sidebar }}`, `{{ url_path }}`, `{{ domain }}`, `{{ card_type }}`, `{{ integration_repo }}` and so on, for words that differ;
- `{% if zha %} … {% else %} … {% endif %}` for passages that only apply to one of them.

A page about a ZHA-only feature (firmware update servers) is left out of the Zigbee Network Manager guide with `exclude_docs:` in `znm.yml`, so a link to it from a shared page fails that build. Both use the same screenshots, in `guide/docs/assets/`.

Preview one:

```bash
pip install -r requirements.txt
mkdocs serve -f guide/zbm.yml
mkdocs serve -f guide/znm.yml
```

`.github/workflows/pages.yml` publishes everything on each push to `main`: the hand-built pages as they are, and both guides. `mkdocs build --strict` fails on broken links or an unknown variable, so a mistake stops the publish rather than going live. GitHub Pages must be set to deploy from **GitHub Actions**.
