---
name: qruiq-review-ux
description: |
  Review-only audit of SaaS UI, interaction UX, anti-slop craft, and frontend
  engineering pitfalls — aligned with `saas-ui-standards`. Auto-detects the
  project's UI stack (HeroUI, shadcn/Radix, AntD, MUI, native SwiftUI/Electron,
  plain Tailwind) and scans for: destructive confirms, loading/disabled states,
  toasts, optimistic updates, form focus/validation/save guards, empty/error
  separation, keyboard a11y, error boundaries, purposeful motion,
  anti-redundancy chrome (one primary button, no repeated nav titles, no
  single-entry settings, no visible-label tooltips), desktop density vs mobile
  44px tiering, full-width tables/lists (list-region scroll + pinned bottom
  pagination on primary list pages, zero nested vertical scroll, page size
  >=20), right-side detail drawers, one-frame-per-surface (no nested borders),
  OCD-grade layout & pixel alignment (`<=1px` heights, edges, table headers,
  equal card rows), silky zero-flicker animations, zero thick focus
  outlines/rings (optional 1px border highlight only), zero system-native UI components, anti-slop visual checks,
  privacy/i18n rules, and Tailwind/Radix engineering pitfalls. Reports issues
  with severity and recommended fix — NEVER modifies project source code.

  Triggers: "review UX", "audit interactions", "check UX", "交互审查",
  "优化交互", "交互细节", "UX best practices", "review UI patterns", "检查界面",
  "UI 审查", "交互优化", "design review", "设计审查", "组件审查".
allowed-tools:
  - Bash
  - Read
  - Write
  - Grep
  - Glob
---

# qruiq-review-ux

> **Review-only.** Audit the current project against `saas-ui-standards`
> (`~/.agents/skills/saas-ui-standards/SKILL.md`) and produce a structured
> report with file paths, line numbers, severities, and concrete fixes.
> **This skill NEVER edits source code.**

## Parameters

| Parameter | Required | Default | Description |
| --- | --- | --- | --- |
| `SCOPE` | No | `full` | Audit scope: `full` (entire app) or a specific directory path (e.g. `app/dashboard`) |

## Steps

**Execute all steps directly. Do not list as TODOs.**

### 0. Detect UI Stack (Do NOT assume HeroUI)

Inspect `package.json`, `components/ui/`, and native project markers (`Package.swift`, `electron/`, `src-tauri/`) to identify the existing UI stack:
- HeroUI (`@heroui/react`), shadcn/ui (`@radix-ui/*` + `components/ui/`), AntD, MUI, Fluent, Primer, native SwiftUI/AppKit, Electron/custom CSS, or plain Tailwind.
- Never penalize an existing repo for using its established framework; flag mixing a second competing primitive library AND flag ANY raw system/browser-native UI control unconditionally.

### 1. Determine Scan Scope (Incremental vs Full)

Uses a file-level cache at `.qruiq-review-ux/` in the project root. Each scanned file writes `.qruiq-review-ux/<relative-path>.json`.

- If `.qruiq-review-ux/` does NOT exist (or `last_commit` no longer exists after rebase) -> **Full scan** of all UI source files in `SCOPE` (`*.tsx`, `*.ts`, `*.css`, `*.swift`, `*.vue`, excluding `node_modules`, `.next`, `dist`, `build`).
- If `.qruiq-review-ux/` exists -> **Incremental scan** via `git diff --name-only <last_commit> HEAD` + untracked files (`git ls-files --others --exclude-standard`). Remove stale cache entries for deleted files.
- Ensure `.qruiq-review-ux/` is listed in `.gitignore`.

### 2. Scan Files (Read Full Files, Not Shallow Grep)

Read each target file in full and audit it against ALL checklist categories (**A–U** below). Write `.qruiq-review-ux/<relative-path>.json`:

```json
{
  "file": "app/dashboard/page.tsx",
  "scanned_at": "2026-11-29T08:00:00Z",
  "commit": "ae68566",
  "issues": [
    {
      "line": 42,
      "category": "P",
      "severity": "P0",
      "summary": "Table wrapped in max-h-[70vh] overflow-auto inside a scrolling page and uses w-fit",
      "recommendation": "Use w-full with overflow-x-auto only; give primary text column w-full max-w-0 min-w-[16rem] and scrollIntoView on page change"
    }
  ]
}
```

Write an entry with `"issues": []` when clean so incremental runs know the file was audited.

