# Changelog

What changed in HouseAds2, newest first. Versions are the git tags; the notes for 1.0.0.1 to 1.0.0.16 come from their GitHub releases.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Docs: README rewritten in plain English, with a new share and support footer and a "You might also like" row of other apps. The hire and sponsor text was removed.

## [2.0.0] - 2026-11-16

### Added

- Material 3 banner, interstitial and rating dialog that follow your app's theme, light and dark.
- A new demo app, with light and dark screenshots.
- JitPack builds with JDK 17.
- Docs: a Sponsor button and a paid support section in the README.

### Changed

- Rewritten in Kotlin with the same package and method names, so Java and Kotlin apps keep working.

### Removed

- Picasso and AsyncTask, so no image or networking library is added to your app.

### Fixed

- Status bar icons and padding in the demo app.

## [1.0.0.16] - 2021-01-02

### Fixed

- Minor issues.

## [1.0.0.15] - 2020-03-14

### Fixed

- A minor bug.

## [1.0.0.14] - 2020-03-14

### Fixed

- A minor bug.

## [1.0.0.13] - 2020-03-14

### Added

- New ways to place the banner.

## [1.0.0.12] - 2019-12-22

### Added

- Add your own views above the app list in the interstitial.

## [1.0.0.11] - 2019-12-02

### Fixed

- A minor bug.

## [1.0.0.10] - 2019-10-15

### Added

- `setMenInBlack(true)` shows the dialog buttons in the main text colour.

## [1.0.0.9] - 2019-10-13

### Fixed

- The rating dialog.
- Scrolling of the app list.

## [1.0.0.8] - 2019-09-27

### Fixed

- Item heights in the app list.

## [1.0.0.7] - 2019-09-27

### Added

- Shuffle the apps in the interstitial list.

## [1.0.0.6] - 2019-09-21

### Added

- Change the banner ad automatically on a timer, or by hand.

## [1.0.0.5] - 2019-09-04

### Added

- A rating dialog.
- Set your own share text.

### Fixed

- A minor bug.

## [1.0.0.2] - 2019-08-09

### Fixed

- Ads for the app that shows them are removed properly.

## [1.0.0.1] - 2019-08-06

### Added

- First release: a banner ad and an interstitial with a list of your own apps, loaded from a JSON file you host.
- The app that shows the ads is left out of its own ads.
- A neutral button in the interstitial.

### Removed

- The GSON library.
