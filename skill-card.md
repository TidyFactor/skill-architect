# Skill Card — `tidyfactor-skill-architect`

## Description
`tidyfactor-skill-architect` is the master governance engine that creates, audits, reviews, and tests AI coding agent skills against the 15 TidyFactor structural rules.

This skill is **ready for commercial and non-commercial use**.

## Owner
**TidyFactor Engineering** — Maintained under [TidyFactor](https://github.com/TidyFactor) (`hello@tidyfactor.com`).

## License/Terms of Use
[Apache-2.0](LICENSE)

## Use Case
- **Primary users**: Skill authors, platform architects, and AI coding agents.
- **Intended tasks**: Scaffolding new skills (`init`), structural compliance audits (`audit`), 6-axis periodic reviews (`review`), scenario generation (`test`), and growth evaluation (`grow`).
- **Out of scope / anti-triggers**: General prompt writing or non-skill content creation.

## Deployment Geography for Use
Global (8-language documentation: EN, AR, FA, ES, PT, ZH, DE, FR).

### Requirements / Dependencies
- **Requires API Key or External Credential**: `No`
- **Credential Type(s)**: `None`
- **Runtime / External Tools**: `Python 3.12+`, `Node.js 18+` (for `tools/validate_skill.py` and `tools/build-skill.js`).
- **Network Access**: `None`

Do not include secrets in prompts, logs, or output; use least-privilege credentials and rotate keys as appropriate.

## Known Risks and Mitigations
- **Risk**: `tools/build-skill.js` writes packaged archives to `dist/` and syncs copies to agent directories.
  **Mitigation**: Guarded by `fs.lstatSync(...).isSymbolicLink()` (added in PR #20) so active NTFS Junctions pointing to SSOT are never deleted or overwritten.
- **Risk**: Automated audits may flag false positives in documentation rules if read without context.
  **Mitigation**: Binary `## Validation checklist` enforced across every workflow, paired with human review before release.

## References
- **Repository**: `https://github.com/TidyFactor/skill-architect`
- **Release Tag**: `v2.7.1`
- **Security & Benchmark**: [BENCHMARK.md](BENCHMARK.md) (`SkillSpector v2.14.0 --no-llm`)
- **Baseline**: [`.skillspector-baseline.json`](.skillspector-baseline.json)
- **Detached Signature (OMS)**: `Pending` (trust anchor not yet provisioned; fail-open mode)

## Skill Output
- **Output type(s)**: Markdown specs, audit reports, validation exit codes, and `.skill` archives.
- **Output format**: Markdown, YAML, JSON, ZIP (`.skill`).
- **Output parameters**: Enforces `SKILL.md` frontmatter (`<= 1024` chars) and `references/{commands,workflows,memory}/`.
- **Side effects & limits**: Read-only during `audit`/`review`; creates/updates skill files only inside the targeted skill directory during `init`.

## Skill Version
`v2.7.1` (synchronized with `package.json`, `.tidyfactor`, `brand.yaml`, and `CHANGELOG.md`).

## Ethical Considerations
Authors must verify that generated skills declare accurate tooling scopes, respect secret-hygiene rules, and pass security scanning before broad redistribution.
