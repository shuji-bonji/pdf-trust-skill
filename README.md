# pdf-trust-skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Skill](https://img.shields.io/badge/Claude-Skill-D97757?logo=anthropic&logoColor=white)](https://github.com/shuji-bonji/pdf-trust-skill)

🌐 [日本語版 (README.ja.md)](./README.ja.md)

A **Claude Skill** that orchestrates the [PDF family](https://github.com/shuji-bonji#-pdf-family) MCP servers to audit the **trustworthiness of a PDF** — is it authentic, has it been tampered with, can it be relied upon? It runs cryptographic signature verification, tamper detection, PAdES/PDF-A checks and (optionally) Japanese-law cross-referencing through domain-specific profiles, and returns a **Trust Report** with an explicit recommendation.

> **Scope note**: this skill judges **authenticity, not truth**. It verifies that a document is intact and cryptographically genuine; whether its *content* is correct or legally effective is left to the user (and, where applicable, to qualified professionals).

## What it provides

This repository is **not an MCP server — it is a Skill**: a Markdown playbook that tells Claude *how to combine* the PDF family MCPs when a user asks "can I trust this PDF?".

```mermaid
graph TB
  subgraph skill["Skill layer (this repository)"]
    direction TB
    S1["Domain profiles<br/>(contract / financial / legal / medical / government)"]
    S2["Verification orchestration<br/>(which tool, in which order)"]
    S3["Result interpretation<br/>(valid ≠ trusted, indeterminate triage)"]
    S4["Trust Report template<br/>+ unified recommendation vocabulary"]
  end

  subgraph mcp["MCP layer (separate repositories)"]
    direction TB
    M1["@shuji-bonji/pdf-verify-mcp<br/>(required)"]
    M2["@shuji-bonji/pdf-reader-mcp<br/>(optional)"]
    M3["@shuji-bonji/pdf-spec-mcp<br/>(optional)"]
    M4["houki family MCPs<br/>(optional, Japanese law)"]
  end

  skill -->|orchestrate| mcp

  classDef skill fill:#fff3cd,stroke:#ffc107,color:#333
  classDef mcp fill:#cce5ff,stroke:#0066cc,color:#333
  class S1,S2,S3,S4 skill
  class M1,M2,M3,M4 mcp
```

### Why a Skill and not an MCP server?

The PDF family follows a simple rule: **deterministic computation (cryptography, parsing, judgment) belongs in MCP servers; procedures, narrative and knowledge belong in Skills**. Since pdf-verify-mcp v0.7.0, even the 4-value verdict is computed by its deterministic `evaluate_policy` rule engine — *the judge is code, the narrative is the LLM*. The Skill orchestrates profiles and ordering, explains why rules fired, and cites legal grounds; it never overrides the verdict.

## What an audit looks like

1. **Profile selection** — use the profile the user names; otherwise infer the document domain (contract, invoice, medical record, …) from the request, then from the content (`summarize`'s first-page preview and the title), and load the matching profile from `references/`. A file name alone never decides the profile. When the grounds are weak, the audit runs with `general` and the report says so on its first line. When the profile was inferred, `evaluate_policy` is also run with `general`, and the report notes it if the two verdicts differ
2. **Verification & verdict** (all files) — `evaluate_policy` with the chosen profile: it runs `verify_signatures` / `verify_integrity` / `detect_pades_level` (plus `validate_conformance` for preservation profiles) internally and returns the verdict with fired rule IDs. Same file + same profile = same verdict, immune to LLM drift
3. **Interpretation** — explain each fired rule with the built-in table (e.g. *POL-CAUTION-TRUST-NOT-EVALUATED means cryptographic integrity only, signer identity unverified*), deep-diving with individual tools where needed
4. **Profile checks** — e.g. signing-time cross-check for contracts, PDF/UA for medical/government (checks `evaluate_policy` doesn't cover)
5. **Legal grounding** (optional) — fetch the actual statute text via houki MCPs, with source URLs
6. **Trust Report** — findings table with per-check tool provenance, warnings, and the engine's recommendation:

| Recommendation | Meaning |
|---|---|
| `trust_and_use` | valid + trusted chain + no revocation + all required profile checks passed |
| `use_with_caution` | cryptographically valid but identity unevaluated / revocation unknown |
| `human_review_required` | indeterminate results, DocMDP violations, failed required checks |
| `reject` | invalid — digest mismatch, failed signature, or confirmed revocation |

## Domain profiles

| Profile | Typical documents | Emphasis |
|---|---|---|
| [contract](skills/pdf-trust/references/contract.md) | Contracts, NDAs, purchase orders | Signer identity, signing-time consistency, PAdES B-T+ |
| [financial](skills/pdf-trust/references/financial.md) | Invoices, financial statements, tax filings | Long-term verifiability (LTV, PDF/A), Japanese e-bookkeeping law |
| [legal](skills/pdf-trust/references/legal.md) | Litigation materials, legal documents | Evidential strength, full revision history |
| [medical](skills/pdf-trust/references/medical.md) | Referral letters, test reports | Most conservative judgments, PDF/UA |
| [government](skills/pdf-trust/references/government.md) | Administrative documents, public notices | PDF/A archival, PDF/UA, deep cert chains (GPKI) |
| general | Everything else | Base verification only |

## Prerequisite MCPs

| MCP | Required | Role |
|---|---|---|
| [@shuji-bonji/pdf-verify-mcp](https://www.npmjs.com/package/@shuji-bonji/pdf-verify-mcp) | **Yes** | Signature verification, tamper detection (**object-level revision diff from v0.10.0**), PAdES level, PDF/A validation (**PDF/A-4 from v0.11.0**). **v0.53.0 or later is recommended** (v0.21.0 or later is the minimum for the output shapes this skill reads). v0.51.0 to v0.53.0 changed how changes after a certification signature (DocMDP) are assessed: a trailer `/Root` pointed at another catalog is `violated`, a visible signature or a filled-in form field added to a P=2 or P=3 document is `permitted`, and the structure-tree entries that tag an annotation added to a tagged P=3 document are `permitted`. Older versions return a different `violationAssessment` for the same document. Three things changed. v0.15.0 stopped swallowing a `/Prev` link that could not be followed — before it, a document with 8 revisions and 5 signatures came back as having one, so a report promising the *full* revision history could not be written at all. v0.16.0 made the answer a field, `revisionChain: { status, missing }`; until then the only signal was English prose in `notes`, and this skill decided whether it could promise a full history by matching sentences. v0.17.0 added `revisionCountAgreement: { status, causes }` — the `startxref` count and the listed revisions differ lawfully (linearisation, an incomplete chain), and this field says whether the difference is explained; `unaccounted` means the file holds a `startxref` the walked chain does not reach, which is the case worth opening the file over. **v0.20.0 put `scope` — the scope of the reading, not a verdict — at the head of every report**: `reconstructed: true` means the cross-reference table was rebuilt by the tool and is not the one the file carries, so the signature list may be incomplete. **v0.20.0 also changed the `code` of a refusal that names a clause from `INTERNAL_ERROR` to `PARSE_FAILED`** — before that, "this document violates §7.5.4" and "the server crashed" came back under the same code, and this skill filed the former under "checks not performed". **v0.21.0 changed the top level of `verify_signatures` and `detect_pades_level` from an array to an object** (`{ scope, signatures }` / `{ scope, levels }`). **v0.27.0 changed verdicts**: validity and revocation are judged at the time of a verified timestamp (ISO 32000-2 §12.8.3.4.5 / §12.8.3.4.6), and a revoked signer certificate is `revoked_after_validation_time` (`use_with_caution`) only when a timestamp proves the signature predates the revocation — otherwise `indeterminate`, where earlier versions said `invalid`. **v0.28.0** stops using revocation information older than `revocationFreshness` (default 24 hours) as evidence for `good`. **v0.29.0** stopped cutting JSON at 25,000 characters — earlier versions could return a body that does not parse with `isError: false` — and marks capped lists with `xxxTruncated: { returned, total }`. **v0.30.0** adds `facts.content` to `evaluate_policy` — the ISO 32000-2 §12.8.7 counts of scripts and launch / remote / submit actions, and the number of `/Subtype /Redact` annotations still in the file — with two rules, `POL-CAUTION-REDACT-PENDING` (a redaction was never applied, so the marked content is still there, §12.5.6.23) and `POL-CAUTION-ACTIVE-CONTENT`. **v0.33.0** moves error responses to the family shape (pdf-verify-mcp#35): `PARSE_FAILED` becomes `INVALID_PDF`, `FILE_NOT_FOUND` becomes `DOC_NOT_FOUND`, `suggestion` becomes `hint`, and `error` changes from `true` to an English sentence. 0.33.x still carries the old names (`detail.legacyCode`, `message`, `suggestion`); the next minor removes them. This skill reads these from v0.8.1 (0.27.0 / 0.28.0), v0.8.2 (0.29.0), v0.8.3 (0.30.0) and v0.8.4 (both the old and the new error names). **v0.36.0** reads only inside the folders set when the server is started (`LOCATIONS_NOT_SET` when none is set) and removes the `trust_anchors` and `trusted_ocsp_responders` arguments (the user sets trust anchors in `PDF_VERIFY_TRUST_ANCHORS` or in `trustAnchors` of the config file). From v0.9.0 this skill does not pass trust anchors as arguments, and when no folder is set it asks the user to set one and stops. **v0.38.0** renames the arguments to camelCase (`filePath`, `responseFormat`, `checkRevocation`, `revocationFreshness`); 0.38.x still accepts the old names and 0.39.0 rejects them. From v0.10.0 this skill uses the new names. The prose fallbacks for older versions are written out in `SKILL.md`. |
| [@shuji-bonji/pdf-reader-mcp](https://www.npmjs.com/package/@shuji-bonji/pdf-reader-mcp) | No | Signature field structure, metadata. **`locate_objects` (v0.10.0+) turns "which objects changed after signing" into a page and a rectangle** — effectively required if the report is to name locations |
| [@shuji-bonji/pdf-spec-mcp](https://www.npmjs.com/package/@shuji-bonji/pdf-spec-mcp) | No | ISO 32000 citations for deviations |
| [houki-egov-mcp](https://github.com/shuji-bonji/houki-egov-mcp) / [houki-nta-mcp](https://github.com/shuji-bonji/houki-nta-mcp) etc. | No | Japanese statute / tax-ruling grounding |

`pdf-verify-mcp` is declared in this plugin's `dependencies`, so installing the Skill installs it too (Claude Code v2.1.110 or later). Without the optional MCPs the skill degrades gracefully: skipped checks are reported as *not performed (tool not connected)* rather than silently dropped.

```jsonc
// claude_desktop_config.json — minimal setup
{
  "mcpServers": {
    "pdf-verify-mcp": {
      "command": "npx",
      "args": ["-y", "@shuji-bonji/pdf-verify-mcp"]
    }
  }
}
```

## Installation

### A. Marketplace (recommended)

Registered in [shuji-bonji/claude-plugins](https://github.com/shuji-bonji/claude-plugins):

```bash
/plugin marketplace add shuji-bonji/claude-plugins
/plugin install pdf-verify-mcp@shuji-bonji   # required MCP
/plugin install pdf-trust@shuji-bonji
```

### B. Manual clone (Claude Code)

The skill body lives under `skills/pdf-trust/`, so copy (or symlink) that directory:

```bash
git clone https://github.com/shuji-bonji/pdf-trust-skill
mkdir -p ~/.claude/skills
cp -r pdf-trust-skill/skills/pdf-trust ~/.claude/skills/pdf-trust
```

### C. Cowork (Claude Desktop)

Add the marketplace URL (`https://github.com/shuji-bonji/claude-plugins`) via **Settings → Customize → Plugins**, or download the `.plugin` file from Releases and upload it. Alternatively, package `skills/pdf-trust/` as a `.skill` (zip) file and add it via **Settings → Capabilities → Skills**.

## Directory layout

```
pdf-trust-skill/
├── .claude-plugin/
│   └── plugin.json          # Plugin manifest (marketplace form factor)
├── skills/
│   └── pdf-trust/
│       ├── SKILL.md         # Main playbook loaded by Claude
│       └── references/      # Domain profiles (loaded on demand)
│           ├── contract.md
│           ├── financial.md
│           ├── legal.md
│           ├── medical.md
│           └── government.md
├── README.md                # This file
├── README.ja.md             # Japanese version
└── LICENSE                  # MIT
```

> The skill instructions (`SKILL.md`, `references/`) are currently written in **Japanese**. Claude follows them regardless of the conversation language, and the audited PDFs can be in any language — but the built-in legal grounding targets **Japanese law** (Electronic Signature Act, e-bookkeeping preservation rules).

## Design notes

- Verdict interpretation is grounded in the actual observed behavior of `pdf-verify-mcp` (e.g. a self-signed leaf configured as a trust anchor yields *untrusted: not a CA certificate*; re-encrypting a signed PDF legitimately breaks its signature).
- The skill never lets Claude infer validity from structure alone — every authenticity claim must cite an MCP verification result.
- Statute citations must come from houki MCPs (primary sources with URLs), never from model memory.

## Evaluation

The initial release was benchmarked against a no-skill baseline on three scenarios (contract acceptance audit, DocMDP tamper detection, long-term storage audit): **15/15 assertions passed with the skill vs 11/15 without**. The gap came from unified recommendation vocabulary, domain procedures, and primary-source legal citations.

## License

MIT. This skill produces **technical findings, not legal advice**. Final decisions on legal effectiveness, evidential weight, or regulatory compliance belong to the user and, where required, qualified professionals.

## Related projects

| Project | Role |
|---|---|
| [pdf-verify-mcp](https://github.com/shuji-bonji/pdf-verify-mcp) | Authenticity layer — cryptographic verification (required) |
| [pdf-reader-mcp](https://github.com/shuji-bonji/pdf-reader-mcp) | Structure layer — PDF internals inspection |
| [pdf-spec-mcp](https://github.com/shuji-bonji/pdf-spec-mcp) | Canon layer — ISO 32000 specification access |
| [houki-research-skill](https://github.com/shuji-bonji/houki-research-skill) | Sibling orchestration skill for Japanese law research |
| [claude-plugins](https://github.com/shuji-bonji/claude-plugins) | Personal marketplace (future distribution channel) |
