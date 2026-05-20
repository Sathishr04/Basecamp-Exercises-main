---
name: saas-ui-redesign
description: Comprehensive guide for redesigning a Vue 3 application into a modern SaaS-style interface with a vertical navigation sidebar, consistent spacing, and a polished professional look. Use this skill when performing a full UI layout transformation.
---

# SaaS UI Redesign — Vue 3 Guide

This skill transforms a Vue 3 application from a horizontal top-nav layout into a modern SaaS-style interface with a persistent vertical sidebar, consistent spacing, and a clean professional aesthetic.

---

## Target Layout

```
┌──────────────────────────────────────────────────────────────┐
│ SIDEBAR (240px)  │ TOPBAR (full width of content area)       │
│ ─────────────── │ ──────────────────────────────────────── │
│  Brand / Logo    │  Page Title        [Filters] [Profile]   │
│                  │ ──────────────────────────────────────── │
│  ● Dashboard     │                                          │
│  ○ Inventory     │          Page Content                    │
│  ○ Orders        │          (router-view)                   │
│  ○ Demand        │                                          │
│  ○ Spending      │                                          │
│  ○ Reports       │                                          │
│  ○ Backlog       │                                          │
│                  │                                          │
│  ─────────────  │                                          │
│  [User Avatar]   │                                          │
│  Name / Role     │                                          │
└──────────────────────────────────────────────────────────────┘
```

On mobile (<768px), the sidebar collapses to a hamburger-toggled overlay.

---

## Design System

### Color Tokens

Define these as CSS custom properties on `:root` in `App.vue`:

```css
:root {
  /* Sidebar */
  --sidebar-bg: #0f172a;
  --sidebar-width: 240px;
  --sidebar-text: #94a3b8;
  --sidebar-text-active: #f1f5f9;
  --sidebar-item-hover: rgba(255, 255, 255, 0.06);
  --sidebar-item-active: rgba(59, 130, 246, 0.15);
  --sidebar-accent: #3b82f6;
  --sidebar-border: rgba(255, 255, 255, 0.08);

  /* Content area */
  --content-bg: #f8fafc;
  --topbar-bg: #ffffff;
  --topbar-border: #e2e8f0;
  --topbar-height: 60px;

  /* Surfaces */
  --surface: #ffffff;
  --surface-hover: #f1f5f9;
  --border: #e2e8f0;

  /* Typography */
  --text-primary: #0f172a;
  --text-secondary: #64748b;
  --text-muted: #94a3b8;

  /* Accent */
  --accent: #3b82f6;
  --accent-hover: #2563eb;

  /* Status */
  --status-green: #22c55e;
  --status-yellow: #f59e0b;
  --status-red: #ef4444;
  --status-blue: #3b82f6;

  /* Spacing scale (8px base) */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-10: 40px;

  /* Radius */
  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 12px;

  /* Shadow */
  --shadow-sm: 0 1px 2px rgba(0,0,0,0.05);
  --shadow-md: 0 4px 6px -1px rgba(0,0,0,0.07), 0 2px 4px -1px rgba(0,0,0,0.04);
}
```

### Typography

```css
body {
  font-family: -apple-system, BlinkMacSystemFont, 'Inter', 'Segoe UI', sans-serif;
  font-size: 14px;
  line-height: 1.5;
  color: var(--text-primary);
  background: var(--content-bg);
  -webkit-font-smoothing: antialiased;
}
```

### Card Pattern

All data surfaces use this base card style:

```css
.card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  box-shadow: var(--shadow-sm);
}
```

---

## App.vue Root Layout

Replace the existing `<template>` with a two-column layout. The sidebar is a fixed-width column; the content area fills the rest with its own internal topbar.

