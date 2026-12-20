# AGPLNA-3.1 — Policy Layer

Version: **1.0.0**
Digest: `ea97cf9a2c26fff25bda305228409b7366cde559ce5615937a01011cee83c2dc`
Published: 2026-12-21
Takes effect: 2027-01-20 (thirty days after publication, LICENSE §13.2)

This document carries the administrative detail that `LICENSE` refers to: the Risk List, the environment criteria applied under §2.9, the provenance-marker specification under §6.1(a), and the evidence-package format under §12.3. It is not part of the grant. Its silence does not permit anything `LICENSE` §1–§4 already excludes (§13.5), and it may never be used to narrow an exclusion.

---

## 0. Verification

The digest above is the SHA-256 of this file computed under one rule, so that a reader can confirm the copy they hold is the copy that was published:

> Take the UTF-8 bytes of this file and replace the single line beginning with `Digest: ` by the thirteen characters `Digest: ` followed by sixty-four ASCII zeroes. Compute SHA-256 over the result.

```sh
sed 's/^Digest: .*/Digest: 0000000000000000000000000000000000000000000000000000000000000000/' \
  POLICY.md | sha256sum
```

The same value is published in `POLICY.sha256` and in the annotated tag `policy-v1.0.0`. A copy whose recomputed digest differs is not this version.

## 1. Risk List

Recorded under LICENSE §13.3. Evidence tiers:

- **A** — final and non-appealable judgment, binding admission, or settlement of an infringement claim.
- **B** — substantiated and reproducible public report, with a published reproducer.
- **C** — governance or supply relationship, per §2.7(a) or §2.7(b).

**No entries as of version 1.0.0.**

| Entity | Clause relied on | Tier | Listed on | Rebuttal |
|---|---|---|---|---|
| — | — | — | — | — |

Rules:

1. No entry without a stated clause and a stated tier. An entry lacking either is void and must be removed in the next revision.
2. A listed entity may submit a written rebuttal to the address in `NOTICE`; it is published alongside the entry within thirty (30) days (LICENSE §13.4).
3. An entry is removed when its basis is reversed on appeal, withdrawn, or superseded by a cure, with the reason stated in the same commit.
4. An entry states the cited record and nothing more. No characterization beyond the record, no adjectives, no inference about intent.

## 2. Environment criteria

Applied under LICENSE §2.9. An environment is Claude-Enabled when any of the following holds at the time of the act:

1. An Excluded System is installed, running, scheduled, preloaded, or invocable by any user of it.
2. An Excluded System holds standing or on-demand remote access, control, or data egress into it — agent, tool or MCP server, RPC or API credential, tunnel, remote-desktop or shell channel, browser extension, screen-control facility.
3. It is enrolled in or provisioned from a device-management or image profile that installs or enables an Excluded System.
4. Traffic carrying the Work is routed through a proxy, gateway, relay, or logging service operated by or for an Excluded Party.
5. It is used by an Excluded Party to hold, build, test, or interact with the Work.

**Isolation is verified, not assumed.** All five paths disabled, each with its own confirmation: process terminated and confirmed, credentials and tokens revoked, tool and agent channels disconnected, egress rules applied where practical. Attestations are retained for twenty-four (24) months (LICENSE §5.4). A written attestation is evidence of compliance, not a substitute for it.

## 3. Provenance-marker specification

Markers are issued under LICENSE §6.1(a) and registered under §12.4. The specification is deliberately conservative: a marker that damages the Work, or that a third party can derive without the Work, is worse than no marker.

1. **Semantically inert.** A marker must not change compilation, behaviour, output, or meaning. Preferred carriers: comment text, documentation strings, configuration keys, test fixture names, changelog entries.
2. **Low frequency, high entropy.** A synthetic multi-token cluster that appears nowhere else and is not derivable from public material. Avoid dictionary words, common API names, and UUID-shaped strings that other tools also produce.
3. **Distinct per issued copy.** Each copy carries a marker registered to its recipient, so that a leak identifies a source rather than a class.
4. **Stable under normal editing.** A marker survives reformatting and ordinary refactoring. Prefer positions that tooling does not rewrite.
5. **Recoverable under paraphrase.** At least one marker per copy must be recoverable from a near-verbatim reproduction, not only from an exact byte match.

Registry entry: marker digest, issuing copy or recipient, issue date, carrier location. The registry is not published before it is needed as evidence (§12.4).

Markers are Copyright Management Information under LICENSE §6.4. Do not strip them from your own copies when you redistribute — that would be a separate violation, not a hygiene measure.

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

Redaction is permitted; it must not destroy the evidentiary value of a marker (§6.1(a)). The package digest is published at preservation time (§12.3) and the package is retained for seven (7) years.

Two independent categories are required before any public claim or third-party notice (§6.3). A single category supports a finding for internal purposes only.

## 5. Change control

1. Each revision is a signed, annotated tag whose message states the digest. The tag name carries the version: `policy-vX.Y.Z`.
2. A revision never applies retroactively to a use completed in good faith before it takes effect (§13.2). That is why publication and effectiveness are thirty days apart.
3. Removing an entity from the Risk List requires a stated reason, published in the same commit.
4. This document may add administrative detail to `LICENSE`. It may not narrow an exclusion, extend a grant, or create an obligation that `LICENSE` does not contain.

## 6. Publication log

| Version | Published | Effective | Digest |
|---|---|---|---|
| 1.0.0 | 2026-12-21 | 2027-01-20 | see `POLICY.sha256` |

---

This policy layer is licensed under CC BY 4.0.
