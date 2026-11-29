---
name: qruiq-ui-standards
description: |
  DEPRECATED alias — superseded by `saas-ui-standards`. Redirects immediately
  to `~/.agents/skills/saas-ui-standards/SKILL.md` for all SaaS UI and
  interaction standards, anti-slop rules, engineering pitfalls, and audit
  workflows. Keep this alias only so legacy project references continue to work.
allowed-tools:
  - Read
---

# qruiq-ui-standards (Superseded by `saas-ui-standards`)

> **This skill has been superseded by `saas-ui-standards` (2026-11-29).**
> Do NOT follow legacy May 2026 rules from older versions of this file (several
> were explicitly overridden: inner table vertical scroll, any thick focus
> outlines/rings (optional 1px border highlight only), any system/browser-native
> UI components, glassmorphism/large radii on SaaS workbenches, and
> HeroUI/shadcn-only restriction on existing repos). Also enforces **OCD-grade
> layout & pixel alignment (`<=1px`)** across implementation and refactoring,
> and **headless-only browser verification** (never open or disturb the user's
> visible browser).

## Mandatory Action

Immediately read and follow the canonical standard and its topic references:

- Primary spec: `~/.agents/skills/saas-ui-standards/SKILL.md`
- Topic references: `~/.agents/skills/saas-ui-standards/references/`
  - `visual-and-anti-slop.md`
  - `layout-and-navigation.md`
  - `data-tables-and-lists.md`
  - `overlays-and-forms.md`
  - `engineering-pitfalls.md`
  - `audit-and-redesign-workflow.md`
  - `redesign-workflow.md` (Mode 3 full-system parallel redesign + `scripts/params.py`)

For creative marketing landing pages, pair with `unslop` or `design-taste-frontend`. For read-only UX code audits, pair with `qruiq-review-ux`.