### 3. Update Cache Metadata

Write `.qruiq-review-ux/_meta.json`:

```json
{
  "last_commit": "<HEAD sha>",
  "last_scan": "<ISO timestamp>",
  "detected_stack": "<detected UI stack>",
  "total_files_scanned": 42,
  "scan_mode": "full | incremental"
}
```

### 4. Merge & Output Report

Merge cached results for unchanged files with fresh results for scanned files and output:

```markdown
# SaaS UI & Interaction Audit Report

## Summary
- Detected stack: <stack>
- Total issues found: N
- P0 Critical: N | P1 High: N | P2 Medium: N | P3 Low: N

## Issues

### P0 Critical
#### 1. [File:Line] Short description
- **Category**: (e.g. P. Data Table & Pagination UX)
- **Problem**: What is wrong
- **Recommendation**: Concrete fix aligned with saas-ui-standards
- **Code snippet**: 3–5 offending lines
```

**Severity Levels:**
- **P0 Critical**: Data loss without confirmation, unguarded unsaved edits on heavy forms, silent mutation error swallowing, exposed actions without auth guard, permanent Radix/overscroll freeze traps, nested-dialog close leaks, full email/config-hidden privacy leaks, `w-fit` tables, double-nested vertical scrollbars, or `Page 3 of 1` filter dead ends, hardcoded Chinese strings breaking English UI.
- **P1 High**: Missing loading/disabled states, no toast feedback, nested borders (`线框套线框`), **layout/alignment defects (`>1px` drift: uneven heights or baselines on same-row controls, misaligned left/right rails across header/toolbar/table/footer, `<th>`↔`<td>` column offset, unequal-height sibling cards, accidental wraps on short buttons/dates, double-padded asymmetric gutters, modal-open page shift)**, **primary list/table pages scrolling pagination off-screen instead of locking scroll to the list region with bottom-pinned pagination**, **flickering/flashing interactive animations (modal close double-blink, empty/skeleton flash on paging or filtering, hover layout jitter, `transition-all` mount flash, `(0,0)` popover jump)**, duplicate labelled primary actions, visible header repeating selected nav name, single-entry Settings dialogs, left-side detail drawers instead of right-side, missing `cursor: pointer` in Tailwind v4, any thick focus outline or ring halo (`outline-2+`, `ring-2`, `ring-3`, `ring-offset-*`, default browser thick focus outline) on any interactive element, ANY system/browser-native UI component (`<select>`, `<datalist>`, native checkbox/radio/date/time/color/range, visible native `<input type="file">` chrome, `<details>`, unstyled `<dialog>`, native `title` tooltips, browser validation bubbles, `window.confirm/alert/prompt`), `DialogContent` missing `grid-cols-1`, flex pane missing `min-w-0`, dead Tailwind `/opacity` or `lib/` classes, WCAG AA contrast failures, error state masquerading as empty state.
- **P2 Medium**: Missing empty states, pagination missing size selector or `<20` default, missing IME guard or unmounting focused search inputs, tooltips repeating visible labels or using native `title`, missing URL/localStorage state persistence, viewport-only breakpoints ignoring container width, non-natural sorting or `▲▼` chevrons, UTC day grouping, missing dark-mode parity or embedded theme mismatch, AI-slop tells (glassmorphism, oversized radii, gradients, emojis, eyebrow spam).
- **P3 Low**: Minor spacing off the 4px grid, missing purposeful transitions or `prefers-reduced-motion`, trailing periods/exclamation marks in microcopy, minor icon/size inconsistency, non-`tabular-nums` numeric columns.

**Do NOT apply any fixes. Report only.**

---

## SaaS Interaction & UI Checklist (A–U)

### A. Destructive Actions — Confirmation Required
- Check `onClick` handlers invoking delete/remove/revoke/reset/cancel without a unified confirmation modal (never `window.confirm()`).
- Confirm copy must name the target and consequence (or exact count for bulk; type-to-confirm for irreversible actions); distinguish soft-delete vs permanent delete; danger button on right; Cancel gets default focus; `Escape` cancels.

### B. Loading, Disabled & Semantic Stability
- Async buttons show loading spinner + disabled only while in-flight (never disabled before validation runs).
- Initial loads use geometry-matched skeletons (never unmount search/filter toolbars during refetches).
- Long background jobs offer dismissible progress that continues in background.
- **A focused button must NEVER change its action semantics when async results arrive.**

