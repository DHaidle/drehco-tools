# Happy Path Load Board — Session Notes
_Last updated: May 15, 2026_

## File
`/Users/david/Documents/HappyPath_LoadBoard.html` — single self-contained HTML/JS/CSS file, ~2,167 lines.

## What's Built
- **Kanban board** with 7 pipeline stage columns (Rate Request → Ready to Invoice)
- **230 synthetic loads** generated with seeded RNG (seed 42) — consistent demo data
- **Card styles A / B / C** toggled from topbar
- **Company views** (Default, Dispatch Focus, Billing Focus, My Loads) + **user-saved views**
- **Linked / split columns** — duplicate a column, loads split A–Z / balanced / exceptions-first
- **Global filter bar** — Assigned To, Equipment, Pickup Date range, Delivery Date range
- **Per-column filter panel** — Exceptions Only, In Danger, Pickup/Delivery states, Regions, Claude Status
- **At-risk amber flag** — ~15% of pickup/in_transit loads flagged with pulsing dot
- **Entity columns** (Add Column → any of 7 types):
  - 🏢 Customer · 🚚 Carrier · 👤 Assigned To · 📤 Ship Date · 📥 Delivery Date · 🚛 Equipment
  - 2-level nesting: L1 = entity group, L2 = pipeline stage (both independently collapsible)
  - Drag ⠿ handle to reorder L1 groups within a column
- **Stat bar quick-filters** — click "exceptions" or "Claude working" in topbar to filter whole board; click "active" to clear
- **Right-click context menu** on column headers (sort, group by, filter, duplicate, remove)
- **Load detail side panel** — click any card to see full record
- **Theme picker** — Dark / Slate / Warm / Light
- **Column select mode** (✕ Cols) — multi-select columns for bulk removal
- **Assignees**: david, sarah, mike, jen, tom, claude

## Ideas David Mentioned (To Pick Up)
- _"I have more thoughts"_ — not yet specified, follow up next session

## Known Architecture Notes
- State object `S` holds all board state (cols, sorts, filters, expand states, quick filter, entity order)
- `colLoads(col)` dispatches entity vs. stage columns; both apply `S.quickFilter`
- `colHtml()` renders columns; entity columns use `gcHtml2Level()` for 2-level nesting
- `togGrp()` / `togGrp2()` toggle L1/L2 expand without re-render (CSS class toggle)
- Drag reorder stores custom order in `S.entityOrder[colId]`; cleared on view load
- `fmtGroupKey()` pretty-prints ISO dates as "May 16" in group headers
- Seeded RNG — changing USERS or CONFIGS will shift load distribution (that's fine)
