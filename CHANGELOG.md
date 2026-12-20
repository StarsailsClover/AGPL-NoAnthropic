# Changelog

## 3.1 — 2026-12-21

Renamed from `AGPLNC-3.0` to `AGPLNA-3.1`. SPDX identifier is now `LicenseRef-AGPLNA-3.1`. Copies distributed under the earlier identifier remain governed by the text they carried.

Added, in Part I:

- **§1.2 conditional grant.** The grant exists only while the licensee is not an Excluded Party and no Access Event occurs. A failed condition means no grant, not a breached grant.
- **§2.8 Access Event.** Conduct-based trigger replacing the device-state prohibition: transmission to an Excluded System, permitting it to read the Work, or acting on the Work from a Claude-Enabled Environment, through any conduit.
- **§7.4 failsafe.** If Part I is held inapplicable or is disregarded, the grant is void ab initio and the offer is withdrawn. The Work does not fall back to plain AGPL-3.0.
- **§8.5 express disapplication.** Part II §7's final paragraph and §10 do not operate between the Licensor and a licensee, closing the route by which a recipient could delete Part I from a copy it received.
- **§8.6 version lock.** Version 3 of Part II only; no "or any later version" option.
- **§2.7 narrowed Risk-Associated Entity.** Governance threshold raised to 10%; written determination with a stated evidence tier; compliance safe harbour on demonstrated information barrier.

Added, in Part III:

- **§11 contributions.** AI-provenance declaration, contamination warranty, patent grant, moral-rights waiver, records.
- **§12 records and registration.** §412 registration window, designated contact, seven-year evidence retention, marker register.
- **§13 policy layer.** Risk List and administrative detail moved to `POLICY.md`, referenced by version and digest.

Structural: Part II is no longer the tail of the document. It sits between Part I and Part III, reproduced verbatim and contiguous; the verbatim block must not be edited.

## 3.0 — earlier text

- Reproducible Evidence standard with five evidence categories, rebuttable presumption, and a two-category threshold for public claims.
- DMCA §512(c)/(d)/(h), §1201, §1202, and EU/UK/PRC equivalents.
- Risk-Associated Entity and Claude-Enabled Environment definitions.
- Machine-readable opt-out requirement (`tdm-reservation`, `ai.txt`, `robots.txt`, SPDX).

## 2.0 — earlier text

- Reworked the exclusion draft into the three-part structure.
- Added entity piercing, personnel tail, and the anti-relicensing rule.

## 1.0 — first draft

- AGPL-3.0 plus a reservation of rights against Anthropic, PBC, its affiliates, and its systems.
- Adapted from MIT + NO CLAUDE (MITNC-1.0), https://github.com/the-shop/mitnc.
