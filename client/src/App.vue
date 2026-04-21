<template>
  <div class="shell">
    <Sidebar ref="sidebarRef">
      <template #footer>
        <ProfileMenu
          @show-profile-details="showProfileDetails = true"
          @show-tasks="showTasks = true"
        />
      </template>
    </Sidebar>

    <div class="shell__main">
      <!-- Top bar -->
      <header class="topbar">
        <!-- On mobile the sidebar renders a hamburger button; it's picked up
             here via the sidebar ref so it sits naturally in the topbar. -->
        <div class="topbar__left">
          <!-- Hamburger shown only on mobile; opens the sidebar drawer -->
          <button
            class="topbar__hamburger"
            type="button"
            aria-label="Toggle navigation"
            @click="openMobileSidebar"
          >
            <svg viewBox="0 0 20 20" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M3 6h14M3 10h14M3 14h14"/>
            </svg>
          </button>
          <h1 class="topbar__title">{{ currentTitle }}</h1>
        </div>

        <div class="topbar__right">
          <LanguageSwitcher />
          <ProfileMenu
            class="topbar-profile"
            @show-profile-details="showProfileDetails = true"
            @show-tasks="showTasks = true"
          />
        </div>
      </header>

      <!-- Filter bar lives below the topbar as a subnav strip -->
      <div class="subnav">
        <FilterBar />
      </div>

      <!-- Route content -->
      <main class="content">
        <router-view v-slot="{ Component }">
          <transition name="page-fade" mode="out-in">
            <component :is="Component" />
          </transition>
        </router-view>
      </main>
    </div>
  </div>

  <!-- Modals are teleported to body; keep them outside the layout grid -->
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
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import { api } from './api'
import { useAuth } from './composables/useAuth'
import { useI18n } from './composables/useI18n'
import Sidebar from './components/Sidebar.vue'
import FilterBar from './components/FilterBar.vue'
import ProfileMenu from './components/ProfileMenu.vue'
import ProfileDetailsModal from './components/ProfileDetailsModal.vue'
import TasksModal from './components/TasksModal.vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'

export default {
  name: 'App',
  components: {
    Sidebar,
    FilterBar,
    ProfileMenu,
    ProfileDetailsModal,
    TasksModal,
    LanguageSwitcher,
  },
  setup() {
    const route = useRoute()
    const { currentUser } = useAuth()
    const { t } = useI18n()

    const sidebarRef = ref(null)
    const showProfileDetails = ref(false)
    const showTasks = ref(false)
    const apiTasks = ref([])

    // Derive topbar title from the current route path.
    const PAGE_TITLES = {
      '/':           () => t('nav.overview'),
      '/inventory':  () => t('nav.inventory'),
      '/orders':     () => t('nav.orders'),
      '/demand':     () => t('nav.demandForecast'),
      '/restocking': () => 'Restocking',
      '/spending':   () => t('nav.finance'),
      '/reports':    () => 'Reports',
    }
    const currentTitle = computed(() => {
      const fn = PAGE_TITLES[route?.path]
      return fn ? fn() : ''
    })

    const tasks = computed(() => [
      ...currentUser.value.tasks,
      ...apiTasks.value,
    ])

    const loadTasks = async () => {
      try { apiTasks.value = await api.getTasks() }
      catch (err) { console.error('Failed to load tasks:', err) }
    }

    const addTask = async (taskData) => {
      try {
        const newTask = await api.createTask(taskData)
        apiTasks.value.unshift(newTask)
      } catch (err) { console.error('Failed to add task:', err) }
    }

    const deleteTask = async (taskId) => {
      try {
        const isMock = currentUser.value.tasks.some(t => t.id === taskId)
        if (isMock) {
          const idx = currentUser.value.tasks.findIndex(t => t.id === taskId)
          if (idx !== -1) currentUser.value.tasks.splice(idx, 1)
        } else {
          await api.deleteTask(taskId)
          apiTasks.value = apiTasks.value.filter(t => t.id !== taskId)
        }
      } catch (err) { console.error('Failed to delete task:', err) }
    }

    const toggleTask = async (taskId) => {
      try {
        const mockTask = currentUser.value.tasks.find(t => t.id === taskId)
        if (mockTask) {
          mockTask.status = mockTask.status === 'pending' ? 'completed' : 'pending'
        } else {
          const updated = await api.toggleTask(taskId)
          const idx = apiTasks.value.findIndex(t => t.id === taskId)
          if (idx !== -1) apiTasks.value[idx] = updated
        }
      } catch (err) { console.error('Failed to toggle task:', err) }
    }

    // Open the sidebar's mobile drawer from the topbar hamburger.
    const openMobileSidebar = () => {
      if (sidebarRef.value) sidebarRef.value.mobileOpen = true
    }

    onMounted(loadTasks)

    return {
      t,
      sidebarRef,
      currentTitle,
      showProfileDetails,
      showTasks,
      tasks,
      openMobileSidebar,
      addTask,
      deleteTask,
      toggleTask,
    }
  }
}
</script>

<style>
/* ─── Global reset + base ────────────────────────────────────────────────── */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: var(--font-body);
  background: var(--bg);
  color: var(--text);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  line-height: 1.5;
}

/* ─── Shell layout ───────────────────────────────────────────────────────── */
.shell {
  display: flex;
  min-height: 100vh;
}

.shell__main {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
}

/* ─── Top bar ────────────────────────────────────────────────────────────── */
.topbar {
  position: sticky;
  top: 0;
  z-index: var(--z-topbar);
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: var(--topbar-height);
  padding: 0 var(--space-5);
  background: var(--surface);
  border-bottom: 1px solid var(--border);
  gap: var(--space-4);
}

