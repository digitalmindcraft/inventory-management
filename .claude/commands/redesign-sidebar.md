---
description: Redesign a Vue 3 app's UI into a modern SaaS-style interface with a fixed dark vertical navigation sidebar replacing the top nav bar
---

Redesign this Vue 3 application's UI into a modern SaaS-style interface with a fixed dark left sidebar navigation. Follow every step in order.

---

## Step 1 — Discover the App Structure

Read these files before making any changes:

1. `src/main.js` (or `src/router/index.js`) — extract every route: its `path` and the component it maps to
2. `src/App.vue` (full file) — extract:
   - Every `<router-link>` with its `to` prop and visible label text (or translation key)
   - Every component imported and used in the template (FilterBar, ProfileMenu, modals, etc.)
   - The existing brand/logo text (look for `.logo`, `.brand`, or translation keys like `nav.companyName`)
   - Whether a `<FilterBar />` or similar filter component is rendered
   - Any `useAuth()`, `useI18n()`, or other composables used in `setup()`

Write a brief summary of what you found before proceeding.

---

## Step 2 — Plan the New Layout

Based on what you discovered, confirm:

- **Nav items**: list each path + label in order (these become sidebar links)
- **Preserved components**: list every component that must stay (modals, FilterBar, ProfileMenu, LanguageSwitcher, etc.)
- **Brand info**: the logo/company name and subtitle (if any)
- **FilterBar presence**: yes or no

Target layout:
```
┌──────────────┬────────────────────────────────────────┐
│              │  [FilterBar — sticky, if present]      │
│  Brand logo  ├────────────────────────────────────────│
│              │                                        │
│  Nav Item 1  │   <router-view />                      │
│  Nav Item 2  │   (max-width 1400px, padding 2rem)     │
│  Nav Item 3  │                                        │
│   ...        │                                        │
│              │                                        │
│  [User/Lang] │                                        │
└──────────────┴────────────────────────────────────────┘
   240px fixed    flex: 1, background: #f8fafc
```

---

## Step 3 — Implement the Redesign

**IMPORTANT**: If a `vue-expert` agent is listed in CLAUDE.md's subagent section, delegate ALL `.vue` file edits to it. Pass the full instructions below as context. Otherwise, implement directly.

Rewrite `src/App.vue` with the following changes:

### Template changes

Replace the entire template with this structure (adapting component names and nav items from what you discovered):

```html
<template>
  <div class="app-layout">

    <!-- ── Sidebar ── -->
    <aside class="sidebar">
      <!-- Logo / Brand -->
      <div class="sidebar-logo">
        <div class="brand-name">{{ t('nav.companyName') }}</div>
        <div class="brand-sub">{{ t('nav.subtitle') }}</div>
      </div>

      <!-- Navigation -->
      <nav class="sidebar-nav">
        <!-- Render one router-link per route discovered in Step 1 -->
        <!-- Example: -->
        <!-- <router-link to="/" :class="{ active: $route.path === '/' }">Overview</router-link> -->
        <!-- ... all nav links here ... -->
      </nav>

      <!-- Footer: Language switcher + Profile menu -->
      <div class="sidebar-footer">
        <!-- Preserve LanguageSwitcher and ProfileMenu if they exist -->
      </div>
    </aside>

    <!-- ── Main area ── -->
    <div class="main-area">
      <!-- FilterBar: sticky at top of main area (if it existed before) -->
      <div v-if="filterBarExists" class="filters-sticky">
        <FilterBar />
      </div>

      <!-- Page content -->
      <div class="page-content">
        <router-view />
      </div>
    </div>

    <!-- Preserve ALL modals/teleports exactly as they were -->
  </div>
</template>
```

### Script changes

Keep the entire existing `setup()` function **exactly as-is** — do not remove any composable calls, watchers, computed properties, or methods. Only change the template.

### Style changes

**Remove** all of these CSS blocks entirely:
- `.top-nav` and all its children
- `.nav-container`
- `.nav-tabs` and all its children
- `.logo`, `.subtitle` (old top-nav versions)
- `.main-content` (replaced by `.page-content`)
- `.app { flex-direction: column }` — change to `flex-direction: row`

**Add** these new CSS rules (non-scoped, in the `<style>` block):

```css
/* ── Root layout ── */
.app-layout {
  display: flex;
  min-height: 100vh;
}

/* ── Sidebar ── */
.sidebar {
  width: 240px;
  flex-shrink: 0;
  background: #0f172a;
  border-right: 1px solid #1e293b;
  display: flex;
  flex-direction: column;
  position: sticky;
  top: 0;
  height: 100vh;
  overflow-y: auto;
}

/* Sidebar brand */
.sidebar-logo {
  padding: 20px 16px 16px;
  border-bottom: 1px solid #1e293b;
}
.sidebar-logo .brand-name {
  font-size: 1rem;
  font-weight: 700;
  color: #f8fafc;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.sidebar-logo .brand-sub {
  font-size: 0.688rem;
  color: #475569;
  margin-top: 3px;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

/* Sidebar nav links */
.sidebar-nav {
  flex: 1;
  padding: 12px 8px;
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.sidebar-nav a {
  display: flex;
  align-items: center;
  padding: 8px 12px;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 500;
  color: #94a3b8;
  text-decoration: none;
  transition: background 0.15s, color 0.15s;
  border-left: 3px solid transparent;
  white-space: nowrap;
}
.sidebar-nav a:hover {
  background: #1e293b;
  color: #e2e8f0;
}
.sidebar-nav a.active {
  background: rgba(59, 130, 246, 0.12);
  color: #60a5fa;
  border-left-color: #3b82f6;
  font-weight: 600;
}

/* Sidebar footer (user/language controls) */
.sidebar-footer {
  padding: 12px 8px;
  border-top: 1px solid #1e293b;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

/* ── Main content area ── */
.main-area {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-width: 0;
  background: #f8fafc;
}

/* FilterBar — sticky at top of main area */
.filters-sticky {
  position: sticky;
  top: 0;
  z-index: 50;
  background: #ffffff;
  border-bottom: 1px solid #e2e8f0;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.04);
}

/* Page content wrapper */
.page-content {
  flex: 1;
  padding: 2rem;
  max-width: 1400px;
  width: 100%;
}
```

---

## Step 4 — ProfileMenu and LanguageSwitcher in Sidebar Footer

If `ProfileMenu` was in the old top nav, move it to `.sidebar-footer`. It will render vertically instead of horizontally — this is fine, as most ProfileMenu components render correctly in a flex column context.

If `LanguageSwitcher` was in the old top nav, also move it to `.sidebar-footer` above the ProfileMenu.

---

## Step 5 — Verify

After making changes, confirm:

1. Every route from Step 1 has a corresponding `<router-link>` in the sidebar
2. No imported component was removed from the template
3. All modal `<Teleport>` blocks are still present
4. The `setup()` return object still exposes everything the template needs
5. The `filters-sticky` wrapper is only rendered if a FilterBar component exists

Report any issues found.