```vue
<template>
  <div class="app-shell">
    <!-- Sidebar -->
    <aside class="sidebar" :class="{ 'sidebar-open': sidebarOpen }">
      <div class="sidebar-brand">
        <span class="brand-icon">◆</span>
        <span class="brand-name">FactoryIQ</span>
      </div>

      <nav class="sidebar-nav">
        <router-link
          v-for="item in navItems"
          :key="item.to"
          :to="item.to"
          class="nav-item"
          active-class="nav-item-active"
          @click="sidebarOpen = false"
        >
          <span class="nav-icon">{{ item.icon }}</span>
          <span class="nav-label">{{ item.label }}</span>
        </router-link>
      </nav>

      <div class="sidebar-footer">
        <button class="user-row" @click="showProfileDetails = true">
          <div class="avatar">{{ getInitials() }}</div>
          <div class="user-info">
            <div class="user-name">{{ currentUser.name }}</div>
            <div class="user-role">{{ currentUser.jobTitle }}</div>
          </div>
        </button>
      </div>
    </aside>

    <!-- Mobile overlay -->
    <div
      v-if="sidebarOpen"
      class="sidebar-overlay"
      @click="sidebarOpen = false"
    />

    <!-- Main content -->
    <div class="content-area">
      <!-- Topbar -->
      <header class="topbar">
        <div class="topbar-left">
          <button class="hamburger" @click="sidebarOpen = !sidebarOpen">
            <span></span><span></span><span></span>
          </button>
          <h1 class="page-title">{{ currentPageTitle }}</h1>
        </div>
        <div class="topbar-right">
          <FilterBar />
          <LanguageSwitcher />
          <button class="icon-btn" @click="showTasks = true" title="Tasks">
            ☰
          </button>
          <ProfileMenu @show-profile="showProfileDetails = true" />
        </div>
      </header>

      <!-- Page content -->
      <main class="page-content">
        <router-view />
      </main>
    </div>

    <!-- Modals -->
    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />
    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>
```

### App.vue Script Additions

Add to the `setup()` function in `App.vue`:

```javascript
import { ref, computed } from 'vue'
import { useRoute } from 'vue-router'
import { useAuth } from '@/composables/useAuth'

const route = useRoute()
const { currentUser, getInitials } = useAuth()

const sidebarOpen = ref(false)

const navItems = [
  { to: '/',          label: 'Dashboard', icon: '◈' },
  { to: '/inventory', label: 'Inventory', icon: '◫' },
  { to: '/orders',    label: 'Orders',    icon: '◱' },
  { to: '/demand',    label: 'Demand',    icon: '◭' },
  { to: '/spending',  label: 'Spending',  icon: '◎' },
  { to: '/reports',   label: 'Reports',   icon: '◰' },
  { to: '/backlog',   label: 'Backlog',   icon: '◳' },
]

// Maps route path to human-readable page title for the topbar
const pageTitles = {
  '/':          'Dashboard',
  '/inventory': 'Inventory',
  '/orders':    'Orders',
  '/demand':    'Demand Forecast',
  '/spending':  'Spending',
  '/reports':   'Reports',
  '/backlog':   'Backlog',
}

const currentPageTitle = computed(() => pageTitles[route.path] ?? '')
```

### App.vue Styles

Replace or extend the existing `<style>` block. Use scoped only for component-specific overrides; put layout rules in the global (non-scoped) block.