.topbar__left {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  min-width: 0;
}

.topbar__title {
  font-size: var(--text-lg);
  font-weight: 600;
  letter-spacing: var(--tracking-tight);
  color: var(--text);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.topbar__right {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  flex-shrink: 0;
}

.topbar__hamburger {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 34px;
  height: 34px;
  border: 1px solid var(--border);
  background: transparent;
  color: var(--text);
  border-radius: var(--radius-md);
  cursor: pointer;
  transition: background var(--dur-fast) var(--ease);
}
.topbar__hamburger:hover { background: var(--surface-hover); }

/* Hide the ProfileMenu that's inside the sidebar footer on desktop
   (it only shows in topbar on mobile where sidebar is hidden) */
.topbar-profile { display: none; }
@media (max-width: 768px) {
  .topbar-profile { display: flex; }
}

/* ─── Sub-nav (FilterBar) ────────────────────────────────────────────────── */
.subnav {
  background: var(--surface);
  border-bottom: 1px solid var(--border-subtle);
  padding: var(--space-2) var(--space-5);
}

/* ─── Main content ───────────────────────────────────────────────────────── */
.content {
  flex: 1;
  padding: var(--space-5);
  max-width: var(--content-max);
  width: 100%;
  margin: 0 auto;
}

/* ─── Route transition ───────────────────────────────────────────────────── */
.page-fade-enter-active,
.page-fade-leave-active {
  transition: opacity var(--dur-base) var(--ease), transform var(--dur-base) var(--ease);
}
.page-fade-enter-from { opacity: 0; transform: translateY(4px); }
.page-fade-leave-to   { opacity: 0; transform: translateY(-4px); }

/* ─── Shared component styles (used by all views) ────────────────────────── */
.page-header { margin-bottom: var(--space-5); }
.page-header h2 {
  font-size: 1.875rem;
  font-weight: 700;
  color: var(--text);
  letter-spacing: var(--tracking-tight);
  margin-bottom: 0.375rem;
}
.page-header p { color: var(--text-muted); font-size: 0.938rem; }

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: var(--space-4);
  margin-bottom: var(--space-5);
}

.stat-card {
  background: var(--surface);
  padding: var(--space-4);
  border-radius: var(--radius-lg);
  border: 1px solid var(--border);
  transition: border-color var(--dur-fast) var(--ease), box-shadow var(--dur-fast) var(--ease);
}
.stat-card:hover { border-color: var(--border-strong); box-shadow: var(--shadow-sm); }

.stat-label {
  color: var(--text-muted);
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: var(--space-2);
}
.stat-value {
  font-size: 2.25rem;
  font-weight: 700;
  color: var(--text);
  letter-spacing: var(--tracking-tight);
}
.stat-card.warning .stat-value { color: #ea580c; }
.stat-card.success .stat-value { color: var(--success); }
.stat-card.danger  .stat-value { color: var(--danger); }
.stat-card.info    .stat-value { color: var(--primary); }

.card {
  background: var(--surface);
  border-radius: var(--radius-lg);
  padding: var(--space-4);
  border: 1px solid var(--border);
  margin-bottom: var(--space-4);
  box-shadow: var(--shadow-xs);
}
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: var(--space-4);
  padding-bottom: var(--space-3);
  border-bottom: 1px solid var(--border-subtle);
}
.card-title {
  font-size: 1.125rem;
  font-weight: 700;
  color: var(--text);
  letter-spacing: var(--tracking-tight);
}

.table-container { overflow-x: auto; }

table { width: 100%; border-collapse: collapse; }

thead {
  background: var(--bg);
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
}
th {
  text-align: left;
  padding: var(--space-2) var(--space-3);
  font-weight: 600;
  color: var(--text-muted);
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}
td {
  padding: var(--space-2) var(--space-3);
  border-top: 1px solid var(--border-subtle);
  color: #334155;
  font-size: 0.875rem;
}
tbody tr { transition: background var(--dur-fast) var(--ease); }
tbody tr:hover { background: var(--surface-hover); }

.badge {
  display: inline-block;
  padding: 3px 10px;
  border-radius: var(--radius-md);
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}
.badge.success   { background: var(--success-soft);  color: #065f46; }
.badge.warning   { background: #fed7aa; color: #92400e; }
.badge.danger    { background: var(--danger-soft);   color: #991b1b; }
.badge.info      { background: var(--info-soft);     color: #1e40af; }
.badge.increasing{ background: var(--success-soft);  color: #065f46; }
.badge.decreasing{ background: var(--danger-soft);   color: #991b1b; }
.badge.stable    { background: #e0e7ff; color: #3730a3; }
.badge.high      { background: var(--danger-soft);   color: #991b1b; }
.badge.medium    { background: #fed7aa; color: #92400e; }
.badge.low       { background: var(--info-soft);     color: #1e40af; }

.loading {
  text-align: center;
  padding: 3rem;
  color: var(--text-muted);
  font-size: 0.938rem;
}
.error {
  background: var(--danger-soft);
  border: 1px solid #fecaca;
  color: #991b1b;
  padding: var(--space-4);
  border-radius: var(--radius-md);
  margin: var(--space-4) 0;
  font-size: 0.938rem;
}

/* ─── Mobile adjustments ─────────────────────────────────────────────────── */
@media (max-width: 768px) {
  .topbar  { padding: 0 var(--space-4); }
  .subnav  { padding: var(--space-2) var(--space-4); }
  .content { padding: var(--space-4); }
}
</style>
