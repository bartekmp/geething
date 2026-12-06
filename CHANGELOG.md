# Changelog

All notable changes to Geething are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/). Versioning follows [Semantic Versioning](https://semver.org/).

## [0.10.3](https://github.com/bartekmp/geething/compare/geething-v0.10.2...geething-v0.10.3) (2026-12-06)


### Bug Fixes

* **auth:** rebuild with rotated OAuth client secret ([2b77335](https://github.com/bartekmp/geething/commit/2b77335644c86967c78df6022480ee69abc20bfa))

## [0.10.2](https://github.com/bartekmp/geething/compare/geething-v0.10.1...geething-v0.10.2) (2026-07-03)


### Bug Fixes

* allow escaping sandbox for opening links ([#57](https://github.com/bartekmp/geething/issues/57)) ([523fc9b](https://github.com/bartekmp/geething/commit/523fc9b999977205bf36e539de2edde09d9bc171))

## [0.10.1](https://github.com/bartekmp/geething/compare/geething-v0.10.0...geething-v0.10.1) (2026-06-04)


### Bug Fixes

* **attachments:** use downloads API instead of a.click() in popup ([#55](https://github.com/bartekmp/geething/issues/55)) ([668c3a7](https://github.com/bartekmp/geething/commit/668c3a74c5647239855414147835e3a10cc6a323))

## [0.10.0](https://github.com/bartekmp/geething/compare/geething-v0.9.1...geething-v0.10.0) (2026-06-03)


### Features

* **detail:** collapse attachments when count exceeds 2 ([#54](https://github.com/bartekmp/geething/issues/54)) ([f7d5468](https://github.com/bartekmp/geething/commit/f7d546867e7d28df34434cb444d09d8f3baa58de))
* per-inbox search ([#52](https://github.com/bartekmp/geething/issues/52)) ([d54f646](https://github.com/bartekmp/geething/commit/d54f646973aab36ca77738f0cd2abeb05b018c7b))

## [0.9.1](https://github.com/bartekmp/geething/compare/geething-v0.9.0...geething-v0.9.1) (2026-05-27)


### Bug Fixes

* scrolling the inbox and displaying pagination ([#50](https://github.com/bartekmp/geething/issues/50)) ([9b3858f](https://github.com/bartekmp/geething/commit/9b3858f4b73a489f37f5db211598cbd5736965ac))

## [0.9.0](https://github.com/bartekmp/geething/compare/geething-v0.8.0...geething-v0.9.0) (2026-05-04)


### Features

* mute notifications ([#47](https://github.com/bartekmp/geething/issues/47)) ([3b43796](https://github.com/bartekmp/geething/commit/3b43796680654da67da8749edd93f63efc3ad15b))

## [0.8.0](https://github.com/bartekmp/geething/compare/geething-v0.7.0...geething-v0.8.0) (2026-05-03)


### Features

* add poll guard, cross-account validation, and privacy controls ([#41](https://github.com/bartekmp/geething/issues/41)) ([95324ea](https://github.com/bartekmp/geething/commit/95324eaf99fb29f0bebe22680182359ce5f7f0a5))
* authentication UX ([#43](https://github.com/bartekmp/geething/issues/43)) ([252bce3](https://github.com/bartekmp/geething/commit/252bce3a91ef49dbfb1707377f260ec9f3de3c3c))
* threaded messages ([#45](https://github.com/bartekmp/geething/issues/45)) ([e6a1a12](https://github.com/bartekmp/geething/commit/e6a1a12b3d5372b90ae8c975a6219284801f204f))

## [0.7.0](https://github.com/bartekmp/geething/compare/geething-v0.6.0...geething-v0.7.0) (2026-05-02)


### Features

* attachment support ([#38](https://github.com/bartekmp/geething/issues/38)) ([938a4b7](https://github.com/bartekmp/geething/commit/938a4b7b614c525553b9530e9f9261332b914a65))
* notification sounds ([#40](https://github.com/bartekmp/geething/issues/40)) ([5009bff](https://github.com/bartekmp/geething/commit/5009bff0dc91302e2805e6ab806ba6884bf5717b))

## [0.6.0](https://github.com/bartekmp/geething/compare/geething-v0.5.0...geething-v0.6.0) (2026-04-30)


### Features

* account drag-and-drop reordering ([#31](https://github.com/bartekmp/geething/issues/31)) ([9fe316c](https://github.com/bartekmp/geething/commit/9fe316c7b5003b9296c40871c519aa13b16c7cd7))
* configurable mark-as-read behavior ([#36](https://github.com/bartekmp/geething/issues/36)) ([2af67c9](https://github.com/bartekmp/geething/commit/2af67c94a9ed7640c91ad3f26f84a81830faf09f))
* star marking action ([#32](https://github.com/bartekmp/geething/issues/32)) ([51d54fc](https://github.com/bartekmp/geething/commit/51d54fc0eeb7069f1ebe074af05d254e7ab7b17b))
* watch custom labels per inbox ([#34](https://github.com/bartekmp/geething/issues/34)) ([52e42aa](https://github.com/bartekmp/geething/commit/52e42aa7d639c1dec81a38ad160a4d85ebe78f0e))


### Bug Fixes

* copy sender address, display date in preview ([#28](https://github.com/bartekmp/geething/issues/28)) ([218111a](https://github.com/bartekmp/geething/commit/218111a8e0792b60d8c2de97e35fec6126cafeaf))
* label watching behavior ([#30](https://github.com/bartekmp/geething/issues/30)) ([7b255e4](https://github.com/bartekmp/geething/commit/7b255e49a8543dcfb899f40faa2bb59e6cfd7173))

## [0.5.0](https://github.com/bartekmp/geething/compare/geething-v0.4.0...geething-v0.5.0) (2026-04-29)


### Features

* Formatting, notifications, popup improvements ([#19](https://github.com/bartekmp/geething/issues/19)) ([ecb2c22](https://github.com/bartekmp/geething/commit/ecb2c22924d8819683a598d747dccdedfc1bb1ef))
* preview pagination and message size limits ([#21](https://github.com/bartekmp/geething/issues/21)) ([01afcf4](https://github.com/bartekmp/geething/commit/01afcf48537a4cd7476865ad492f7569c55a0501))


### Bug Fixes

* Make keyboard shortcuts optional ([#22](https://github.com/bartekmp/geething/issues/22)) ([7ba6d2b](https://github.com/bartekmp/geething/commit/7ba6d2becf26128174f3731ba2f9652c9033e477))

## [0.4.0](https://github.com/bartekmp/geething/compare/geething-v0.3.0...geething-v0.4.0) (2026-04-29)


### Features

* set geething.eu as the OAuth redirect ([#16](https://github.com/bartekmp/geething/issues/16)) ([c3c90cc](https://github.com/bartekmp/geething/commit/c3c90cc5edfbe2c03b0fbae74df5e9ef149f449d))

## [0.3.0](https://github.com/bartekmp/geething/compare/geething-v0.2.2...geething-v0.3.0) (2026-04-27)


### Features

* remove faulty sound notifications, add trademarks, hide test button ([#10](https://github.com/bartekmp/geething/issues/10)) ([43c8ffd](https://github.com/bartekmp/geething/commit/43c8ffd24cc904e5ba723a805e5dc7030378b882))

## [0.2.2](https://github.com/bartekmp/geething/compare/geething-v0.2.1...geething-v0.2.2) (2026-04-25)


### Bug Fixes

* released Firefox add-on ([f3e9768](https://github.com/bartekmp/geething/commit/f3e9768fe11aa458df68809e6c8088a596faaffb))

## [0.2.1](https://github.com/bartekmp/geething/compare/geething-v0.2.0...geething-v0.2.1) (2026-04-22)


### Bug Fixes

* **ci:** use PAT for release-please so publish workflow fires on release ([#7](https://github.com/bartekmp/geething/issues/7)) ([9735684](https://github.com/bartekmp/geething/commit/97356840bf1d749cd597c8371076586f5cb6e8da))

## [0.2.0](https://github.com/bartekmp/geething/compare/geething-v0.1.0...geething-v0.2.0) (2026-04-22)


### Features

* **accounts:** per-account label monitoring, mute toggle, and unread badges ([#5](https://github.com/bartekmp/geething/issues/5)) ([a96ca91](https://github.com/bartekmp/geething/commit/a96ca910a02d4a10c85b5df3f4fc3c73a045c5bd))
* **ci:** release-please, AMO publish workflow, and dev seed tooling ([8978f49](https://github.com/bartekmp/geething/commit/8978f496f9a61f6de9011d0bfcbbe5dc4d7caa06))
* **ci:** release-please, AMO publish workflow, and dev seed tooling ([16e7e1b](https://github.com/bartekmp/geething/commit/16e7e1b5246ea9a71502f22c4215e5911d3816b2))
* initial release - multi-account Gmail notifications extension ([475d3c2](https://github.com/bartekmp/geething/commit/475d3c2e53baf17ffb4cbf178c8dd160d8b54758))
* notifications, keyboard nav, onboarding ([#6](https://github.com/bartekmp/geething/issues/6)) ([c91fab1](https://github.com/bartekmp/geething/commit/c91fab1f707229b865667f2103eb079a3e5c9d29))
* state persistence ([#4](https://github.com/bartekmp/geething/issues/4)) ([d39aef5](https://github.com/bartekmp/geething/commit/d39aef55ca940113c2e2488059fea3de09ea9fbd))


### Bug Fixes

* **ci:** add checkout step so prettier can format release-please PR branch ([97e7c95](https://github.com/bartekmp/geething/commit/97e7c95990baff67b7c562d33eafc95093b549ad))
* **ci:** write stub credentials.js before running tests ([a0130f1](https://github.com/bartekmp/geething/commit/a0130f1f2c1e2714973e980dfe2673883fe81822))
* **docs:** add section about OAuth ([#3](https://github.com/bartekmp/geething/issues/3)) ([06c94da](https://github.com/bartekmp/geething/commit/06c94da78bebd0c2fc43b74274269d457bf09fc3))
* release configuration ([68234e9](https://github.com/bartekmp/geething/commit/68234e902abe7c4f99880dd12d9865f77b7deea0))

## [Unreleased]

## [0.1.0] — 2026-04-20

### Added

- Multi-account Gmail support via OAuth 2.0 Authorization Code Flow with PKCE
- Toolbar badge showing total unread count across all accounts (capped at 99+)
- Desktop notifications for new emails with configurable content mode (title only / title + snippet)
- Notification sound via Web Audio API (no bundled binary required)
- Popup with per-account tabs, email list, and inline full-message preview
- Quick actions per email: mark as read, archive, spam, trash, open in Gmail
- Options page: account management, notification settings, poll interval (1–30 min), theme
- Dark / light / auto theme support with system theme tracking
- Auto mark-as-read when opening email preview (configurable)
- Relative timestamps ("2m ago", "1h ago") in email list
- Teal→blue-violet gradient icon at 16, 32, 48, 96, 128 px
- CI workflow: lint, format check, unit tests, web-ext lint, build
- Publish workflow: sign and upload to AMO on GitHub Release
