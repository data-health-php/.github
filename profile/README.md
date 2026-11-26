<div align="center">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/data-health-php/data-health/main/artwork/data-health-logo-dark.svg">
        <img src="https://raw.githubusercontent.com/data-health-php/data-health/main/artwork/data-health-logo.svg" alt="Data Health — Find, Verify, Resolve" width="720">
    </picture>
</div>

<p align="center">
    <a href="https://data-health-php.github.io/data-health-docs/">Documentation</a> ·
    <a href="https://data-health-php.github.io/data-health-docs/start-here/quick-start/">Quick start</a> ·
    <a href="https://data-health-php.github.io/data-health-docs/filament/overview/">Filament integration</a>
</p>

**Find, track, and fix inconsistent data in Laravel.**

Paid orders still marked as pending. Duplicate customer accounts.
Subscriptions that disagree with your billing provider.

Data Health turns these inconsistencies into persistent **findings** linked
to your Eloquent models. Define your application's rules in PHP, review
affected records, and apply a known correction when one exists.

### Find. Verify. Resolve.

- **Find** — Detect inconsistencies using your application's rules.
  Repeated checks refresh existing findings instead of creating duplicates.
- **Verify** — Check whether a recorded problem still exists and close
  findings when the underlying issue has been fixed.
- **Resolve** — Apply a known correction using your application's logic.
  Keep fixes under your control, with automation available as an opt-in.

Start with one inconsistency you already know how to recognize.

### The packages

| Project | What it provides |
| --- | --- |
| [Data Health](https://github.com/data-health-php/data-health) | The core Laravel package for defining findings, tracking their lifecycle, and reviewing them through an interactive CLI. |
| [Data Health Filament](https://github.com/data-health-php/data-health-filament) | An optional Filament interface for browsing findings, organizing work, and running actions. |

Both packages use the same finding classes and records.

**[Follow the quick start →](https://data-health-php.github.io/data-health-docs/start-here/quick-start/)**

### Get involved

Bug reports, ideas, and contributions are welcome.
[Open an issue](https://github.com/data-health-php/data-health/issues)
or read the
[contributing guide](https://github.com/data-health-php/data-health/blob/main/.github/CONTRIBUTING.md).

Created by Jascha Gerles and contributors. Open source under the MIT license.
