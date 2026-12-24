# Changelog

All notable changes to `laravel-ab-av1` will be documented in this file.

## 4.5.0 - 2026-12-24

- Every run now probes its input with laravel-media before ab-av1 opens it, so files in a format laravel-media doesn't allow are refused first.

**Upgrading:** tests that fake every process with a wildcard now need to return JSON for ffprobe, such as `{"streams":[],"format":{}}`.

### What's Changed

* Probe the input before ab-av1 opens it by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/30
* build(deps): Bump shivammathur/setup-php from 2.40.0 to 2.41.0 by @dependabot\[bot\] in https://github.com/foxws/laravel-ab-av1/pull/29
* build(deps): Bump stefanzweifel/changelog-updater-action from 1.13.3 to 1.13.4 by @dependabot\[bot\] in https://github.com/foxws/laravel-ab-av1/pull/28
* build(deps): Bump stefanzweifel/git-auto-commit-action from 7.2.1 to 7.3.1 by @dependabot\[bot\] in https://github.com/foxws/laravel-ab-av1/pull/27

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/4.4.0...4.5.0

## 4.4.0 - 2026-12-12

This release requires laravel-media 1.0. [1.0.0](https://github.com/foxws/laravel-media/releases/tag/1.0.0) is its first stable release, with the same code as [0.10.0](https://github.com/foxws/laravel-media/releases/tag/0.10.0): it adds `Format::pixelFormat()`, fixes a 10-bit pixel format breaking NVENC encodes and checks JPEG and WebP qualities before ffmpeg runs. Apps on laravel-media 0.x stay on 4.3. No code changes were needed here.

### What's Changed

* Require foxws/laravel-media 1.0 by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/26

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/4.3.0...4.4.0

## 4.3.0 - 2026-12-06

This release allows laravel-media 0.9. [0.9.0](https://github.com/foxws/laravel-media/releases/tag/0.9.0) adds animated WebP and GIF previews, `Scale::fitOnBlur()` for pictures on a blurred background, and an expiry per link for signed streams. No changes were needed here.

### What's Changed

* Allow foxws/laravel-media 0.9 by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/25

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/4.2.0...4.3.0

## 4.2.0 - 2026-12-04

This release allows laravel-media 0.8. [0.8.0](https://github.com/foxws/laravel-media/releases/tag/0.8.0) keeps keyframe indexing within PHP's memory limit for long videos, and adds `MEDIA_THREADS` to set the threads of ffmpeg encodes. No changes were needed here.

### What's Changed

* Allow foxws/laravel-media 0.8 by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/24

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/4.1.0...4.2.0

## 4.1.0 - 2026-11-26

This release allows laravel-media 0.7. [0.7.0](https://github.com/foxws/laravel-media/releases/tag/0.7.0) replaces `php artisan media:info` with `php artisan media:doctor`, which checks ab-av1 next to ffmpeg and ffprobe. A missing ab-av1 is only a warning there, since it's only needed when you encode with it. The docs now point to `media:doctor`.

### What's Changed

* Pin the changelog workflow's actions and add the 4.0.0 entry by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/21
* Remove auto-merge and the workflow that commits style fixes by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/22
* Allow foxws/laravel-media 0.7 by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/23

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/4.0.0...4.1.0

## 4.0.0 - 2026-11-23

This release requires PHP 8.5 or newer. PHP 8.4 is no longer supported, and PHP 8.6 is now tested in CI. Stay on the previous major version if you still run PHP 8.4.

It also allows laravel-media 0.6, which includes [0.6.1](https://github.com/foxws/laravel-media/releases/tag/0.6.1) with security fixes.

### What's Changed

* Drop PHP 8.4 and add PHP 8.6 by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/19
* Allow foxws/laravel-media 0.6 by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/20

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/3.1.3...4.0.0

## 3.1.3 - 2026-11-12

### What's Changed

* Support laravel-media 0.5 by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/18

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/3.1.2...3.1.3

## 3.1.2 - 2026-10-26

### What's Changed

* Allow laravel-media 0.4 by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/17

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/3.1.1...3.1.2

## 3.1.1 - 2026-10-14

### What's Changed

* build(deps): Bump shivammathur/setup-php from 2.37.2 to 2.40.0 by @dependabot\[bot\] in https://github.com/foxws/laravel-ab-av1/pull/15
* Add Laravel Boost tip to README and docs by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/16

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/3.1.0...3.1.1

## 3.1.0 - 2026-10-06

### What's Changed

* Report encode progress and stop logging ab-av1's reports as warnings by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/13
* Use laravel-media's Number and faked error output by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/14

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/3.0.0...3.1.0

## 3.0.0 - 2026-10-06

### What's Changed

* Build on laravel-media (3.0) by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/12

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/2.0.1...3.0.0

## 2.0.1 - 2026-10-02

2.0.0 added `withVerify()` and `withFailFast()`, but `MediaOpener` didn't declare them, so PHPStan reported them as undefined in apps using the package. This release declares them, and adds `withInput()` to the facade.

### What's Changed

* Raise PHPStan to level 8 by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/11
* Declare withVerify(), withFailFast() and withInput() for static analysis by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/10

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/2.0.0...2.0.1

## 2.0.0 - 2026-10-02

### Breaking

* `EncodingResult::getCRFUsed()` now returns `?float` instead of `?int`, and `setCRFUsed()` takes a `float`. ab-av1 v0.11 with svt-av1 v4 searches CRF in quarter steps (e.g. `30.25`), which the package couldn't read before.

If you don't use the CRF value as an `int`, you can upgrade without changes.

### What's Changed

* Fix quarter-step CRF parsing and crfSearch, and add docs by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/9
  * `getCRFUsed()` and `getVMAFScore()` returned `null` for quarter-step CRF results.
  * `crfSearch()` ran a full `auto-encode` instead of `crf-search`.
  * Commands without an output path crashed with a `TypeError`.
  * ab-av1's sample files went to the working directory; they now go to a temporary directory.
  * Config values set in `.env` (e.g. `AB_AV1_PRESET=4`) threw exceptions.
  * `withCRF()` accepts floats up to 70, and `withPreset()` svt-av1 presets up to 13.
  * New `withVerify()` and `withFailFast()`, for ab-av1 v0.11.7.
  * All package exceptions now extend `RuntimeException`.
  * PHPStan level 7, a `docs/` folder, a rewritten README, and a Laravel Boost skill.
  

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/1.1.0...2.0.0

## 1.1.0 - 2026-09-26

### What's Changed

* Update the default AV1 preset (4 → 6) and minimum VMAF (90 → 94) for better quality by @francoism90 in https://github.com/foxws/laravel-ab-av1/commit/b262f7f
* build(deps): Bump actions/checkout from 6 to 7 by @dependabot\[bot\] in https://github.com/foxws/laravel-ab-av1/pull/7
* Document forwarded methods for static analysis by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/8

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/1.0.1...1.1.0

## 1.0.1 - 2026-04-26

### What's Changed

* build(deps): Bump dependabot/fetch-metadata from 2.5.0 to 3.0.0 by @dependabot\[bot\] in https://github.com/foxws/laravel-ab-av1/pull/5
* build(deps): Bump dependabot/fetch-metadata from 3.0.0 to 3.1.0 by @dependabot\[bot\] in https://github.com/foxws/laravel-ab-av1/pull/6

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/1.0.0...1.0.1

## 1.0.0 - 2026-03-18

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/v1.0.0...1.0.0

## v1.0.0 - 2026-03-18

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/0.8.0...v1.0.0

## 0.8.0 - 2026-03-17

### What's Changed

* build(deps): Bump ramsey/composer-install from 3 to 4 by @dependabot\[bot\] in https://github.com/foxws/laravel-ab-av1/pull/4

### New Contributors

* @dependabot\[bot\] made their first contribution in https://github.com/foxws/laravel-ab-av1/pull/4

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/0.7.0...0.8.0

## 0.7.0 - 2026-02-28

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/0.6.0...0.7.0

## 0.6.0 - 2026-02-28

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/0.5.0...0.6.0

## 0.5.0 - 2026-02-28

### What's Changed

* feat: Add force_generic_input configuration and improve media handling by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/3

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/0.4.0...0.5.0

## 0.4.0 - 2026-02-21

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/0.3.0...0.4.0

## 0.3.0 - 2026-02-17

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/0.2.0...0.3.0

## 0.2.0 - 2026-02-17

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/compare/0.1.0...0.2.0

## 0.1.0 - 2026-02-17

### What's Changed

* Initial commit by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/1
* feat: Add ab-av1 encoding support  by @francoism90 in https://github.com/foxws/laravel-ab-av1/pull/2

### New Contributors

* @francoism90 made their first contribution in https://github.com/foxws/laravel-ab-av1/pull/1

**Full Changelog**: https://github.com/foxws/laravel-ab-av1/commits/0.1.0
