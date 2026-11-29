# Changelog

All notable changes to this project. Versions follow major.minor.patch.

## 1.2.2 (29 November 2026)

### Fixed

- Imported accessibility descriptions such as “Photo by …” are no longer presented as if they were the original Instagram caption.
- Saved-snapshot posts are matched to live Instagram posts by permalink, so an open preview updates with the verified caption as soon as live sync completes.
- If live sync is unavailable, the preview clearly asks for the account token and a refresh instead of showing the accessibility description.

## 1.2.1 (29 November 2026)

### Fixed

- Published-post previews retain the original Instagram caption when a refresh response omits the caption property.
- Opening an older live post with no saved caption requests that post's caption from Instagram and displays it when available.

## 1.2.0 (29 November 2026)

### Added

- Planned-post context menus now include **Swap**, which opens a local file picker and replaces the photo without uploading it.
- Swapping keeps the post's caption, photo tags, schedule, visibility and grid position. For a carousel, it replaces the first cover image.

## 1.1.0 (30 October 2026)

### Added

- In-app update check: on open, the planner reads `version.json` from this repo and shows a dismissible "Update available" banner with the release notes.
- Banner buttons: "View on GitHub" and "Copy update prompt for my agent".
- Settings: "Check for updates on open" toggle, a "Check now" button, and the current version number.
- `SETUP.md` section "For agents: checking for updates": the agent asks the user first, backs up the folder, replaces only the files listed in `version.json`, and never touches exports, images or `.env`.
- `version.json` release file and a maintainer note in `README.md` on releasing updates.

### Privacy

- The update check sends no settings, credentials, plans, cookies or referrer, times out after 5 seconds, and never downloads or replaces files by itself.

## 1.0.0 (30 October 2026)

- First versioned release. The update-check implementation was initially labelled 1.0.0 before its release number was corrected to 1.1.0.

## 0 (25 October 2026)

- First public release: grid planner, Instagram feed sync, local relay (`server.mjs`) for webhook CORS, and Meta app setup guide.
- Connection-risk acknowledgement required before setup.
