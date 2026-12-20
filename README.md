# AGPLNA-3.1

**AGPL-3.0 with a No-Anthropic exclusion.** Source-available, strong copyleft, and honest about the fact that it is not open source.

This repository holds the license text and its policy layer. It is meant to be copied into other projects, not to host software.

- Full text: [`LICENSE`](LICENSE)
- Policy layer: [`POLICY.md`](POLICY.md)
- Version history: [`CHANGELOG.md`](CHANGELOG.md)
- 中文说明: [`README.zh-CN.md`](README.zh-CN.md)

---

## What it is

AGPL-3.0's copyleft machinery, plus an exclusion that reserves all rights against Anthropic, PBC, its affiliates, its systems, and entities associated with it. The AGPL text in PART II is reproduced verbatim and is not edited.

It is a **source-available** license. It is not OSI-approved and cannot be represented as open source. If you need OSI-approved open source, use AGPL-3.0 — this is not it.

## What it actually does

| Mechanism | Section | Effect |
|---|---|---|
| Conditional grant | 1.2 | The grant exists only while you are not an Excluded Party and no Access Event occurs. If a condition fails, there is no grant — that is infringement, not breach. |
| Access Event | 2.8 | Reaching an Excluded System by any conduit — agent, MCP server, extension, screen capture, clipboard, sync folder, shared filesystem, proxy — is outside the grant. |
| Copyleft flow-down | 5.1–5.3 | Source travels with every copy, every network deployment, and every derivative set of weights or datasets, under this license only. |
| Reverse-stripping block | 8.5 + 7.4 | The AGPL clause that lets a licensee delete an "extra" term is disapplied; if someone strips PART I anyway, their grant is void from the first act and does not fall back to plain AGPL. |
| Reproducible evidence | 6.1–6.3 | Five evidence categories, a rebuttable presumption, and a two-category threshold before any public claim. |
| Enforcement | 6.5 | DMCA §512(c)/(d) notices, §512(h) subpoena, §1201/§1202, plus EU, UK, and PRC equivalents. |
| Inbound hygiene | 11 | Contributors declare AI provenance; contaminated contributions are refused. This closes the hole through which a project becomes unlicensable by its own tooling. |
| Policy layer | 13 | Risk List, environment criteria, and marker specification live in `POLICY.md`, versioned by digest, so policy can change without reopening the license. |

## What it does not do

- It does not stop a model from training on your code. Nobody's license does.
- It does not make a model forget material it already absorbed.
- It does not collect money unless the work is registered (17 U.S.C. §412) and the evidence holds.
- It does not bind anyone who never accepted it, and it does not bind hardware.
- It does not survive contact with most corporate legal review. Expect adoption to drop, and expect to be told it is not open source — both are true.

## How to apply it

1. Copy `LICENSE` and `POLICY.md` into your repository root.
2. Put this header at the top of each source file, or add the SPDX identifier to your package manifest:
   ```
   SPDX-License-Identifier: LicenseRef-AGPLNA-3.1
   Copyright (c) <year> <name>. All rights reserved except as granted in LICENSE.
   ```
3. Fill the designated address in `LICENSE` §10.1 and in `NOTICE`. Do not ship with the placeholder.
4. Deploy the machine-readable signals required by §5.3: `tdm-reservation: 1`, a `tdm-policy` reference, `ai.txt`, and `robots.txt` rules naming known agent user agents.
5. Register the copyright. Without registration, the enforcement sections are a threat without a wallet.

## Enforcement posture

The order matters: preserve, publish a reproducer, wait out the rebuttal window, then notify. Section 6.3 requires two independent evidence categories before any public claim, and 6.6 applies §512(f) to the Licensor as well. Skipping those steps converts a claim into a liability.

## FAQ

**Can I use it commercially?** Yes. Sell it, host it, charge for it — the copyleft obligations still apply to what you distribute or serve.

**Can someone using Claude work on a project under this license?** They can accept the license and comply with §5.4 by isolating the Work from every access path in §2.9. They cannot route the Work through a Claude-enabled environment.

**Is `AGPLNC-3.0` the same thing?** No. That was the earlier name of this text. Copies carrying it remain under the text they carried; the identifier `LicenseRef-AGPLNC-3.0` refers to that earlier text.

**Why not just AGPL-3.0?** Because AGPL-3.0 grants rights to everyone, including the parties this license exists to exclude, and its §7 lets a recipient delete an added term.

## Status

The text is stable and versioned. It has not been reviewed by counsel and has not been tested in court. That is what "not counsel-reviewed" means here — not that it is legally inert. Copyright exists on fixation, and a copyright holder may license on any terms it chooses without a lawyer, a registration, or a notary. A lawyer changes whether a term survives an attack, not whether the grant exists.

If you intend to enforce it, have counsel read Part I first.


## License of this repository

The Part I and Part III text, the README, and `POLICY.md` are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): reuse and adapt them, keep attribution. The AGPL-3.0 text in Part II is reproduced under the Free Software Foundation's own terms, which permit verbatim copying and prohibit modification.
