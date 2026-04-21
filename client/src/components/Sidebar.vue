<template>
  <aside
    class="sidebar"
    :class="{ 'sidebar--collapsed': collapsed, 'sidebar--mobile-open': mobileOpen }"
    :aria-expanded="!collapsed"
  >
    <!-- Brand row -->
    <div class="sidebar__brand">
      <div class="sidebar__logo" aria-hidden="true">
        <!-- Factory / warehouse icon for inventory management -->
        <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M3 21V9l9-6 9 6v12"/>
          <path d="M9 21v-6h6v6"/>
        </svg>
      </div>
      <span v-if="!collapsed" class="sidebar__brand-text">{{ t('nav.companyName') }}</span>
      <button
        class="sidebar__collapse-btn"
        type="button"
        :aria-label="collapsed ? 'Expand sidebar' : 'Collapse sidebar'"
        @click="toggleCollapsed"
      >
        <svg viewBox="0 0 20 20" width="14" height="14" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
          <path v-if="collapsed" d="M7 5l5 5-5 5"/>
          <path v-else d="M13 5l-5 5 5 5"/>
        </svg>
      </button>
    </div>

    <!-- Primary nav -->
    <nav class="sidebar__nav" aria-label="Primary navigation">
      <router-link
        v-for="item in navItems"
        :key="item.to"
        :to="item.to"
        class="sidebar__item"
        active-class="sidebar__item--active"
        exact-active-class="sidebar__item--active"
        :title="collapsed ? item.label : undefined"
      >
        <span class="sidebar__icon" aria-hidden="true">
          <NavIcon :name="item.icon" />
        </span>
        <span v-if="!collapsed" class="sidebar__label">{{ item.label }}</span>
      </router-link>
    </nav>

    <!-- Footer slot — ProfileMenu / user card goes here -->
    <div class="sidebar__footer">
      <slot name="footer" />
    </div>
  </aside>

  <!-- Scrim to close mobile drawer on outside-click -->
  <div
    v-if="mobileOpen"
    class="sidebar__scrim"
    role="presentation"
    @click="mobileOpen = false"
  />
</template>

<script>
import { ref, h, computed, onMounted, watch } from 'vue'
import { useI18n } from '../composables/useI18n'

// ─── Inline SVG icon map ────────────────────────────────────────────────────
// Using a single <path> per icon keeps the bundle tiny. Extend here rather
// than adding an icon-library dependency.
const ICONS = {
  home:       'M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V9z M9 22V12h6v10',
  box:        'M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z',
  receipt:    'M9 5H7a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V7a2 2 0 0 0-2-2h-2M9 5a2 2 0 0 0 2 2h2a2 2 0 0 0 2-2M9 5a2 2 0 0 1 2-2h2a2 2 0 0 1 2 2m-6 9l2 2 4-4',
  chart:      'M18 20V10M12 20V4M6 20v-6',
  refresh:    'M23 4v6h-6 M1 20v-6h6 M3.51 9a9 9 0 0 1 14.85-3.36L23 10M1 14l4.64 4.36A9 9 0 0 0 20.49 15',
  cash:       'M2 17l10-10 5 5L22 7 M2 12l5-5',
  file:       'M13 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V9z M13 2v7h7',
}

// Render helper: converts an icon key into a 20×20 SVG element.
const NavIcon = {
  name: 'NavIcon',
  props: { name: { type: String, required: true } },
  setup(props) {
    return () => h('svg', {
      viewBox: '0 0 24 24',
      width: 18,
      height: 18,
      fill: 'none',
      stroke: 'currentColor',
      'stroke-width': 2,
      'stroke-linecap': 'round',
      'stroke-linejoin': 'round',
    }, [h('path', { d: ICONS[props.name] ?? ICONS.box })])
  }
}

const STORAGE_KEY = 'inv-mgmt-sidebar-collapsed'

export default {
  name: 'Sidebar',
  components: { NavIcon },
  setup() {
    const { t } = useI18n()
    const collapsed = ref(false)
    const mobileOpen = ref(false)

    // Rehydrate collapse state from localStorage so it persists across reloads.
    onMounted(() => {
      const saved = localStorage.getItem(STORAGE_KEY)
      if (saved != null) collapsed.value = saved === '1'
    })

    watch(collapsed, val => localStorage.setItem(STORAGE_KEY, val ? '1' : '0'))

    const toggleCollapsed = () => { collapsed.value = !collapsed.value }

    // Nav items reference real routes; labels go through i18n so they honour
    // the existing Japanese locale switch.
    const navItems = computed(() => [
      { to: '/',           label: t('nav.overview'),       icon: 'home'    },
      { to: '/inventory',  label: t('nav.inventory'),      icon: 'box'     },
      { to: '/orders',     label: t('nav.orders'),         icon: 'receipt' },
      { to: '/demand',     label: t('nav.demandForecast'), icon: 'chart'   },
      { to: '/restocking', label: 'Restocking',            icon: 'refresh' },
      { to: '/spending',   label: t('nav.finance'),        icon: 'cash'    },
      { to: '/reports',    label: 'Reports',               icon: 'file'    },
    ])

    return { t, collapsed, mobileOpen, navItems, toggleCollapsed }
  }
}
</script>

