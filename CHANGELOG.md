# Changelog — esispqosd

## [1.0.1] — 2026-12-17

### Changed
- Brand footer switched to the Matokipedo footer v1 used on every Ed site: dark bar, rounded logo, grey "Live infrastructure monitoring by" with **Matokipedo** in bold gold. Lite pages carry the same footer.

## [1.0.0] — 2026-12-04

### Added
- First release of the Eswatini ISP Tracker (site code `sz`), built from the current Namibia
  site (naispqosd 1.0.0) so it starts with every fix and feature of the other sites:
  shared Supabase backend with offline outbox, phone/email contact with E.164 conversion,
  automatic speed test, community translations, Lite pages, IODA national connectivity
  signal, independent-tracker header and footer.
- **Providers (6):** MTN Eswatini, Eswatini Mobile, Eswatini.net (EPTC), Real Image
  Internet, Jenny Internet, Starlink. Only MTN publishes a subscriber count
  (1,036,699, 2024); the rest stay blank rather than guessed, each with its source.
- **Languages:** English and siSwati (the two official languages). siSwati is blank
  until community translations come in; no site in the family has a siSwati draft.
- 12 towns across Hhohho, Manzini, Lubombo and Shiselweni, matching the shared city_regions table.
- `+268` phone box (8-digit numbers). Provider suggestion from the number is off until
  operator ranges are verified.
