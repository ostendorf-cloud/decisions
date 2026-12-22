<div align="center">

<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/wordmark-dark.svg">
    <img src=".github/assets/wordmark.svg" alt="decisions" height="48">
  </picture>
</h1>

**Decision records that bind several repositories of ostendorf-cloud**

[![License](https://img.shields.io/badge/license-Apache--2.0-00656e?style=flat-square&labelColor=24292f)](LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/ostendorf-cloud/decisions/check.yaml?label=CI&style=flat-square&labelColor=24292f)](https://github.com/ostendorf-cloud/decisions/actions/workflows/check.yaml)
[![Scorecard](https://img.shields.io/ossf-scorecard/github.com/ostendorf-cloud/decisions?label=scorecard&style=flat-square&labelColor=24292f&color=00656e)](https://scorecard.dev/viewer/?uri=github.com/ostendorf-cloud/decisions)

**[🤝 Contributing](CONTRIBUTING.md)** · **[🔒 Security](SECURITY.md)**

</div>

---

## ✨ What it is

This repository is the place for decisions that bind several repositories of the organization, one file per decision in `decisions/`. People and agents who work on one of these repositories read them before a change. [CONCEPT.md](CONCEPT.md) says what the repository leaves out.

## 🧭 Where a decision belongs

Take the first row that fits.

| The decision | Place |
|---|---|
| is a convention that other repositories follow too | a rule in a skill |
| is settled by the code, a linter config or a `CONCEPT.md` | nothing to write |
| is cheap to undo, has no real alternative, or raises no question later | nothing to write |
| binds one repository | `decisions/` in that repository |
| binds several repositories | `decisions/` in this repository |

The skill [`decisions`](https://github.com/ostendorf-cloud/skills/blob/main/skills/repo/decisions/SKILL.md) has the rules for writing, superseding and retiring a record.

## 🛠️ Development

Run `task setup` once, then `task check` before every push. CONTRIBUTING.md has the rest.
