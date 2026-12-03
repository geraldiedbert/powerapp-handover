# Power Apps UI Design System

## Visual direction
Clean Microsoft 365-style dashboard: Segoe UI, blue accents, light grey-blue screen background, white content cards, dark slate text, soft borders, accessible contrast. In view mode, reduce the appearance of editable white boxes.

## Core tokens
| Token | Power Fx RGBA |
|---|---|
| Primary blue | `RGBA(0,120,212,1)` |
| Screen background | `RGBA(243,246,250,1)` |
| Card background | `RGBA(255,255,255,1)` |
| View-only field | `RGBA(248,250,252,1)` |
| Main text | `RGBA(30,41,59,1)` |
| Secondary text | `RGBA(71,85,105,1)` |
| Subtle border | `RGBA(225,230,235,1)` |

## Status badge palette
| Status | Fill | Text | Border |
|---|---|---|---|
| Drafting | `RGBA(229,231,235,1)` | `RGBA(55,65,81,1)` | `RGBA(107,114,128,1)` |
| Awaiting Section Head | `RGBA(253,230,138,1)` | `RGBA(146,64,14,1)` | `RGBA(217,119,6,1)` |
| Awaiting Branch Head | `RGBA(147,197,253,1)` | `RGBA(30,58,138,1)` | `RGBA(37,99,235,1)` |
| Sent & Completed (and legacy Issued) | `RGBA(134,239,172,1)` | `RGBA(20,83,45,1)` | `RGBA(22,163,74,1)` |
| Filing Documents | `RGBA(221,214,254,1)` | `RGBA(76,29,149,1)` | `RGBA(124,58,237,1)` |
| Filing Failed | `RGBA(254,202,202,1)` | `RGBA(127,29,29,1)` | `RGBA(220,38,38,1)` |

`conStatusBadgeRequests` and `conStatusBadgeApprovals` both use this palette through the `st*` constants. Badge sizing guidance: semibold, size 11, height 30, width ~160, centered, border thickness 1. Confirm against screen density.

## Components
- **Cards:** white, subtle border, padded sections: Project Information, Reference Information, Signatories, Documents.
- **Text inputs:** white in Edit; very light grey in View; dark readable text; border reduced or removed in View.
- **Signer combo boxes (`cmbSectionHead`, `cmbBranchHead`):** selected name visible in View; defaults from `commteam-members` by email.
- **Document chips:** icon + title + `Open ↗`; clickable in read-only approval screens. Link control itself must remain interactive and SharePoint file permissions must allow opening.
- **Refresh:** blue Reload icon, consistent across dashboards and detail views. Refreshing an editable form may discard unsaved changes, so warn first.
- **Buttons:** primary blue for submit/approve, neutral for Save Draft, red/danger for Reject; avoid using color alone to communicate state.

## Source-editing rules for AI
- The files in `app/` are **Power Apps YAML control definitions**, even though they have an `.xml` extension. Preserve `Control`, `Variant`, `Properties`, `Children`, version suffixes and leading `=` formulas.
- For genuine XML, preserve well-formed markup, namespaces, attributes and escaped characters.
- Strip HTML editor artefacts (`<em>`, `<br>`) from copied Power Fx.
- Preserve `ThisItem` (gallery row), `Self`, `Parent`, locale separators and exact control/column names.
- Follow the naming rules in [variables-and-controls.md](variables-and-controls.md). Control names must be unique across the whole app.
- Prefer minimal targeted edits; never rewrite business logic merely to change style.
- Distinguish code review from testing in Power Apps Studio.