<style scoped>
/* ─── Shell ─────────────────────────────────────────────────────────────── */
.sidebar {
  position: sticky;
  top: 0;
  height: 100vh;
  width: var(--sidebar-width);
  background: var(--surface);
  border-right: 1px solid var(--border);
  display: flex;
  flex-direction: column;
  flex-shrink: 0;
  z-index: var(--z-sidebar);
  transition: width var(--dur-base) var(--ease);
  overflow: hidden;
}

.sidebar--collapsed { width: var(--sidebar-width-collapsed); }

/* ─── Brand row ─────────────────────────────────────────────────────────── */
.sidebar__brand {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  height: var(--topbar-height);
  padding: 0 var(--space-4);
  border-bottom: 1px solid var(--border-subtle);
  flex-shrink: 0;
}

.sidebar__logo {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 30px;
  height: 30px;
  border-radius: var(--radius-md);
  background: var(--primary-soft);
  color: var(--primary);
  flex-shrink: 0;
}

.sidebar__brand-text {
  flex: 1;
  font-weight: 700;
  font-size: var(--text-sm);
  letter-spacing: var(--tracking-tight);
  color: var(--text);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* The collapse toggle — always-visible small chevron button */
.sidebar__collapse-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 24px;
  height: 24px;
  border: none;
  background: transparent;
  color: var(--text-dim);
  border-radius: var(--radius-sm);
  cursor: pointer;
  flex-shrink: 0;
  transition: background var(--dur-fast) var(--ease), color var(--dur-fast) var(--ease);
}
.sidebar__collapse-btn:hover { background: var(--surface-hover); color: var(--text); }

/* When collapsed: center the logo, float the toggle to the right edge */
.sidebar--collapsed .sidebar__brand {
  justify-content: center;
  padding: 0;
  position: relative;
}
.sidebar--collapsed .sidebar__collapse-btn {
  position: absolute;
  right: -12px;
  background: var(--surface);
  border: 1px solid var(--border);
  box-shadow: var(--shadow-xs);
  border-radius: var(--radius-pill);
  z-index: 1;
}

/* ─── Nav ────────────────────────────────────────────────────────────────── */
.sidebar__nav {
  flex: 1;
  padding: var(--space-3);
  display: flex;
  flex-direction: column;
  gap: 2px;
  overflow-y: auto;
}

.sidebar__item {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  height: 38px;
  padding: 0 var(--space-3);
  border-radius: var(--radius-md);
  color: var(--text-muted);
  text-decoration: none;
  font-size: var(--text-sm);
  font-weight: 500;
  position: relative;
  transition: background var(--dur-fast) var(--ease), color var(--dur-fast) var(--ease);
}

.sidebar__item:hover {
  background: var(--surface-hover);
  color: var(--text);
}

.sidebar__item--active {
  background: var(--primary-soft);
  color: var(--primary-soft-text);
  font-weight: 600;
}

/* Blue pill on the left edge of the active item */
.sidebar__item--active::before {
  content: '';
  position: absolute;
  left: calc(-1 * var(--space-3));
  top: 50%;
  transform: translateY(-50%);
  width: 3px;
  height: 18px;
  background: var(--primary);
  border-radius: 0 2px 2px 0;
}

.sidebar__icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  width: 18px;
  height: 18px;
}

.sidebar__label {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* Collapsed state: centre icons, hide labels, hide active pip */
.sidebar--collapsed .sidebar__item {
  justify-content: center;
  padding: 0;
}
.sidebar--collapsed .sidebar__item--active::before { display: none; }

/* ─── Footer ─────────────────────────────────────────────────────────────── */
.sidebar__footer {
  padding: var(--space-2) var(--space-3);
  border-top: 1px solid var(--border-subtle);
  flex-shrink: 0;
}

.sidebar__scrim {
  display: none;
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.35);
  z-index: calc(var(--z-sidebar) - 1);
  backdrop-filter: blur(2px);
}

/* ─── Responsive ─────────────────────────────────────────────────────────── */

/* Tablet (1025–1280px): sidebar auto-collapses to icon-only mode */
@media (max-width: 1280px) and (min-width: 769px) {
  .sidebar {
    width: var(--sidebar-width-collapsed);
  }
  .sidebar__label,
  .sidebar__brand-text { display: none; }
  .sidebar__item { justify-content: center; padding: 0; }
  .sidebar__item--active::before { display: none; }
  .sidebar__collapse-btn { display: none; }
  .sidebar__brand { justify-content: center; padding: 0; }
}

/* Mobile (≤768px): sidebar becomes a slide-in drawer */
@media (max-width: 768px) {
  .sidebar {
    position: fixed;
    top: 0; left: 0;
    width: var(--sidebar-width);
    transform: translateX(-100%);
    transition: transform var(--dur-base) var(--ease);
    box-shadow: var(--shadow-lg);
  }
  /* Restore labels in mobile drawer */
  .sidebar__label,
  .sidebar__brand-text { display: block; }
  .sidebar__item { justify-content: flex-start; padding: 0 var(--space-3); }

  .sidebar--mobile-open {
    transform: translateX(0);
  }
  .sidebar--mobile-open ~ .sidebar__scrim { display: block; }

  .sidebar__collapse-btn { display: none; }
}
</style>
