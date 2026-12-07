<p align="center">
  <a href="https://larazeus.com/docs/filament-locationpickr-field">
    <img src="https://banners.beyondco.de/Filament%20LocationPickr%20Field.png?theme=light&packageManager=composer+require&packageName=lara-zeus%2Ffilament-locationpickr-field&pattern=architect&style=style_1&description=Just+a+simple+location+picker+field+for+Filament+Php+using+Google+Maps&md=1&showWatermark=0&fontSize=100px&images=location-marker" alt="Lara Zeus Filament LocationPickr Field" />
  </a>
</p>

<h3 align="center">A simplified Google Maps location picker field and infolist entry for Filament.</h3>

<p align="center">
  <a href="https://demo.larazeus.com">Live Demo</a>
  ·
  <a href="https://larazeus.com/docs/filament-locationpickr-field">Documentation</a>
  ·
  <a href="https://discord.com/channels/883083792112300104/1282746904303894579">Discord</a>
  ·
  <a href="https://github.com/lara-zeus/filament-locationpickr-field/issues">Report Issue</a>
</p>

<p align="center">

[![Latest Version on Packagist](https://img.shields.io/packagist/v/lara-zeus/filament-locationpickr-field.svg?style=flat-square)](https://packagist.org/packages/lara-zeus/filament-locationpickr-field)
[![Total Downloads](https://img.shields.io/packagist/dt/lara-zeus/filament-locationpickr-field.svg?style=flat-square)](https://packagist.org/packages/lara-zeus/filament-locationpickr-field)
[![Total Stars](https://img.shields.io/github/stars/lara-zeus/filament-locationpickr-field?style=flat-square)](https://github.com/lara-zeus/filament-locationpickr-field)
[![Plumb score](https://plumbphp.dev/badges/lara-zeus/filament-locationpickr-field/composite.svg)](https://plumbphp.dev/lara-zeus/filament-locationpickr-field)

</p>

<p align="center">
  <em>If you find Filament LocationPickr Field useful, please consider giving it a star ⭐</em>
</p>

---

## Table of Contents

- [Overview](#overview)
- [Support Filament](#support-filament)
- [Features](#features)
- [Compatibility & Requirements](#compatibility--requirements)
- [Quick Start](#quick-start)
- [Testing & Quality Checks](#testing--quality-checks)
- [Support & Community](#support--community)
- [Contributing & Security](#contributing--security)
- [Credits & License](#credits--license)

---

## Overview

**Lara Zeus Filament LocationPickr Field** is built on the [TALL stack](https://tallstack.dev/) and [Filament](https://filamentphp.com). It provides a simplified location picker field and infolist entry powered by Google Maps, based on the work of [Hugh Messenger](https://filamentphp.com/plugins/cheesegrits-google-maps).

---

## Support Filament

<a href="https://github.com/sponsors/danharrin">
  <img alt="Sponsor Filament" src="https://larazeus.com/images/filament-sponsor-banner.webp" />
</a>

---

## Features

### Map Selection & Display
- **Form Field** — Interactive Google Maps location picker field for Filament forms.
- **Infolist Entry** — Display saved coordinates on a map in Filament infolists.

### Configuration & Customization
- **Global Defaults** — Publishable config file for your Google Maps API key, default location, zoom, and controls.
- **Publishable Views** — Optionally publish Blade views for custom UI adjustments.

---

## Compatibility & Requirements

| LocationPickr Field Version | Filament Version |
| :--- | :--- |
| `v5.x` | `v5.x` |
| `v4.x` | `v4.x` |
| `v3.x` | `v3.x` |
| `v2.x` | `v3.x` |
| `v1.x` | `v2.x` |

- **PHP**: `^8.1`

---

## Quick Start

> [!TIP]
> Want a pre-configured starter project? Check out the [Zeus Starter Kit](https://github.com/lara-zeus/zeus).

### 1. Install via Composer

```bash
composer require lara-zeus/filament-locationpickr-field
php artisan vendor:publish --tag=filament-locationpickr-field-config
```

Add your Google Maps API key to `.env`:

```env
GMAP_API=your_map_api_key_here
```

### 2. Add LocationPickr to Your Form or Infolist

Use `LocationPickr::make('location')` in your Filament form or infolist schema:

```php
use LaraZeus\FilamentLocationPickrField\Forms\Components\LocationPickr;

->schema([
    LocationPickr::make('location'),
])
```

For infolists, use `LaraZeus\FilamentLocationPickrField\Infolists\Components\LocationPickr`.

For model setup, map controls, and customization options, see the **[Full Documentation](https://larazeus.com/docs/filament-locationpickr-field)**.

---

## Testing & Quality Checks

To run the test suite and code-style checks locally:

```bash
# Run Pest test suite
composer test

# Run Pest test suite with coverage
composer test-coverage

# Check & format code style with Laravel Pint
composer format
```

---

## Support & Community

- **Documentation**: [larazeus.com/docs/filament-locationpickr-field](https://larazeus.com/docs/filament-locationpickr-field)
- **Live Demo**: [demo.larazeus.com](https://demo.larazeus.com)
- **Discord**: [Join our Discord channel](https://discord.com/channels/883083792112300104/1282746904303894579)
- **GitHub Issues**: [Open an issue](https://github.com/lara-zeus/filament-locationpickr-field/issues)
- **Contact**: [larazeus.com/contact-us](https://larazeus.com/contact-us)

---

## Contributing & Security

- **Changelog**: See [CHANGELOG.md](CHANGELOG.md) for recent releases and changes.
- **Contributing**: See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on submitting pull requests.
- **Security**: Please review [our security policy](../../security/policy) or email `info@larazeus.com` to report security vulnerabilities.

---

## Credits & License

- [Lara Zeus](https://github.com/lara-zeus)
- [Arber Mustafa](https://github.com/arbermustafa)
- [Hugh Messenger](https://github.com/cheesegrits)
- [All Contributors](../../contributors)

Licensed under the **MIT License**. See [LICENSE.md](LICENSE.md) for details.
