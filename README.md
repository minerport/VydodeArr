# VydodeArr

VydodeArr is a personalized, modern movie-library manager based on the open-source [Radarr](https://github.com/Radarr/Radarr) project.

The project keeps Radarr's proven movie monitoring, Usenet and BitTorrent integrations, importing, organization, quality upgrades, and automation while developing a distinct user experience focused on personalization, accessible navigation, rich movie cards, and a customizable dashboard.

## Current direction

- Light, dark, OLED, and system-aware themes
- Custom accent colors and interface density
- Personalized poster and card presentation
- Collapsible responsive navigation
- Global command palette
- Configurable media dashboard
- Mouse, keyboard, and touch accessibility

## Development branches

- `develop` tracks the stable base for this fork.
- `feature/personalized-ui-foundation` contains the initial personalized UI work.
- `feature/vydodearr-branding` introduces the VydodeArr identity.

## Upstream relationship

VydodeArr is an independent fork and is not affiliated with or endorsed by the Radarr project. Upstream Radarr remains available as a fetch-only Git remote so security fixes and compatible improvements can be incorporated deliberately.

Internal .NET namespaces, executable names, API paths, and data directories remain Radarr-compatible during the foundation phase. This minimizes migration risk and keeps upstream rebases practical. See [BRANDING.md](BRANDING.md) for details.

## License

VydodeArr remains licensed under the GNU General Public License v3.0. The original Radarr contributors retain copyright in their work. See [LICENSE](LICENSE).
