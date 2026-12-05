<script setup>
import { computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useAppStore } from '@/stores/appStore'

const route  = useRoute()
const router = useRouter()
const store  = useAppStore()

const t = computed(() => store.isVi
  ? { home: 'Trang chủ', work: 'Dự án', about: 'Về tôi', contact: 'Liên hệ' }
  : { home: 'Home',      work: 'Work',   about: 'About',  contact: 'Contact' },
)

const links = computed(() => [
  { path: '/',         label: t.value.home,    icon: 'home'    },
  { path: '/projects', label: t.value.work,    icon: 'work'    },
  { path: '/about',    label: t.value.about,   icon: 'about'   },
  { path: '/contact',  label: t.value.contact, icon: 'contact' },
])

function navigate(path) { router.push(path) }
function isActive(path) {
  if (path === '/') return route.path === '/'
  return route.path.startsWith(path)
}
</script>

<template>
  <nav class="side-nav" aria-label="Site navigation">
    <!-- Logo dot -->
    <div class="side-nav__logo" aria-label="Tyson HieuZ unit">
      <span class="side-nav__logo-dot" />
      <span class="side-nav__logo-type">HZ<span>/01</span></span>
    </div>

    <!-- Links -->
    <ul class="side-nav__links">
      <li v-for="link in links" :key="link.path">
        <button
          class="side-nav__item"
          :class="{ 'side-nav__item--active': isActive(link.path) }"
          :aria-label="link.label"
          :aria-current="isActive(link.path) ? 'page' : undefined"
          type="button"
          @click="navigate(link.path)"
        >
          <!-- Icon -->
          <span class="side-nav__icon" aria-hidden="true">
            <!-- Home -->
            <svg v-if="link.icon === 'home'" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <path d="M3 9.5L12 3l9 6.5V20a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V9.5z"/>
              <path d="M9 21V12h6v9"/>
            </svg>
            <!-- Work -->
            <svg v-else-if="link.icon === 'work'" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <rect x="2" y="7" width="20" height="14" rx="2"/>
              <path d="M16 7V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v2"/>
            </svg>
            <!-- About -->
            <svg v-else-if="link.icon === 'about'" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <circle cx="12" cy="8" r="4"/>
              <path d="M4 20c0-4 3.6-7 8-7s8 3 8 7"/>
            </svg>
            <!-- Contact -->
            <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>
            </svg>          </span>

          <!-- Tooltip label -->
          <span class="side-nav__tooltip">{{ link.label }}</span>

          <!-- Active indicator -->
          <span v-if="isActive(link.path)" class="side-nav__active-bar" aria-hidden="true" />
        </button>
      </li>
    </ul>

    <!-- Bottom controls: theme + locale -->
    <div class="side-nav__controls">
      <!-- Theme toggle -->
      <button
        class="side-nav__ctrl-btn"
        :aria-label="store.isDark ? 'Switch to light mode' : 'Switch to dark mode'"
        type="button"
        @click="store.toggleTheme()"
      >
        <svg v-if="store.isDark" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
          <circle cx="12" cy="12" r="5"/>
          <line x1="12" y1="1" x2="12" y2="3"/>
          <line x1="12" y1="21" x2="12" y2="23"/>
          <line x1="4.22" y1="4.22" x2="5.64" y2="5.64"/>
          <line x1="18.36" y1="18.36" x2="19.78" y2="19.78"/>
          <line x1="1" y1="12" x2="3" y2="12"/>
          <line x1="21" y1="12" x2="23" y2="12"/>
          <line x1="4.22" y1="19.78" x2="5.64" y2="18.36"/>
          <line x1="18.36" y1="5.64" x2="19.78" y2="4.22"/>
        </svg>
        <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
          <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/>
        </svg>
        <span class="side-nav__tooltip">{{ store.isDark ? 'Light mode' : 'Dark mode' }}</span>
      </button>

      <!-- Locale toggle -->
      <button
        class="side-nav__ctrl-btn side-nav__ctrl-btn--locale"
        :aria-label="store.isVi ? 'Switch to English' : 'Chuyển sang Tiếng Việt'"
        type="button"
        @click="store.toggleLocale()"
      >
        <span class="side-nav__locale-label">{{ store.isVi ? 'VI' : 'EN' }}</span>
        <span class="side-nav__tooltip">{{ store.isVi ? 'English' : 'Tiếng Việt' }}</span>
      </button>
    </div>
  </nav>
</template>

<style scoped>
.side-nav {
  position: fixed;
  left: 18px; right: 18px; top: 14px;
  height: 54px;
  z-index: 200;
  display: grid;
  grid-template-columns: 180px 1fr 180px;
  align-items: center;
  padding: 0 10px 0 14px;
  background: rgba(var(--nav-bg-rgb), 0.72);
  backdrop-filter: blur(18px) saturate(140%);
  border: 1px solid rgba(var(--border-rgb), 0.16);
  border-radius: 3px;
}

.side-nav::after {
  content:'';
  position:absolute;
  left:14px;
  bottom:-1px;
  width:62px;
  height:1px;
  background:var(--color-accent);
  box-shadow:0 0 12px var(--color-accent);
}

.side-nav__logo {
  display:flex;
  align-items:center;
  gap:8px;
  height:100%;
  color:var(--color-text-primary);
}
.side-nav__logo-dot {
  width:7px; height:7px;
  border-radius:50%;
  background:var(--color-accent);
  box-shadow:0 0 12px var(--color-accent);
}
.side-nav__logo-type {
  font-family:var(--font-display);
  font-size:.82rem;
  font-weight:700;
  letter-spacing:.12em;
}
.side-nav__logo-type span { color:var(--color-accent); margin-left:4px; }

.side-nav__links {
  display:flex;
  align-items:center;
  justify-content:center;
  gap:4px;
  height:100%;
}
.side-nav__item {
  position:relative;
  display:flex;
  align-items:center;
  gap:7px;
  height:38px;
  padding:0 12px;
  border:1px solid transparent;
  border-radius:2px;
  background:none;
  cursor:pointer;
  color:var(--color-text-muted);
  transition:all var(--transition-base);
}
.side-nav__item:hover,
.side-nav__item--active {
  color:var(--color-text-primary);
  border-color:rgba(85,217,255,.12);
  background:rgba(85,217,255,.055);
}
.side-nav__item--active::after {
  content:'';
  position:absolute;
  left:12px; right:12px; bottom:-9px;
  height:1px;
  background:var(--color-accent);
}
.side-nav__icon svg { width:14px; height:14px; }
.side-nav__tooltip {
  font-family:var(--font-mono);
  font-size:.58rem;
  letter-spacing:.08em;
  text-transform:uppercase;
  white-space:nowrap;
}

.side-nav__controls {
  display:flex;
  align-items:center;
  justify-content:flex-end;
  gap:6px;
}
.side-nav__ctrl-btn {
  position:relative;
  display:flex;
  align-items:center;
  justify-content:center;
  width:36px; height:36px;
  border:1px solid rgba(var(--border-rgb),.15);
  border-radius:2px;
  background:rgba(255,255,255,.02);
  cursor:pointer;
  color:var(--color-text-muted);
  transition:all var(--transition-base);
}
.side-nav__ctrl-btn:hover { color:var(--color-accent); border-color:rgba(85,217,255,.38); }
.side-nav__ctrl-btn svg { width:15px; height:15px; }
.side-nav__locale-label { font-family:var(--font-mono); font-size:.58rem; letter-spacing:.08em; }

.side-nav__active-bar { display:none; }

@media (max-width: 768px) {
  .side-nav { display:none; }
}
</style>
