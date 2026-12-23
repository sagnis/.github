<p align="center">
  <img src="https://raw.githubusercontent.com/sagnis/sagnis-dev/main/branding/svg/sagnis-logo.svg#gh-light-mode-only" alt="Sagnis" width="220">
  <img src="https://raw.githubusercontent.com/sagnis/sagnis-dev/main/branding/svg/sagnis-logo-white.svg#gh-dark-mode-only" alt="Sagnis" width="220">
</p>

<h3 align="center">An enhancement layer on top of WordPress Core</h3>
<p align="center">Packaged as a complete, WordPress-compatible release · Open source under GPL-2.0-or-later</p>

---

**Sagnis** improves WordPress in ways hooks, filters, and plugins alone cannot reach — while keeping standard plugins, themes, blocks, hooks, REST routes, and database internals compatible with the wider WordPress ecosystem.

> **Status:** Early alpha, developed in the open. Alpha builds are for testing and evaluation — not yet recommended for production sites. Builds, download links, and a browser sandbox are published on **[sagnis.org](https://sagnis.org)**.

### What makes Sagnis different

- **Enhancement layer, not a plugin:** ships improvements and core bug fixes that plugins and hooks alone cannot deliver cleanly.
- **Cleaner wp-admin and fewer unnecessary calls home:** removes background clutter (Events &amp; News RSS fetches, browser upgrade nags, unnecessary remote checks) and minimizes data sent to WordPress.org — clean User-Agent without your site URL and version-only plugin/theme update checks for WordPress.org items.
- **Core updates stay under your control:** upstream WordPress.org core auto-updates and silent replacement are disabled. Sagnis follows explicit Alpha, Beta, and Stable channels from its own release infrastructure.
- **No pre-installed plugin bloat:** zero bundled plugins (no Hello Dolly, no Akismet), unmodified bundled themes, and installed plugins and themes keep their own names, slugs, and attribution. Branding is configurable (`sagnis`, `stock`, or your own custom branding theme).

### Where to go

| Resource | Link |
| --- | --- |
| Website, downloads &amp; browser sandbox | **[sagnis.org](https://sagnis.org)** |
| Main source, build tooling &amp; roadmap | **[sagnis/sagnis-dev](https://github.com/sagnis/sagnis-dev)** |
| Build &amp; packaging guide | [SAGNIS.md](https://github.com/sagnis/sagnis-dev/blob/main/SAGNIS.md) |
| Contributing, bugs &amp; feature requests | [CONTRIBUTING.md](https://github.com/sagnis/sagnis-dev/blob/main/CONTRIBUTING.md) · [New issue](https://github.com/sagnis/sagnis-dev/issues/new/choose) |
| Security vulnerability reports | [Private GitHub Security Advisories](https://github.com/sagnis/sagnis-dev/security/advisories/new) (never public issues) |
| Security policy | [SECURITY.md](https://github.com/sagnis/sagnis-dev/blob/main/SECURITY.md) |
| Sponsorship &amp; funding policy | [docs/funding.md](https://github.com/sagnis/sagnis-dev/blob/main/docs/funding.md) |
| Website repository | [sagnis/website](https://github.com/sagnis/website) |

### Governance and funding principles

- Long-term direction is **contribution-rooted governance**: project influence is earned through constructive, net-positive contributions (code, review, testing, triage, security, docs, community care) — not status, noise, or funding.
- Sponsorships and donations fund development and project infrastructure and never buy governance votes, feature priority, or early access to security fixes (see [funding policy](https://github.com/sagnis/sagnis-dev/blob/main/docs/funding.md)).

<!-- Once #85 (GitHub Sponsors) is live, add a GitHub Sponsors link to https://github.com/sponsors/sagnis here. -->

---

*Sagnis is open-source software licensed under [GPL-2.0-or-later](https://github.com/sagnis/sagnis-dev/blob/main/LICENSE). WordPress is a registered trademark of the WordPress Foundation. Sagnis is an independent project and is not endorsed by, sponsored by, or affiliated with the WordPress Foundation.*