### C. Toast & Async Feedback
- Every mutation surfaces feedback on success (`~3s` auto-dismiss) and failure (persistent with retry/actionable copy); never `window.alert()`.
- Unavailable controls explain why (inline Alert or disabled-button tooltip), never silent dead buttons.

### D. Optimistic Updates & Immediate Echo
- Simple toggles/favorites update optimistically and roll back with toast on error.
- Inline blur-saved fields echo immediately without requiring refresh; never fake success before server acknowledgement on critical writes.

### E. Forms, Focus & Save Semantics
- **Focus styling (no thick focus outlines/rings anywhere)**: flag ANY thick focus outline or ring halo (`outline-2+`, `ring-2`, `ring-3`, `ring-offset-*`, default browser thick focus outline) across ALL interactive elements (inputs, textareas, selects, buttons, tabs, checkboxes, switches, links, cards, rows). Only a crisp **1px border highlight** (when needed, e.g. `focus-visible:border-ring` / `aria-invalid:border-destructive`) is acceptable.
- **Save split**: low-risk single fields blur-save (no Save checkmark button); heavy docs/compound settings/permissions use explicit Submit + full-path unsaved-change guard (switch object, switch tab, close, back).
- Label above input (no placeholder-as-label); inline field-tagged errors directly below field (`aria-invalid`, scrolled into view on narrow screens); preserve user inputs/attachments on error; OTP uses small per-digit boxes with paste support.

### F. Empty vs Error States & Honest Data
- Empty state = icon + concise reason + relevant CTA.
- **Error state NEVER falls back to empty state** — render explicit error UI with Retry and hide stale counts.
- `null` / 0 valid samples NEVER rendered as `0%` or `0`; unconfigured cells show `Not configured`; counts match actual query scope; deprecated entries hidden by default.

### G. Keyboard Accessibility & Focus Management
- No `<div onClick>` without semantic button/link or keyboard handlers; icon-only buttons carry `aria-label`.
- Modals/drawers trap focus, support `Escape` (checking `e.defaultPrevented` on host listeners), and return focus to opener on close.
- Tab order matches visual order; single `<h1>` per page (`sr-only` when visually omitted).

### H. Error Boundaries & Static Modal Hosts
- Route-level error boundaries (`error.tsx`) + local boundaries for dynamic/third-party panels; never expose stack traces.
- Global modal hosts imported statically (flag `next/dynamic` lazy modal hosts that 404 after deploys).

### I. Silky, Zero-Flicker Transitions & Motion
- Explicit GPU-composited transitions only (`transition-colors`, `transition-opacity`, `transition-[transform,opacity]`, 120–200ms with unified easing); flag `transition-all` (causes mount/layout flashes) and animated layout properties (`width`, `height`, `margin`).
- **Zero flicker/flash**: flag conditional dialog unmounting (`{open && <Dialog open={open}>}`), missing `lastContent` ref on closing dialogs, heavy `backdrop-blur` scrims flashing on close, pagination/filter/tab refetches flashing blank/empty/skeleton instead of keeping previous rows visible, hover geometry shifts (border/font-weight/icon mount jitter), and `(0,0)` popover first-frame jumps.
- Flag meaningless looping/bouncy motion (`animate-pulse` on non-live items, `hover:scale` on cards, decorative card tilt); respect `prefers-reduced-motion`.

### J. Anti-Redundancy Chrome & Progressive Disclosure
- **One labelled primary action per page** — flag two stacked labelled primary buttons; contextual card/row repeats must be ghost icon buttons.
- **No repeated nav title** — flag visible page H1 repeating an already-selected sidebar/tab/switcher label, plus filler subtitles/eyebrows/empty placeholders.
- **No single-entry Settings dialogs/menus** — flag Settings popovers containing only 1 item or opening empty.
- **No redundant tooltips** — flag nav tooltips shown when text labels are visible, truncation tooltips without overflow check, and any native `title` attribute.
- Account actions (`Sign out`, `Settings`, `Billing`) live in user avatar dropdown; danger zones collapsed/bottom; secondary editor tools fold into existing Save/Header bars.

### K. Navigation, IA & Split Panes
- Public / Workspace / Admin chrome strictly separated; `/` reachable by signed-out visitors; logo links to `/`.
- Single active-route matcher (`prefix + most-specific wins`) — flag double-highlighted nav items.
- Semantic links for nav items; contextual sidebar submenus driven by one responsive state flag; collapsed sidebar groups show actionable dots only.
- Multi-pane workbenches use shared drag-resizable handles (`localStorage` persisted, min main-pane floor, no drag-to-collapse, WAI-ARIA keys).

