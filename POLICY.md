# AGPLNA-3.1 — Policy Layer

Version: **0.1.0-draft**
Digest: `<fill after first signed release>`
Takes effect: thirty (30) days after publication, per LICENSE §13.2.

This document carries the administrative detail that `LICENSE` refers to: the Risk List, the environment criteria applied under §2.9, the provenance-marker specification under §6.1(a), and the evidence-package format under §12.3. It is not part of the grant. Its silence does not permit anything `LICENSE` §1–§4 already excludes (§13.5).

---

## 1. Risk List

Recorded under LICENSE §13.3. Evidence tiers:

- **A** — final and non-appealable judgment, binding admission, or settlement of an infringement claim.
- **B** — substantiated and reproducible public report, with a published reproducer.
- **C** — governance or supply relationship, per §2.7(a) or §2.7(b).

| Entity | Clause relied on | Tier | Listed on | Rebuttal |
|---|---|---|---|---|
| _none yet_ | — | — | — | — |

Rules:

1. No entry without a stated clause and a tier. An entry without both is void and must be removed.
2. A listed entity may submit a written rebuttal; it is published alongside the entry within thirty (30) days (LICENSE §13.4).
3. Entries are removed when the basis is reversed on appeal, withdrawn, or superseded by a cure.
4. Nothing here is an assertion of fact beyond the cited record. Do not editorialize.

## 2. Environment criteria

Applied under LICENSE §2.9. An environment is Claude-Enabled when any of the following holds at the time of the act:

1. An Excluded System is installed, running, scheduled, preloaded, or invocable by any user of it.
2. An Excluded System holds standing or on-demand remote access, control, or data egress into it — agent, tool or MCP server, RPC or API credential, tunnel, remote-desktop or shell channel, browser extension, screen-control facility.
3. It is enrolled in or provisioned from a device-management or image profile that installs or enables an Excluded System.
4. Traffic carrying the Work is routed through a proxy, gateway, relay, or logging service operated by or for an Excluded Party.
5. It is used by an Excluded Party to hold, build, test, or interact with the Work.

Verified isolation means every one of the five paths is disabled, confirmed, and attested: process terminated with confirmation, credentials and tokens revoked, tool and agent channels disconnected, egress rules applied where practical. Attestations are retained for twenty-four (24) months (LICENSE §5.4).

## 3. Provenance-marker specification

Markers are issued under LICENSE §6.1(a) and registered under §12.4. The specification is deliberately conservative: a marker that damages the Work, or that a third party can derive without the Work, is worse than no marker.

Design constraints:

1. **Semantically inert.** A marker must not change compilation, behaviour, output, or meaning. Preferred carriers: comment text, documentation strings, configuration keys, test fixture names, changelog entries.
2. **Low frequency, high entropy.** A synthetic multi-token cluster that appears nowhere else and is not derivable from public material. Avoid dictionary words, common API names, UUID-shaped strings that other tools also generate.
3. **Non-unique per copy.** Each issued copy carries a distinct marker, registered to the recipient, so a leak identifies a source rather than a class.
4. **Stable under normal editing.** A marker must survive reformatting, minification-resistant containers, and ordinary refactoring. Prefer positions that tooling does not rewrite.
5. **Detectable under paraphrase.** At least one marker per copy should be recoverable from a near-verbatim reproduction, not only from an exact match.

Registry entry: marker digest, issuing copy or recipient, issue date, carrier location. The registry is never published before it is needed as evidence (§12.4).

## 4. Evidence package

```
evidence/<date>-<subject>/
  reproducer.md      steps a third party follows to re-derive the finding
  prompts.json       fixed prompt set, if a probe was run
  outputs.json       raw outputs, with recorded model identifier and date
  params.json        temperature 0, seed, repetition count, client version
  hashes.txt         SHA-256 of every artifact in the package
  tsa.tsr            RFC 3161 timestamp over hashes.txt
  register.md        the risk-list entry or finding this package supports
```

Redaction is permitted; it must not destroy the evidentiary value of a marker (§6.1(a)). The package digest is published at preservation time (§12.3) and retained for seven (7) years.

## 5. Change control

1. Each revision is a signed, tagged commit. The tag message records the digest.
2. A revision never applies retroactively to a use completed in good faith before it takes effect (§13.2).
3. Removing an entity from the Risk List requires a stated reason, published in the same commit.
4. This policy may not be used to narrow any exclusion in `LICENSE`. It can only add administrative detail.

---

This policy layer is licensed under CC BY 4.0.
