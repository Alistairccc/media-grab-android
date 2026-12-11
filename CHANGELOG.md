# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.1] - 2026-12-11

### Fixed

- Bilibili share links using the `bili22.cn`, `bili23.cn`, `bili33.cn`, or
  `bili2233.cn` short-link domains are recognized and resolved again.
- TikTok videos are fetched from their canonical page URL, and metadata is
  read from the current `__UNIVERSAL_DATA_FOR_REHYDRATION__` payload when the
  legacy `api-data` script is absent.

## [0.5.0] - 2026-11-09

### Added

- In-app language switching (Follow system / English / 中文) in the overflow
  menu. Fresh installs follow the system language and fall back to English
  when it is not Chinese; the choice is saved locally and applied on launch.
- English UI resources, with Chinese moved to `values-zh`. Parser-generated
  quality labels and fallback titles are localized in the UI, so the English
  build no longer shows Chinese labels such as `无水印`.

## [0.4.0] - 2026-11-07

### Added

- Four selectable dark themes (Aloha Cyan, Midnight Blue, Violet, Warm Ember)
  with a picker in the overflow menu; the choice is persisted locally and
  applied on launch.
- TikTok single-video parsing through the public video page, covering
  `/video/`, `/v/`, and `/embed/` links plus `vm.tiktok.com` and
  `vt.tiktok.com` short links. The visitor session cookies issued by the page
  request are forwarded to the media CDN, which rejects cookie-less downloads.

### Changed

- All UI surfaces, buttons, progress bars, and fallback covers now follow the
  selected theme instead of the fixed NOIR palette.

### Fixed

- The parse button text now meets WCAG AA contrast on every theme via a
  dedicated `onPrimaryDeep` token.

## [0.3.2] - 2026-11-04

### Added

- The link field action becomes `清空` after parsing or saving; it clears the
  link, result card, and stale download state without deleting the saved file.

### Changed

- Increased the inline parse button contrast with a solid deep red (`#C2183F`),
  white label, and a neutral disabled state.

### Fixed

- Clearing or editing a completed result now resets the download manager state,
  so old results no longer reappear after reopening the page.

## [0.3.1] - 2026-11-03

### Added

- The About dialog links to the GitHub repository.

### Changed

- Redesigned adaptive app icon (Media Stack) with a themed monochrome layer.
- Lightened the page background to `#24292E`, with input, card, sheet, and
  dialog surfaces at `#2F363D` / `#373E47` for clearer separation.
- Increased the inline parse button contrast with an accent tint, white label,
  and a neutral disabled state.
- Link input remains editable; removed the custom paste button. Links are
  typed or pasted through the system long-press menu, then parsed with the
  `解析链接` button inside the input field or the keyboard Go key.
- Completion now shows only `已保存完成`; removed the non-functional
  gallery/view actions.

### Removed

- Empty-state illustration and its two hint lines; the idle area is now blank.

## [0.3.0] - 2026-11-02

### Added

- Douyin parsing through the signed web detail API with a WebView-issued guest
  session (`a_bogus` + `x-secsdk-web-signature`).
- Bilibili parsing through `view` + `playurl` (`fnval=1`), including multi-page
  `?p=N` selection.
- Foreground `dataSync` download service with progress, completion, failure, and
  cancel notifications.
- MediaStore output in `Movies/MediaGrab` using `IS_PENDING`.
- Real cover images with Coil; gradient fallback when loading fails.
- Startup cleanup of stale pending MediaStore entries.
- R8/resource-shrunk release build with optional local signing.
- Timber logging, planted only in debug builds; sensitive values are not logged.

### Removed

- Recent downloads / local history. The home screen now focuses on parse,
  download, and save.

### Fixed

- Cancelled or failed downloads delete their pending MediaStore row.
- Release builds no longer require a checked-in signing key.

## [0.1.0] - 2026-11-02

### Added

- Initial Android scaffold, NOIR theme, single-page Compose UI.
- Manual paste, link normalization, and fake parse/download flow.
- Apache-2.0 license, CI, ktlint, lint, and unit tests.
