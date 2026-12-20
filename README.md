# Project Showcase Assets

SVG banners, headers and other decorations for GitHub profiles and project READMEs.

## Structure

- `drafts/<project>/<element>/<element>-v001.svg` + `notes.md` (one line per version: what changed) — work in progress with full history.
- `assets/<project>/<asset>/` — accepted asset: `<asset>-dark.svg`, `<asset>-light.svg`, `README.md`.
- `assets/shared/` — palette, fonts, logos and reusable parts.
- `actions/<name>/` — generators for SVGs that need GitHub Actions: `action.yml`, `generate.mjs`, `template.svg`, `README.md`.

## Usage

### Static asset

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/<user>/project-showcase-assets/v1/assets/<project>/<asset>/<asset>-dark.svg">
  <img src="https://raw.githubusercontent.com/<user>/project-showcase-assets/v1/assets/<project>/<asset>/<asset>-light.svg" alt="Project banner">
</picture>
```

Or download the SVG file and keep it in your repository.

### Generated asset

```yaml
name: Generate SVG
on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:
jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - uses: <user>/project-showcase-assets/actions/<name>@v1
```

## Versioning

Releases are tagged `v1`, `v2`, ...; pin to a tag so changes here do not alter your README.

## License

MIT, see [LICENSE](LICENSE).