```css
/* ── Shell ── */
.app-shell {
  display: flex;
  min-height: 100vh;
  background: var(--content-bg);
}

/* ── Sidebar ── */
.sidebar {
  width: var(--sidebar-width);
  min-height: 100vh;
  background: var(--sidebar-bg);
  display: flex;
  flex-direction: column;
  flex-shrink: 0;
  position: sticky;
  top: 0;
  height: 100vh;
  overflow-y: auto;
  z-index: 100;
  border-right: 1px solid var(--sidebar-border);
}

.sidebar-brand {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-5) var(--space-5);
  border-bottom: 1px solid var(--sidebar-border);
  min-height: var(--topbar-height);
}

.brand-icon { color: var(--sidebar-accent); font-size: 18px; }
.brand-name { color: var(--sidebar-text-active); font-size: 15px; font-weight: 700; letter-spacing: -0.01em; }

/* ── Nav items ── */
.sidebar-nav {
  flex: 1;
  padding: var(--space-4) var(--space-3);
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: 9px var(--space-3);
  border-radius: var(--radius-md);
  color: var(--sidebar-text);
  text-decoration: none;
  font-size: 13.5px;
  font-weight: 500;
  transition: background 0.15s, color 0.15s;
}

.nav-item:hover {
  background: var(--sidebar-item-hover);
  color: var(--sidebar-text-active);
}

.nav-item-active {
  background: var(--sidebar-item-active);
  color: var(--sidebar-text-active);
  position: relative;
}

/* Active left accent bar */
.nav-item-active::before {
  content: '';
  position: absolute;
  left: 0;
  top: 20%;
  height: 60%;
  width: 3px;
  background: var(--sidebar-accent);
  border-radius: 0 2px 2px 0;
}

.nav-icon { font-size: 15px; width: 20px; text-align: center; flex-shrink: 0; }
.nav-label { flex: 1; }

/* ── Sidebar footer ── */
.sidebar-footer {
  padding: var(--space-4) var(--space-3);
  border-top: 1px solid var(--sidebar-border);
}

.user-row {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  width: 100%;
  padding: var(--space-2) var(--space-2);
  border-radius: var(--radius-md);
  border: none;
  background: transparent;
  cursor: pointer;
  text-align: left;
  transition: background 0.15s;
}

.user-row:hover { background: var(--sidebar-item-hover); }

.avatar {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background: var(--sidebar-accent);
  color: #fff;
  font-size: 12px;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.user-name { font-size: 13px; font-weight: 600; color: var(--sidebar-text-active); }
.user-role { font-size: 11px; color: var(--sidebar-text); margin-top: 1px; }

/* ── Content area ── */
.content-area {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
}

/* ── Topbar ── */
.topbar {
  height: var(--topbar-height);
  background: var(--topbar-bg);
  border-bottom: 1px solid var(--topbar-border);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 var(--space-6);
  gap: var(--space-4);
  position: sticky;
  top: 0;
  z-index: 50;
  box-shadow: var(--shadow-sm);
}

.topbar-left { display: flex; align-items: center; gap: var(--space-3); }
.topbar-right { display: flex; align-items: center; gap: var(--space-3); }

.page-title {
  font-size: 16px;
  font-weight: 700;
  color: var(--text-primary);
  letter-spacing: -0.01em;
}

/* ── Page content ── */
.page-content {
  flex: 1;
  padding: var(--space-6);
  overflow-y: auto;
}

/* ── Hamburger (mobile) ── */
.hamburger {
  display: none;
  flex-direction: column;
  gap: 4px;
  padding: var(--space-2);
  background: none;
  border: none;
  cursor: pointer;
  border-radius: var(--radius-sm);
}
.hamburger span {
  display: block;
  width: 18px;
  height: 2px;
  background: var(--text-secondary);
  border-radius: 1px;
}

/* ── Mobile: sidebar becomes overlay ── */
@media (max-width: 768px) {
  .sidebar {
    position: fixed;
    left: 0; top: 0;
    transform: translateX(-100%);
    transition: transform 0.25s ease;
    box-shadow: 4px 0 20px rgba(0,0,0,0.15);
  }
  .sidebar.sidebar-open { transform: translateX(0); }
  .sidebar-overlay {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.4);
    z-index: 99;
  }
  .hamburger { display: flex; }
}

/* ── Utility: icon button ── */
.icon-btn {
  padding: var(--space-2);
  background: none;
  border: none;
  cursor: pointer;
  color: var(--text-secondary);
  border-radius: var(--radius-sm);
  font-size: 16px;
  transition: background 0.15s;
}
.icon-btn:hover { background: var(--surface-hover); }
```

---

## FilterBar Placement

Move `FilterBar` from a full-width band under the header into the topbar's right section. Because the topbar has less vertical space, use a compact variant:

- Reduce padding on filter dropdowns
- Keep labels visible only on wider screens (`@media (min-width: 900px)`)
- Stack into a `<details>` dropdown on mobile if more than 2 filters

If the existing FilterBar cannot be made compact, place it directly below the topbar as a slim sub-bar:

```css
.filter-subbar {
  background: var(--surface);
  border-bottom: 1px solid var(--border);
  padding: var(--space-2) var(--space-6);
  display: flex;
  align-items: center;
  gap: var(--space-3);
  flex-wrap: wrap;
}
```

---

## View-Level Consistency Rules

Apply these rules to every view file:

### Page Header Block

Every view should start with a consistent header block:

```vue
<div class="view-header">
  <div>
    <h2 class="view-title">Inventory</h2>
    <p class="view-subtitle">50 items across 3 warehouses</p>
  </div>
  <div class="view-actions">
    <!-- Buttons, search input, etc. -->
  </div>
</div>
```

```css
.view-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  margin-bottom: var(--space-6);
  gap: var(--space-4);
  flex-wrap: wrap;
}
.view-title    { font-size: 20px; font-weight: 700; color: var(--text-primary); letter-spacing: -0.02em; }
.view-subtitle { font-size: 13px; color: var(--text-muted); margin-top: 2px; }
.view-actions  { display: flex; align-items: center; gap: var(--space-3); }
```

### Metric / KPI Cards

```css
.kpi-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: var(--space-4);
  margin-bottom: var(--space-6);
}

.kpi-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: var(--space-5);
  box-shadow: var(--shadow-sm);
}

.kpi-label  { font-size: 12px; font-weight: 600; color: var(--text-muted); text-transform: uppercase; letter-spacing: 0.06em; }
.kpi-value  { font-size: 26px; font-weight: 700; color: var(--text-primary); margin-top: var(--space-1); letter-spacing: -0.03em; }
.kpi-change { font-size: 12px; margin-top: var(--space-1); }
.kpi-change.up   { color: var(--status-green); }
.kpi-change.down { color: var(--status-red); }
```

