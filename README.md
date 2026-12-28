# Formatomat — First Open-Source Agentic Platform for Custom Furniture Production Ordering*

**Open agent skills, multi-program source conversion, canonical furniture ordering, machine-verifiable packages and bounded autonomous error repair — with human-controlled ordering and producer-owned machine output.**

> **Publication status:** repository created and positioning set. Source-tree synchronization is queued for GitHub OAuth `workflow` scope (needed to commit the verification workflow and binary example packages).

## What this platform combines

1. **Agent skills** that turn drawings, lists and descriptions into factory-ready packages without placing or paying for orders.
2. **Source-export conversion** — a 21-route interoperability registry, working reference adapters (CSV/TSV profiles, Cut Rite PTX, Optimik layouts) and an external plugin SPI — into a public canonical order (`formatomat.canonical/1`).
3. **Open input contracts** (`formatomat.project/1`, `formatomat.estimate/1`, `formatomat.canonical/1`) with JSON Schemas and an independent offline validator.
4. **Machine-addressable autonomous repair** — stable `E_*` codes, RFC 6901 JSON Pointers and deterministic actions (`set`, `remove`, `refresh_sha256`, `split_package`, `manual_quote`) within a three-turn budget.
5. **A live reference consumer** at [formatomat.pl](https://formatomat.pl) and strict human control over quote approval and ordering.

The customer uploads, checks the quote and decides. Client-supplied TCN/MPR files are cross-checks only; each factory’s production compiler regenerates authoritative programs from validated geometry and its own machine settings.

## Open vs producer-specific

| Open platform reference components (Apache-2.0) | Hosted / producer-specific (not open-sourced by this repository) |
|---|---|
| Input contracts, canonical model and JSON Schemas | Formatomat hosted calculator, accounts, payments and tenant databases |
| EN/PL agent skills, `AGENTS.md`, `llms.txt` | Server-side canonical bridge and commercial rules |
| Reference source converter, source registry, plugin SPI | Each producer’s material catalog, pricing and approval policies |
| Offline validators, conformance cases and error-repair contract | Nesting, machine routing, TCN/MPR, machine presets and workshop delivery |

## Two input formats, kept deliberately separate

- **`formatomat.project/1`** — public calculator format: `projekt.json`, rectangles, hole lists and DXF drawings. The live site example `przyklad.zip` belongs to this format.
- **`formatomat.estimate/1`** — richer factory-facing input: root `estimate.json`, closed contours, arcs, cutouts, typed operations, banding, non-board sections and optional MPR/TCN cross-checks.

`project/1` support never implies `estimate/1` support, and client programs never replace the factory’s authoritative compiler.

## \*Scope of the “first” claim

To our knowledge, based on a public review on **2026-12-29**, Formatomat is the first open-source agentic platform purpose-built for **custom panel-furniture production ordering** with the five components above.

We are **not** claiming to be the first open-source retail furniture-shopping agent, interior-design agent, general agentic-commerce suite or furniture CAD tool. Those adjacent categories exist. The claim is specifically about agentic **custom manufacturing order preparation and deterministic repair**. Public review found general agentic-commerce platforms and furniture retail-shopping specification concepts, but no earlier public working platform in this narrower category. If verifiable prior art is provided, the maintainers will review and narrow the wording accordingly.

## License and brand

Repository code, schemas and specifications are intended for release under **Apache-2.0**. The Formatomat name and brand are not licensed by Apache-2.0. Named third-party programs and vendors belong to their respective owners; reading their exports does not imply certification, affiliation or endorsement.

Live reference service: https://formatomat.pl/dla-agentow