### L. OCD-Grade Layout & Alignment, Desktop Density & Container Responsiveness
- **Pixel alignment (`<=1px` tolerance)**:
  - Flag mismatched heights or vertical centers across sibling controls on the same toolbar/form/footer row (inputs, selects, buttons, search, segmented tabs must share exact height and `items-center`).
  - Flag ragged left/right rails between page header, toolbar, table/cards, and pagination; flag modal header/body/footer horizontal padding mismatch; flag sidebar nav icons lacking a fixed width slot (`w-4 shrink-0`) causing jagged label x-positions.
  - Flag `<th>` vs `<td>` alignment or padding mismatch; flag grid cards missing `h-full flex flex-col` / `mt-auto` footers (unequal row heights); flag missing `whitespace-nowrap shrink-0` causing awkward wraps on short labels/badges/dates; flag multi-line wrap offset from per-item `ml-*` instead of `gap-*`; flag asymmetrical double-padding or layout shift on modal open/async loading.
- Desktop (`>760px`): compact Codex-like proportions (`28–36px` sidebar rows, `14–16px` icons, `40px` single-row toolbar, uniform `36–40px` control heights) — flag over-inflated loose rows.
- Mobile (`<=760px`): `>=44x44px` tap targets, `>=16px` inputs (no iOS zoom), `dvh` instead of `vh`, `env(safe-area-inset-bottom)`, zero horizontal overflow.
- Flag viewport-only breakpoints where opening a sidebar or inspector crushes main content (use Container Queries).

### M. Search & Filter UX
- `300ms` debounce, `Enter` immediate, `×` clear button, **IME composition safe**.
- Focused expandable search input must NEVER unmount when emptied.
- Any non-page filter/sort change MUST reset `page=1`; out-of-range pages auto-clamp; stale-request guard present.
- Picker with zero matches offers sticky keyboard-reachable `Create "<query>"` item where creation is supported.

### N. File Upload & Media Lightbox UX
- Drop zone highlight, client type/size validation, upload progress, thumbnail preview, remove before submit.
- Image Lightbox: double-click zoom, frozen gallery snapshot, `click.detail > 1` guard, 500ms/24px trusted-only click-shield after pointer close, `←`/`→` `preventDefault()`.

### O. Multi-Tenant Permissions, Share Portals, Privacy & i18n
- No flashing restricted content before redirect; actions gated by server `allowedActions`; deep-link auth returns to original URL.
- **Share portals**: same canvas color as internal app (check empty-state early returns); **config-hidden items silently omitted** (flag `"N items hidden on this share"`).
- **Email privacy**: person-label email displays show username only (`@` prefix) everywhere outside Super Admin user review.
- **i18n**: English default, zero hardcoded Chinese in JSX, whole-tree `en`/`zh` key parity, safe function replacer for `$` placeholders.

### P. Data Table, List-Region Scroll & Bottom-Pinned Pagination UX
- **Tables MUST be `w-full`** — flag `w-fit` tables leaving right-side void.
- **Primary list/table pages**: workspace pane must lock to viewport height (`flex flex-col min-h-0 overflow-hidden`) so **only the list/table region scrolls** (`flex-1 min-h-0 overflow-auto`, sticky `<thead>`), header/toolbar stays fixed at top, and **pagination (and bulk bar) stays pinned at the bottom** (`shrink-0 border-t`) — flag list pages where pagination scrolls off-screen.
- **Embedded tables inside multi-section scrolling pages/dialogs**: flag double-nested vertical scrollbars (`max-h-* overflow-y-auto` inside an already-scrolling outer container); allow `overflow-x-auto` only, with primary text column `w-full max-w-0 min-w-[...]`, `whitespace-nowrap` short headers, `sticky left-0` primary / `sticky right-0` actions when wide, and scroll-to-top on page change.
- **Pagination**: must support selectable page size and default `>=20`; flag fixed small sizes, missing total/position, or refetches that flash empty/skeleton instead of keeping previous rows visible.
- Fixed column definitions across rows; leading-column bulk checkboxes; single Lucide `ArrowUp`/`ArrowDown` sort indicator (flag `▲▼`); natural numeric sorting; `tabular-nums` on numbers; local-timezone date dividers (flag UTC day splitting).

