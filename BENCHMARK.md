# BENCHMARK — `tidyfactor-skill-architect`

> **Single Source of Truth** for evaluation and security evidence. Unrun live evaluation dimensions are marked **`Pending`** — no estimated or fabricated numbers are published.

| Field | Value |
| :--- | :--- |
| **Skill Version** | `v2.7.1` |
| **Repository** | `https://github.com/TidyFactor/skill-architect` |
| **Scanner** | `SkillSpector v2.14.0` (`--no-llm`, clean copy excluding `dist/`) |
| **Measured Date** | `2026-12-22` |
| **Baseline Policy** | [`.skillspector-baseline.json`](.skillspector-baseline.json) (all 10 unique `HIGH` findings verified as documentation/ZWNJ false positives) |

## Five Evaluation Dimensions (`baseline → with skill`)

| Dimension | Status | Evidence / Notes |
| :--- | :---: | :--- |
| **Security (Tier 1)** | `PASS (baselined)` | Raw unique scan: `0 CRIT`, `10 HIGH`, `16 MED`, `1 LOW`. Forensically verified: `4× P2` (`README.fa.md` Persian `U+200C`/`U+200D`), `5× AS1` (documented agent install paths), `1× AR1` (Rule 9 spec prose). |
| **Correctness (Tier 3)** | `Pending` | Live agent eval dataset (`evals/evals.json`) not yet executed. |
| **Discoverability (Tier 3)** | `Pending` | Positive + negative trigger (`anti-triggers`) evals pending. |
| **Effectiveness (Tier 3)** | `Pending` | Sandbox `baseline → with skill` run pending. |
| **Efficiency (Tier 3)** | `Pending` | Token delta measurement pending. |

## Related Artifacts
- [Skill Card](skill-card.md)
- [CHANGELOG](CHANGELOG.md)
- [Baseline Suppressions](.skillspector-baseline.json)