### Data Tables

```css
.data-table-wrap {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  overflow: hidden;
  box-shadow: var(--shadow-sm);
}

.data-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 13.5px;
}

.data-table thead th {
  padding: 11px var(--space-4);
  text-align: left;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--text-muted);
  background: var(--surface);
  border-bottom: 1px solid var(--border);
  white-space: nowrap;
}

.data-table tbody tr {
  border-bottom: 1px solid var(--border);
  transition: background 0.1s;
  cursor: pointer;
}
.data-table tbody tr:last-child { border-bottom: none; }
.data-table tbody tr:hover { background: var(--surface-hover); }
.data-table td { padding: 12px var(--space-4); color: var(--text-primary); vertical-align: middle; }
```

### Status Badges

```css
.badge {
  display: inline-flex;
  align-items: center;
  padding: 2px 8px;
  border-radius: 100px;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.02em;
}
.badge-green  { background: #dcfce7; color: #15803d; }
.badge-yellow { background: #fef9c3; color: #854d0e; }
.badge-red    { background: #fee2e2; color: #b91c1c; }
.badge-blue   { background: #dbeafe; color: #1d4ed8; }
.badge-gray   { background: #f1f5f9; color: var(--text-secondary); }
```

---

## Migration Checklist

Work through these steps in order. Verify the browser after each step before moving to the next.

### Step 1 — Global CSS
- [ ] Add all CSS custom properties (design tokens) to `App.vue` `:root`
- [ ] Set `body` font, background, and antialiasing
- [ ] Remove old global styles that conflict (old nav bar colors, old layout rules)

### Step 2 — App.vue Layout
- [ ] Replace top-nav `<header>` with `.app-shell` flex layout
- [ ] Build `.sidebar` with brand, nav links, and user footer
- [ ] Build `.content-area` with `.topbar` and `.page-content`
- [ ] Add `sidebarOpen` ref and mobile overlay
- [ ] Add `navItems` array and `currentPageTitle` computed
- [ ] Verify router-link active states work

### Step 3 — FilterBar Relocation
- [ ] Move `<FilterBar>` into the topbar (or sub-bar below it)
- [ ] Update FilterBar.vue styles for compact height
- [ ] Verify all filters still trigger API calls

### Step 4 — Views
For each view, apply in this order:
- [ ] Add `.view-header` with title + subtitle + actions
- [ ] Wrap KPI/stat cards in `.kpi-grid` using `.kpi-card`
- [ ] Wrap tables in `.data-table-wrap` using `.data-table`
- [ ] Replace status text with `.badge` classes
- [ ] Remove any hardcoded margins/paddings that conflict with `var(--space-*)` scale

### Step 5 — Modals
- [ ] Ensure modal overlays use `position: fixed; inset: 0`
- [ ] Modal containers use `border-radius: var(--radius-lg)` and `box-shadow: var(--shadow-md)`
- [ ] Close buttons are top-right, consistent across all modals

### Step 6 — Polish
- [ ] Verify sidebar active state highlights correct page on every route
- [ ] Test mobile: hamburger opens overlay sidebar, clicking nav item closes it
- [ ] Check that `page-content` scrolls independently from the sidebar
- [ ] Confirm no horizontal overflow on any view

---

## What NOT to Change

- Do not modify `api.js`, composables, or any backend files
- Do not change route paths or component names
- Do not alter data fetching logic — only presentation
- Do not introduce new dependencies for styling (no Tailwind, no UI library)

---

## Common Pitfalls

| Problem | Cause | Fix |
|---------|-------|-----|
| Sidebar scrolls with page | `position: sticky` not on sidebar | Use `position: sticky; top: 0; height: 100vh; overflow-y: auto` |
| Content area hidden behind sidebar | Missing `flex: 1; min-width: 0` on content area | Add both — `min-width: 0` prevents flex overflow |
| Active nav item wrong on nested routes | `exact` not set on router-link | Use `exact-active-class` for index route (`/`) only |
| FilterBar triggers visible layout shift | FilterBar has fixed height | Set consistent `height: var(--topbar-height)` on topbar |
| Modals behind sidebar | Sidebar z-index too high | Sidebar: z-index 100, modal overlay: z-index 200, modal: z-index 201 |
| Mobile: page scrolls behind overlay | Body not locked when overlay open | Add `overflow: hidden` to body when `sidebarOpen` is true |
