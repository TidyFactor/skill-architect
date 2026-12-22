# OMS Cryptographic Signing Guide (`skill.oms.sig` / `plugin.oms.sig`)

<!-- last-verified: 2026-12-22 -->

Reference guide for adopting **OpenSSF Model Signing (OMS)** detached signatures across TidyFactor's 14 published skills and the `TidyFactor/TidyFactor` suite bundle.

> **Status**: Signing anchor is **not yet provisioned** (fail-open mode). Do **not** enable strict verification gates in CI or `@tidyfactor/cli` until Option A or Option B below is active.

## Signing Order (Mandatory Sequence)

1. Run Tier 1 structural + security scan (`validate_skill.py` + `SkillSpector --no-llm`).
2. Resolve or formally accept findings (`.skillspector-baseline.json`).
3. Complete `skill-card.md` (or `plugin-card.md` for suite bundles) and `BENCHMARK.md`.
4. Sign the **exact published directory** (`skill.oms.sig` or `plugin.oms.sig` at top level).
5. Publish the detached signature alongside GitHub Release assets.
6. Verify at install time or in CI.

> Signing proves **integrity and provenance** (nothing changed since review), not safety. Adding unsigned files after signing breaks strict verification.

## Verifier Installation

```bash
pip install model-signing pyopenssl certifi
```

*(Note: `model-signing 1.1.1` requires `pyopenssl` and `certifi` explicitly.)*

## Trust Anchor Options

### Option A — Sigstore OIDC Keyless on GitHub Actions (Recommended)
- Zero long-lived private keys to manage or rotate.
- Free for public `TidyFactor` GitHub repositories.
- Ties signatures directly to the GitHub Actions workflow identity (`id-token: write`).

### Option B — Self-Managed X.509 Certificate Authority
- Generate an offline root CA + publisher certificate (`tidyfactor-root-cert.pem`).
- Store the signing key strictly in encrypted CI secrets (never committed to Git).
- Publish only the public certificate `tidyfactor-root-cert.pem` in `TidyFactor/TidyFactor`.

## Verification Commands

### Single Skill (`skill.oms.sig`)
```bash
model_signing verify certificate SKILL_DIR \
  --signature SKILL_DIR/skill.oms.sig \
  --certificate_chain tidyfactor-root-cert.pem
```

### Suite / Plugin Bundle (`plugin.oms.sig`)
```bash
model_signing verify certificate PLUGIN_DIR \
  --signature PLUGIN_DIR/plugin.oms.sig \
  --certificate_chain tidyfactor-root-cert.pem \
  --ignore_unsigned_files
```
