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

> **This skill has been superseded by `saas-ui-standards` (2026-11-30).**
> Do NOT follow legacy May 2026 rules from older versions of this file.
> Canonical rules enforce: **primary list/table pages = list-region-only scroll +
> bottom-pinned pagination** (with `w-full`, selectable page size `>=20`, and
> zero double-nested vertical scrollbars), **silky zero-flicker interactive
> animations** (no close blink, no refetch empty/skeleton flash, no `transition-all`),
> zero thick focus outlines/rings (optional 1px border highlight only), zero
> system/browser-native UI components, **OCD-grade layout & pixel alignment
> (`<=1px`)** across implementation and refactoring, **headless-only browser
> verification** (never open or disturb the user's visible browser), and
> auto-detecting existing UI frameworks.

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
