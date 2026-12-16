# Release Notes

## [v2.2.1](https://github.com/imsus/laravel-imgproxy/compare/v2.2.0...v2.2.1)

### Bug Fixes

- `composer.json` now requires `illuminate/console`, `illuminate/filesystem`, and `illuminate/view` (^13.0) directly. The package's commands, storage support, and Blade components use them, but until now they only arrived through `laravel/framework`.

### Documentation

- New supported-versions table in the README, the security policy, and the installation guide: 2.x supports Laravel 13 on PHP ^8.4; 1.x (Laravel 10–12) is frozen and gets no fixes. ADR 0003 records the policy: each package major supports one Laravel major.
- Fixed links to the v1 source, which now point at the `v1` branch.

## [v2.2.0](https://github.com/imsus/laravel-imgproxy/compare/v2.1.0...v2.2.0)

### Enhancements

- New **intent-method layer** on the immutable builder: `cover()`, `fit()`, `orient()`, `flipVertically()`, `flipHorizontally()`, `toWebp()`, `toJpg()`, `toPng()`, `toAvif()`, `optimize()`, and `storePublicly()`. The intent methods express the desired image outcome in domain terms and compile down to the existing processing-option segments; the typed processing-option methods remain as the precise wire-level escape hatch.
- The builder now uses Laravel's `Conditionable` trait, so `when()` and `unless()` apply transformations to a copy of the builder conditionally.
- New facade/manager entry points: `fromStorage($path, $disk)`, `fromPath($path)`, and `fromUrl($url)`. `fromStorage()` resolves a Storage disk-path source exactly like the `imgproxy()` macro (public disks to `url()`, private disks to a pre-signed `temporaryUrl()`).
- `resize()` is now `@deprecated` (docblock-only; runtime unchanged) in favor of `cover()`/`fit()` for the common cases. No other processing-option method is deprecated, and no behavior changes.
- Docs lead with intent methods; `advanced-usage` documents the `contain` composition (`fit` + `extendAspectRatio` + `background`) that is deliberately not exposed as a single method.

## [v2.1.0](https://github.com/imsus/laravel-imgproxy/compare/v2.0.0...v2.1.0)

### Enhancements

- New `Builder::toStorage($disk, $path, $options)` terminal method fetches the processed image from imgproxy and streams it to a Storage disk, returning a `StoredImage` (disk, path, name, `url()` with public/private detection, adapter). Non-2xx responses and failed writes throw `ImgproxyStorageException`.

## [v2.0.0](https://github.com/imsus/laravel-imgproxy/compare/v1.1.0...v2.0.0) - 2026-08-09

### Breaking changes

- Ground-up rewrite; the v1 API is not compatible. Namespace, facade, config shape, builder methods, and component attributes all changed. See [UPGRADING](UPGRADING.md) for the migration steps.
- Platform: PHP ^8.4 and Laravel 13 only.

### Enhancements

- Immutable fluent URL builder with one typed method per imgproxy v4 processing option, a `withOption()` escape hatch, flagless toggles with `without*` counterparts, and terminal `url()` / `__toString()`.
- Entry points: `Imgproxy::image($source)`, `imgproxy()->image($source)`, and `$instance->image($source)` return the builder; only the terminal `->url()` yields the URL string.
- Typed enums for resizing type, gravity, output format, and watermark position.
- Simple HMAC signing (hex key + salt) with `signature_size` truncation; unsigned URLs when no key is configured.
- URL-safe base64 source encoding by default with a `plain/` opt-out.
- Multi-instance manager: default plus named instances, each with its own URL, credentials, signature size, and encoding.
- Named presets in config, composable from the builder and the Blade components.
- LQIP placeholder helper (`->placeholder()`), a tiny blurred webp of the same source.
- Responsive Blade components: `<x-imgproxy-img>` (srcset from widths or DPR, sizes, preset, placeholder, lazy loading) and `<x-imgproxy-picture>` (AVIF/WebP sources with a fallback img).
- Storage integration: `Storage::disk(...)->imgproxy($path)` macro and `Builder::disk()`; public disks yield `url()`, private disks a pre-signed `temporaryUrl()`.
- Artisan commands: `imgproxy:key` (prints a fresh key/salt pair) and `imgproxy:health` (checks an instance's `/health` endpoint).
- Global `imgproxy()` helper.
- Golden-vector signing tests and 100% Pest type coverage; live checks against a real imgproxy in Docker, gated behind env vars.
