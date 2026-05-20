---
description: Redesign the Vue 3 application UI into a modern SaaS-style interface with a vertical navigation sidebar, consistent spacing, and a polished professional look.
---

Read `.claude/skills/saas-ui-redesign/SKILL.md` in full before writing any code.

## What you are doing

Transform this application's UI from its current top-nav layout into a modern SaaS-style interface:
- **Persistent vertical sidebar** (240px) containing the brand, all nav links, and user profile
- **Topbar** (60px) with the page title, filters, and utility icons
- **Content area** that scrolls independently from the sidebar
- **Consistent design tokens** (spacing, color, radius, shadow) applied across all views
- **Mobile support** via a hamburger-toggled overlay sidebar

Do not touch API calls, composables, routing, or backend code. This is presentation only.

## Execution order

Work through these steps in sequence. After each step, check the browser at http://localhost:3000 before moving on — do not batch all changes and verify at the end.

1. **Read the skill** — Open and read `.claude/skills/saas-ui-redesign/SKILL.md` completely.

2. **Audit current layout** — Read `client/src/App.vue` and all files in `client/src/views/` and `client/src/components/` to understand what currently exists before changing anything.

3. **Apply Step 1 (Global CSS)** — Add all CSS custom properties from the skill's Design System section to `App.vue`. Verify the design tokens are applied.

4. **Apply Step 2 (App.vue layout)** — Replace the top-nav structure with the `.app-shell` + `.sidebar` + `.content-area` layout from the skill. Use the vue-expert subagent for this step since it requires significant `.vue` file changes.

5. **Apply Step 3 (FilterBar)** — Relocate FilterBar into the topbar or a slim sub-bar. Verify all filters still work.

6. **Apply Step 4 (Views)** — For each view (`Dashboard`, `Inventory`, `Orders`, `Demand`, `Spending`, `Reports`, `Backlog`), apply the view-header pattern, kpi-grid/kpi-card, data-table, and badge styles from the skill. Use the vue-expert subagent for each `.vue` file you create or significantly modify.

7. **Apply Step 5 (Modals)** — Verify modal z-index, border-radius, and close button consistency across all modal components.

8. **Apply Step 6 (Polish)** — Work through the polish checklist in the skill: active states, mobile, scroll isolation, no horizontal overflow.

## Validation

After all steps are complete, verify:
- [ ] Sidebar is visible and sticky on all 7 pages
- [ ] Active nav item highlights when navigating
- [ ] Filters in the topbar/sub-bar trigger data reloads
- [ ] At 375px viewport width, sidebar hides; hamburger appears and opens overlay
- [ ] No horizontal scroll on any page
- [ ] All modals open, close, and display above the sidebar overlay

Report what was changed, any deviations from the skill, and anything left for manual review.
