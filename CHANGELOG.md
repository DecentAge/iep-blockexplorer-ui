# Changelog

## [Unreleased]

## [0.4.8] - 2027-01-01
### Changed
- Maintenance and internal updates.

## [0.4.7] - 2026-12-09
### Changed
- Maintenance and internal updates.

## [0.4.6] - 2026-12-02
### Changed
- CSP allows Cloudflare Web Analytics (`static.cloudflareinsights.com`, `cloudflareinsights.com`).
- Stopped caching `env.config.js` in nginx so runtime configuration is always served fresh.

## [0.4.5] - 2026-11-22
### Added
- Added a Content-Security-Policy and a statistics counting script.

### Fixed
- Corrected distribution and statistics data to reflect real values, included finished polls, and fixed deep links.

## [0.4.4] - 2026-10-12
### Changed
- Maintenance and internal updates.

## [0.4.3] - 2026-10-08
### Changed
- Maintenance and internal updates.

## [0.4.2] - 2026-10-05
### Changed
- Header: the explorer tabs Nodes and Blockexplorer sit on the left next to the logo (replacing the Peer Explorer entry among the section tabs), section tabs, search and network label on the right. The opened search field overlays the tabs instead of wrapping the header into a second row; the network label is the outline pill its stylesheet describes.

## [0.4.1] - 2026-07-06
### Changed
- Upgraded to Angular 20 (ng-bootstrap 19, TypeScript 5.8, zone.js 0.15) on Node 22 build images; reproducible npm ci builds with committed package-lock.json.
- UI/styling consistency refinements.
- Network constants are now loaded dynamically at runtime via a new ConstantsService, decoupling them from build-time config.

## [0.3.x and earlier]

# Release 0.3.3

# Release 0.3.2
- added network to website title (mainnet/testnet)
- fixed displayed target value in block list
- added difficulty to block list
- disabled panels to avoid toggling of boxes
- fixed link to peerexplorer
- adjusted font color for better readability
- formatted dates with locale detection


# Release 0.3.1
- moved base app folder to root
- added jshont rc in order to be able to compile the project
- Dockerized the project
- added build docker file
- upgrade dependencies and adjust gulp file
- changed image name to decentage/XXXX:latest
- dependabot config
- add package-lock to gitignore
- adjust browsersync to take port and public path from process env
- using nginx template mechanism now. added .dockerignore file
- removed node_env variable used for npm build
- added default value for NGINX_PATH and remove trailing slash in nginx config template
- relative bower paths
- env.config.js.template and subenv for dev mode
