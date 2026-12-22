# Skill Card — `<skill-name>`

> Canonical release record aligned with the **NVIDIA Skill Card** format (11 sections). Reviewers must be able to understand this skill's purpose, owner, output, risks, and release evidence without opening the source code first.

## Description
`<skill-name>` [does one concrete thing] for [target user or workflow].

This skill is **ready for commercial and non-commercial use**. *(Or specify: research/development only | demonstration only.)*

## Owner
**TidyFactor Engineering** — Maintained under [TidyFactor](https://github.com/TidyFactor) (`hello@tidyfactor.com`).

## License/Terms of Use
[Apache-2.0](LICENSE)

## Use Case
- **Primary users**: [Developers, AI coding agents, architects, marketers, etc.]
- **Intended tasks**: [Concrete workflows covered]
- **Out of scope / anti-triggers**: [Tasks where the agent must NOT activate this skill]

## Deployment Geography for Use
Global (multi-language documentation: EN, AR, FA, ES, PT, ZH, DE, FR).

### Requirements / Dependencies
- **Requires API Key or External Credential**: `[Yes / No / Optional]`
- **Credential Type(s)**: `[None / API key / OAuth Token / Cloud Credentials]`
- **Runtime / External Tools**: `[Python 3.12+ / Node.js 18+ / None]`
- **Network Access**: `[None / OSV.dev / GitHub API / specify]`

Do not include secrets in prompts, logs, or output; use least-privilege credentials and rotate keys as appropriate.

## Known Risks and Mitigations
- **Risk**: [Specific, plain-language risk — never vague statements like "model may be wrong".]
  **Mitigation**: [Concrete control, validation step, sandbox guard, or human review gate.]

## References
- **Repository**: `https://github.com/TidyFactor/<Repo>`
- **Release Tag**: `vX.Y.Z`
- **Security Scan (Tier 1)**: `SkillSpector` CI report / SARIF (`risk_score`: `[score]`, `[severity]`)
- **Evaluation Benchmark (Tier 3)**: [BENCHMARK.md](BENCHMARK.md) *(or planned)*
- **Detached Signature (OMS)**: `skill.oms.sig` *(pending signing anchor — see `oms-signing-guide.md`)*

## Skill Output
- **Output type(s)**: `[Code / Files / Analysis / JSON / Markdown / API calls]`
- **Output format**: `[Markdown / JSON / YAML / HTML / CSS / Python / JS]`
- **Output parameters**: `[Directory layout, naming rules, schema constraints]`
- **Side effects & limits**: `[Read-only vs file writes, overwrite guards, retention rules]`

## Skill Version
`vX.Y.Z` (synchronized with `package.json`, `.tidyfactor`, `brand.yaml`/`brand.json`, and `CHANGELOG.md`).

## Ethical Considerations
[Governance, human-in-the-loop review expectations, safety boundaries, and responsible use constraints.]
