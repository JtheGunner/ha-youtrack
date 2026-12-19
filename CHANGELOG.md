# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Every release now carries a `youtrack.zip` asset, so HACS installs from the release and shows a download count.
- A link preview image with the project logo for sharing the GitHub repository.

## [1.1.10] - 2026-11-27

### Added

- A query sensor can list every matching issue in its attributes: enter `0` as the limit. The limit is now
  accepted up to 500 instead of 25, and the sensor state still shows the real number of matches.

### Fixed

- Entering a number outside the allowed range for the issue limit of a query sensor or for the update interval
  now shows a message in the language of the interface instead of an English one from Home Assistant.

## [1.1.9] - 2026-11-27

### Changed

- Starting and reloading the integration is much faster with several projects. The projects load at the same time
  instead of one after the other, the knowledge base is read in the background (its entities are unavailable until
  that first read has finished), and a reload brings the open issues up to date with a small request instead of
  reading all of them again.
- The German translation says "Issue" instead of "Ticket", in entity names, setup dialogs, services and errors. Entity IDs of existing installations do not change.

## [1.1.8] - 2026-11-11

### Fixed

- The logo is no longer cropped in HACS. The 1x brand images were exported as only a part of the artwork, which showed
  a shifted, cut-off logo in the HACS list and update dialog. `scripts/build-brand` now exports them completely.

## [1.1.7] - 2026-11-11

### Changed

- New logo: a dark badge with metallic "HA" / "YT" lettering and two pink shapes behind it, in light and dark
  variants. The SVG sources live in `docs/brand`, and `scripts/build-brand` regenerates the PNGs.

## [1.1.6] - 2026-10-25

### Added

- **Add project** now lets you tick several projects and adds all of them in one step. An empty selection shows a
  hint instead of closing silently.

### Fixed

- Adding several projects in quick succession reloads the integration once instead of once per project. Before, a
  project added while the previous reload was still running was not set up.

## [1.1.5] - 2026-10-25

### Fixed

- Removing a project while the integration is still reloading no longer logs "Can't add entities to unknown subentry"
  errors for the binary sensor, event, sensor and to-do platforms.

## [1.1.4] - 2026-10-25

### Fixed

- The Assist search tools no longer fail completely when one configured project was deleted or renamed in YouTrack; that
  project is skipped and the others still answer. The search still fails if every project fails or if the token is rejected.

## [1.1.3] - 2026-10-25

### Changed

- The README installation section leads with searching for YouTrack in HACS and keeps the custom repository steps as a fallback.

## [1.1.2] - 2026-10-24

### Fixed

- Removing query sensors uses a checkbox list, so it is clear which sensors are selected, and submitting
  without a selection shows a hint instead of silently doing nothing.

## [1.1.1] - 2026-10-24

### Security

- The Assist search tools reject searches with unbalanced brackets, which could have escaped the restriction to the
  configured projects, and drop any result from a project that is not set up.

## [1.1.0] - 2026-10-24

### Added

- An LLM API for Assist conversation agents: search issues, search and read knowledge base articles, and,
  only when allowed in the options, create issues.
- Opt-in watched issues: a search (a tag or issue ids) whose unresolved matches each get a sensor, at most 25.
  Sensors of resolved or no longer matching issues are removed.
- A calendar per project with the due dates of unresolved issues, for projects that have a `Due Date` field.
- Diagnostics include the state of each project's knowledge base.
- README: use cases and known limitations.
- Gold quality scale declared in the manifest.
- Evaluation of push updates through a YouTrack workflow (`docs/webhook-evaluation.md`).

## [1.0.0] - 2026-10-24

First stable release: the entities, actions and options are now covered by semantic versioning.

### Changed

- At most 6 requests to YouTrack run at the same time, regardless of the number of projects.

### Added

- Brand assets (icon and logo, light and dark) shown in Home Assistant and HACS.
- A repair issue when a configured project no longer exists in YouTrack; confirming it removes the project.
  The remaining projects keep loading.
- Renamed projects are picked up automatically.
- Devices of projects that are no longer set up can be deleted from the device page.

## [0.3.0] - 2026-10-24

### Added

- Knowledge base sensors per project: article count and the last updated article with the latest five as attributes.
- Actions `youtrack.search_articles` and `youtrack.get_article`, which return their result as a response.
- Example: a script that looks up a knowledge base article and sends it as a notification.

## [0.2.0] - 2026-10-24

### Added

- Examples: a project dashboard and two automation blueprints (notify on more critical issues, create an
  issue for an entity that stays unavailable).
- Actions: `youtrack.create_issue`, `add_comment`, `transition`, `assign` and `log_work`.
- To-do lists: the open issues of each project and the issues of each query sensor. Checking or unchecking
  an item changes the issue state (configurable); creating issues from new items is an opt-in option.
- Issue activity events: an event entity per project and `youtrack_issue_*` bus events for created,
  updated, resolved, reopened and commented issues. Existing history is not replayed.
- Unresolved issues of each project are cached and refreshed with small `updated:` delta requests; a full
  reload every 12 polls drops deleted and moved issues.
- Query sensors: add, edit and remove named YouTrack searches per project. Each one is a sensor with the
  match count and the first issues as attributes.

## [0.1.0] - 2026-10-24

First release.

### Added

- Setup of a YouTrack instance with URL and permanent token, including reauthentication and reconfiguration.
- Projects are added as subentries; every project is a device.
- Issue count sensors per project: total, open, resolved, unassigned, overdue, created and resolved in the
  last 7 days, critical open.
- Binary sensors for overdue issues and critical open issues.
- Configurable polling interval (1 to 60 minutes).
- Diagnostics with redacted secrets, English and German translations.