### Q. Overlays: Unified Modals & Right-Side Detail Drawers
- Short create/edit/confirm/sign-in use centered unified Modal (flag bottom sheets on desktop and `/resource/new` short routes).
- **Detail inspection uses Right-Side Drawer** (flag left-side detail drawers); URL-backed selection, Prev/Next, preserves dirty host forms.
- Modal bounds: `max-h-[min(85dvh,calc(100vh-8rem))] overflow-clip` with `shrink-0` header/footer; no arbitrary `max-w-[75ch]` dead void inside wide modals; complex settings use fixed-height two-pane rail (`1120px`) with **parent-off disabling (not hiding) child controls**; no stacked peer dialogs; 4-tier z-index contract (`1000/1001` -> `1010` -> `1090` -> `1100/1101`).

### R. Zero System-Native Components & Single-Kit Discipline
- **Unconditionally flag ANY system/browser-native UI component** (even in projects without HeroUI/shadcn — styled custom or headless components must be used instead): `<select>`, `<optgroup>`, `<datalist>`, `<input type="checkbox|radio|date|time|datetime-local|month|week|color|range">`, visible native `<input type="file">` chrome (must be `sr-only` behind a styled trigger/dropzone), `<details>`/`<summary>`, unstyled `<dialog>`, native HTML `title` tooltips, browser validation popups (missing `noValidate`), and `window.confirm/alert/prompt`.
- Flag importing a second competing UI primitive library in the same repo.

### S. Detected-Framework Best Practices
Apply ONLY the branch matching Step 0:
- **HeroUI**: semantic variants (`primary`/`secondary`/`tertiary`/`danger`) & semantic `color`, compound dot notation / official slots, consistent `size` tokens, typed props (no `any`), Tailwind Variants (`tv()`) / CSS tokens over inline `style={{}}`, wrap don't fork.
- **shadcn/ui + Radix**: modify `components/ui/` in place rather than double-wrapping, keep `cn()` as sole class merger, forward refs on triggers, sentinel values for Select v2+ (no `value=""`), accessible Radix primitives.
- **Native / Other Frameworks**: follow the host platform's native idioms, system fonts, appearance sync, and consistent design tokens.

### T. One Frame Per Surface & Anti-AI-Slop Visual Audit
- **Nested borders (`线框套线框`)**: flag cards inside cards, bordered rows inside bordered lists, bordered badges/callouts/segmented-control items, or inner dividers inside framed cards.
- **Color & light/dark craft**: flag dull all-gray light mode, near-black default buttons where accent belongs, light-mode status text failing WCAG AA 4.5:1, or embedded terminals mismatched with host theme.
- **AI-slop tells**: flag glassmorphism (`backdrop-blur-xl`), oversized `rounded-[28px]`, hue gradients/gradient text/glows, decorative emojis, uppercase tracked eyebrow spam, trailing periods on labels/buttons, exclamation marks / `Welcome back!` copy, fake-precise mock stats, or decorative icons before list names/table data/menu items.

### U. Frontend Engineering Pitfalls
- **Tailwind v4**: missing `@layer base` `button:not(:disabled) { cursor: pointer; }`; `border border-transparent` + `border-b border-<color>` turning rows into 4-sided boxes (must use `border-x-0 border-t-0 border-b`).
- **Tailwind dead classes**: `/opacity` modifiers on bare `var(--token)` config values; Tailwind class strings stored in unscanned directories (e.g. `lib/`).
- **Layout overflow traps**: `DialogContent`/`AlertDialogContent` missing `grid-cols-1`; `flex-1` pane missing `min-w-0`; user text/URLs missing `[overflow-wrap:anywhere]`; `::after` 44px hit-area causing micro-scrollbars; missing `overflow-clip` on workspace shell for anchor links.
- **Scroll & Radix traps**: `overscroll-behavior: contain` on `body` or short nested containers; multiple `@radix-ui/react-dismissable-layer` copies in lockfile; `{cond && <Dialog open={cond}>}` unmounting Radix before cleanup; missing `onInteractOutside` guard on sibling portals; host Escape listener missing `e.defaultPrevented`.

---

## Rules

- **NEVER edit source code files** — write ONLY inside `.qruiq-review-ux/` and `.gitignore`.
- Skip categories with zero issues in the final report.
- Cite exact `file:line`, concrete problem, and actionable fix for every issue.
- On incremental scans, merge cached unchanged files with fresh scans and prune deleted files from cache.
