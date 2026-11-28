# Solgaard Lab

Source of [lab.solgaard.uk](https://lab.solgaard.uk): my Home Assistant and Zigbee projects, and device reviews.

## ZHA Bindings Manager guide

The guide at [lab.solgaard.uk/zha-bindings-manager](https://lab.solgaard.uk/zha-bindings-manager/) is built with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) from `zbm-docs/`. Pages are Markdown under `zbm-docs/docs/`; the menu is `nav:` in `zbm-docs/mkdocs.yml`.

Preview it:

```bash
pip install -r requirements.txt
mkdocs serve -f zbm-docs/mkdocs.yml
```

`.github/workflows/pages.yml` publishes everything on each push to `main`: the hand-built pages as they are, and the guide built into `/zha-bindings-manager/`. `mkdocs build --strict` fails on broken links, so a broken link stops the publish rather than going live. GitHub Pages must be set to deploy from **GitHub Actions**.
