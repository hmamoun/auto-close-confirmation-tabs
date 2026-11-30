# Changelog

## 1.1.3

- Fixed the watcher being permanently disabled after a failed close request, and re-armed it after back/forward cache restores.
- Content-script registration is now updated in place so a failure keeps the previous working script.
- Legacy settings are validated before migration.
- Added permission justifications for Chrome Web Store review.
- Styled the options page and replaced the Snowflake-specific placeholder and prefilled text with generic ones.
- Refreshed the icon, screenshots and promotional images.

## 1.1.2

- Added page-title and current-tab-position sorting to the open-tab picker.

## 1.1.1

- Added a general-purpose store name and description.
- Added a public launch page, support guide, and privacy policy.
- Added Chrome Web Store listing artwork.

## 1.1.0

- Added multiple host and confirmation-text rules.
- Added per-rule countdowns from 3 to 20 seconds.
- Added a visible countdown on matched pages.
- Added open-tab selection and selected-text capture.
- Added editing and removal for individual rules.
- Migrated the earlier single-host setting into a rule.

## 1.0.0

- Added automatic closing for one Snowflake dbt confirmation text.
