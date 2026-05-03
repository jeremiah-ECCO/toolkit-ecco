# toolkit-ecco

Source for **toolkit.etherealconnectionsco.com** — the Patron Toolkit
surface within the ECCO ecosystem. Sales / funnel landing page plus
intake form for the gifter ladder.

## Posture

**Public repository.** Toolkit is the entry funnel; visibility supports
discovery and provenance verification. Licensed under
[CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) —
read, cite, link, share for non-commercial purposes; do not repackage
or rebrand. See `LICENSE` for full terms.

The build pipeline runs against the same `check-links.mjs` v4 gate as
the rest of ECCO so the doctrine is enforced uniformly — the integrity
is structural across every surface, public or private.

## Doctrine

> Every external claim verifiable. Every link live.
> Live = reachable by a human in a browser. Not "reachable by every bot."

The build pipeline enforces this. A push that introduces a dead external
URL fails the build before it can ship; the last good version stays live.

## What the gate catches on this surface

Toolkit is sales copy. Most outbound links are internal cross-references
to other ECCO subdomains (Scanner, Library, Commission, Mirror, Main Site).
Genuine external research citations are minimal. The build gate's primary
job here is catching accidental rot in cross-domain ECCO references — a
renamed subdomain, a moved internal path, a typo in an outbound link.
That is enforcement narrow but real.

## Build

```
node check-links.mjs index.html intake.html
```

Runs on Netlify Node 20, no local install required. Auto-deploys on push
to `main`. Configuration in `netlify.toml`.

Status taxonomy:
- **OK** (2xx / 3xx) — verified live.
- **TOLERATED** (401 / 403 / 451 / 999, or any non-2xx from the cloud-block
  whitelist) — site refuses automation but resolves for humans. Logged,
  build passes.
- **BROKEN** (other 4xx / 5xx / network error) — build fails.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Patron Toolkit landing page |
| `intake.html` | Toolkit intake form |
| `privacy-policy.html` | Privacy policy |
| `terms.html` | Terms |
| `seal.jpg` | ECCO seal asset |
| `check-links.mjs` | Build-gate link integrity checker (v4) |
| `netlify.toml` | Build configuration |
| `LICENSE` | CC BY-NC-ND 4.0 |
| `.gitignore` | Standard exclusions |

## License & use

This repository is published under
[CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
See `LICENSE` for full terms.

**You may:** read, link to, cite, and share for non-commercial purposes
with attribution to Ethereal Connections Co.

**You may not:** repackage, rebrand, fork-and-resell, incorporate into
paid products, paid courses, paid newsletters, or any commercial
offering without prior written permission.

ECCO operates this repository under a public lead-funnel posture. Other
ECCO surfaces (commercial methodology, revenue infrastructure) are
intentionally closed. The visibility of this repository is editorial,
not an invitation to extraction.

For commercial licensing, partnership, or any use beyond the terms above:
**jeremiah@etherealconnectionsco.com**

## Doctrinal artifacts in play

This repo joins `scan-ecco` (public, CC BY-NC-ND 4.0) on the public-surface
side and `commission-ecco` (private, all rights reserved) on the closed-
methodology side. The build pipeline is the same on every surface; what
differs is the visibility posture and the surface-specific integrity profile.
For SaaS-dominated surfaces like Library, the gate is supplemented by
quarterly editorial review — that limitation is named in writing on those
surfaces' READMEs. Toolkit is not such a surface; the gate is sufficient here.

---

*Part of the Track G Phase 2 migration from Netlify Drop to Git-driven CI.*
