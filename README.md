# GitHub Theme

A Home Assistant theme in the colors of GitHub, with light and dark mode in one theme. It continues [GitHub Light Theme](https://github.com/einschmidt/github_light_theme) and [GitHub Dark Theme](https://github.com/einschmidt/github_dark_theme) by [@einschmidt](https://github.com/einschmidt), which are no longer updated.

> [!NOTE]
> This project is mainly developed by AI.

| Light | Dark |
| --- | --- |
| ![Dashboard in light mode](docs/light.png) | ![Dashboard in dark mode](docs/dark.png) |

## Installation

Tested with Home Assistant 2026.12.

### Marketplace

The Marketplace is built into Home Assistant 2026.11 and newer.

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=Baschtel14&repository=ha-github-theme&category=theme)

Or go to **Settings → Marketplace**, select **Add from link** and enter `https://github.com/Baschtel14/ha-github-theme`. Custom repositories need a connected GitHub account.

### HACS

For Home Assistant 2026.10 and older.

1. Open HACS, then the three-dot menu, and select **Custom repositories**.
2. Add `https://github.com/Baschtel14/ha-github-theme` with the type **Theme**.
3. Download the theme.

### Manual

Copy `themes/github-theme.yaml` into the `themes` folder of your configuration and run the action `frontend.reload_themes`.

## Usage

Open your user profile and select **Github Theme**. Light or dark mode follows your device, or can be set there.

If the theme is not listed, check that `configuration.yaml` contains these lines:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

If you copied the theme by hand before, delete the old file. Otherwise the same theme name exists twice.

## License

[MIT](LICENSE) for the work in this repository. The theme is based on [GitHub Light Theme](https://github.com/einschmidt/github_light_theme) and [GitHub Dark Theme](https://github.com/einschmidt/github_dark_theme) by [@einschmidt](https://github.com/einschmidt), which do not state a license.
