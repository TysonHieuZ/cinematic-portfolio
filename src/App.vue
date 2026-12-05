<script setup>
import { RouterView, useRoute, useRouter } from 'vue-router'
import { onMounted, ref } from 'vue'
import { useAppStore } from '@/stores/appStore'
import SideNav    from '@/components/ui/SideNav.vue'
import MusicPlayer from '@/components/ui/MusicPlayer.vue'
import RobotAssistant from '@/components/ui/RobotAssistant.vue'
import gsap from 'gsap'

const appStore = useAppStore()
const router   = useRouter()
const route    = useRoute()
const isBooting = ref(true)

const mobileLinks = [
  { path: '/', label: 'Home', short: '01' },
  { path: '/projects', label: 'Work', short: '02' },
  { path: '/about', label: 'About', short: '03' },
  { path: '/contact', label: 'Contact', short: '04' },
]

function isMobileActive(path) {
  return path === '/' ? route.path === '/' : route.path.startsWith(path)
}

onMounted(() => {
  window.setTimeout(() => { isBooting.value = false }, 1450)

  // Custom cursor: precise core + damped tracking ring
  const cursor = document.querySelector('.app-shell__cursor')
  const cursorRing = document.querySelector('.app-shell__cursor-ring')
  if (cursor && cursorRing) {
    document.addEventListener('mousemove', (e) => {
      gsap.set(cursor, { x: e.clientX, y: e.clientY })
      gsap.to(cursorRing, { x: e.clientX, y: e.clientY, duration: 0.42, ease: 'power3.out' })
    })
  }

  // Fade body back in on every route change
  router.afterEach(() => {
    gsap.to('body', { opacity: 1, scale: 1, duration: 0.45, ease: 'power2.out', clearProps: 'all' })
  })
})
</script>

<template>
  <div class="app-shell" :style="{ '--color-accent': appStore.accentColor }">

    <Transition name="boot">
      <div v-if="isBooting" class="system-boot" aria-label="Initializing system">
        <div class="system-boot__mark">HZ<span>///</span></div>
        <div class="system-boot__copy">
          <span>HUMAN–SYSTEM INTERFACE</span>
          <strong>INITIALIZING NODE 28.09.26</strong>
        </div>
        <div class="system-boot__track"><i /></div>
      </div>
    </Transition>

    <!-- Custom cursor -->
    <div class="app-shell__cursor" aria-hidden="true" />
    <div class="app-shell__cursor-ring" aria-hidden="true" />

    <!-- Side navigation (desktop) -->
    <SideNav />

    <!-- Mobile top bar -->
    <div class="app-mobile-bar" aria-label="Mobile controls">
      <span class="app-mobile-bar__logo">Tyson HieuZ</span>
      <div class="app-mobile-bar__actions">
        <button
          class="app-mobile-bar__btn"
          :aria-label="appStore.isDark ? 'Light mode' : 'Dark mode'"
          type="button"
          @click="appStore.toggleTheme()"
        >
          <svg v-if="appStore.isDark" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
            <circle cx="12" cy="12" r="5"/>
            <line x1="12" y1="1" x2="12" y2="3"/><line x1="12" y1="21" x2="12" y2="23"/>
            <line x1="4.22" y1="4.22" x2="5.64" y2="5.64"/><line x1="18.36" y1="18.36" x2="19.78" y2="19.78"/>
            <line x1="1" y1="12" x2="3" y2="12"/><line x1="21" y1="12" x2="23" y2="12"/>
            <line x1="4.22" y1="19.78" x2="5.64" y2="18.36"/><line x1="18.36" y1="5.64" x2="19.78" y2="4.22"/>
          </svg>
          <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
            <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/>
          </svg>
        </button>
        <button
          class="app-mobile-bar__btn app-mobile-bar__btn--locale"
          :aria-label="appStore.isVi ? 'Switch to English' : 'Tiếng Việt'"
          type="button"
          @click="appStore.toggleLocale()"
        >
          {{ appStore.isVi ? 'VI' : 'EN' }}
        </button>
      </div>
    </div>

    <nav class="app-mobile-nav" aria-label="Mobile navigation">
      <button
        v-for="link in mobileLinks"
        :key="link.path"
        type="button"
        :class="{ 'app-mobile-nav__item--active': isMobileActive(link.path) }"
        class="app-mobile-nav__item"
        @click="router.push(link.path)"
      >
        <span>{{ link.short }}</span>
        {{ link.label }}
      </button>
    </nav>

    <!-- Main content — offset for side nav -->
    <div class="app-content">
      <RouterView v-slot="{ Component }">
        <Transition name="page" mode="out-in">
          <component :is="Component" />
        </Transition>
      </RouterView>
    </div>

    <!-- Music player -->
    <MusicPlayer />

    <!-- HZ AI assistant -->
    <RobotAssistant />

  </div>
</template>

<style>
/* ── System boot ── */
.system-boot {
  position: fixed;
  inset: 0;
  z-index: 10000;
  display: grid;
  place-content: center;
  gap: 18px;
  width: 100%;
  background:
    linear-gradient(rgba(85,217,255,.025) 1px, transparent 1px),
    linear-gradient(90deg, rgba(85,217,255,.025) 1px, transparent 1px),
    #05080d;
  background-size: 48px 48px;
  color: #edfaff;
}
.system-boot::before,
.system-boot::after {
  content:'';
  position:absolute;
  inset:24px;
  border:1px solid rgba(85,217,255,.14);
  clip-path: polygon(0 0, 78px 0, 78px 1px, 1px 1px, 1px 78px, 0 78px);
}
.system-boot::after { transform:rotate(180deg); }
.system-boot__mark {
  font-family:var(--font-display);
  font-size:2.2rem;
  font-weight:700;
  letter-spacing:-.08em;
}
.system-boot__mark span { color:var(--color-accent); margin-left:8px; }
.system-boot__copy { display:flex; flex-direction:column; gap:5px; font-family:var(--font-mono); }
.system-boot__copy span { color:var(--color-text-muted); font-size:.58rem; letter-spacing:.18em; }
.system-boot__copy strong { color:var(--color-accent); font-size:.68rem; letter-spacing:.12em; }
.system-boot__track { width:260px; height:2px; background:rgba(85,217,255,.10); overflow:hidden; }
.system-boot__track i { display:block; width:100%; height:100%; background:var(--color-accent); box-shadow:0 0 16px var(--color-accent); transform-origin:left; animation:bootLoad 1.35s cubic-bezier(.22,.61,.36,1) both; }
@keyframes bootLoad { from { transform:scaleX(0) } to { transform:scaleX(1) } }
.boot-leave-active { transition:opacity .28s ease, transform .28s cubic-bezier(.22,.61,.36,1), filter .28s ease; }
.boot-leave-to { opacity:0; transform:scaleY(.02); filter:brightness(2); }

/* ── Page transition ── */
.page-enter-active,
.page-leave-active { transition: opacity 0.58s cubic-bezier(.22,.61,.36,1), transform 0.58s cubic-bezier(.22,.61,.36,1), filter 0.58s ease, clip-path .58s cubic-bezier(.22,.61,.36,1); }
.page-enter-from   { opacity: 0; transform: translateY(18px) scale(.985); filter: blur(10px); clip-path: inset(0 0 48% 0); }
.page-leave-to     { opacity: 0; transform: translateY(-12px) scale(1.015); filter: blur(5px); clip-path: inset(48% 0 0 0); }

/* ── Custom cursor ── */
.app-shell__cursor {
  position: fixed;
  top: 0; left: 0;
  width: 8px; height: 8px;
  background: var(--color-accent);
  border-radius: 50%;
  pointer-events: none;
  z-index: 9999;
  transform: translate(-50%, -50%);
  mix-blend-mode: difference;
  will-change: transform;
}
 .app-shell__cursor-ring {
  position: fixed;
  top: 0; left: 0;
  width: 34px; height: 34px;
  border: 1px solid var(--color-accent);
  border-radius: 50%;
  pointer-events: none;
  z-index: 9998;
  transform: translate(-50%, -50%);
  opacity: 0.38;
  will-change: transform;
}
@media (hover: none) { .app-shell__cursor, .app-shell__cursor-ring { display: none; } }

/* ── Shell ── */
.app-shell { position: relative; min-height: 100vh; isolation:isolate; }
.app-shell::before {
  content:'';
  position:fixed;
  inset:0;
  z-index:-1;
  pointer-events:none;
  background:
    radial-gradient(circle at 82% 8%, rgba(85,217,255,.055), transparent 24rem),
    radial-gradient(circle at 12% 92%, rgba(126,91,255,.035), transparent 28rem);
}

/* ── Content offset for side nav ── */
.app-content {
  padding-left: 56px;
}
@media (max-width: 768px) {
  .app-content { padding-left: 0; padding-top: 100px; }
}

@media (min-width: 769px) {
  .app-content { padding-left: 0; }
}

/* ── Mobile top bar ── */
.app-mobile-bar {
  display: none;
  position: fixed;
  top: 0; left: 0; right: 0;
  z-index: 200;
  height: 52px;
  align-items: center;
  justify-content: space-between;
  padding: 0 var(--space-5);
  background: rgba(var(--nav-bg-rgb), 0.9);
  backdrop-filter: blur(16px);
  border-bottom: 1px solid rgba(var(--border-rgb), 0.12);
}
@media (max-width: 768px) {
  .app-mobile-bar { display: flex; }
}

.app-mobile-nav {
  display:none;
}
@media (max-width:768px) {
  .app-mobile-nav {
    position:fixed;
    top:52px;left:0;right:0;
    z-index:199;
    height:48px;
    display:grid;
    grid-template-columns:repeat(4,1fr);
    background:rgba(var(--nav-bg-rgb),.94);
    backdrop-filter:blur(16px);
    border-bottom:1px solid rgba(var(--border-rgb),.12);
  }
  .app-mobile-nav__item {
    position:relative;
    display:flex;
    align-items:center;
    justify-content:center;
    gap:5px;
    color:var(--color-text-muted);
    font-family:var(--font-mono);
    font-size:.58rem;
    letter-spacing:.06em;
    border-right:1px solid rgba(var(--border-rgb),.08);
  }
  .app-mobile-nav__item span { color:var(--color-accent); font-size:.48rem; }
  .app-mobile-nav__item--active { color:var(--color-text-primary); background:rgba(85,217,255,.055); }
  .app-mobile-nav__item--active::after { content:'';position:absolute;left:20%;right:20%;bottom:0;height:1px;background:var(--color-accent); }
}

.app-mobile-bar__logo {
  font-family: var(--font-display);
  font-size: 1.3rem;
  font-weight: 300;
  color: var(--color-text-primary);
}

.app-mobile-bar__actions {
  display: flex;
  align-items: center;
  gap: var(--space-2);
}

.app-mobile-bar__btn {
  display: grid;
  place-items: center;
  width: 36px; height: 36px;
  border-radius: var(--radius-sm);
  background: none;
  border: 1px solid rgba(var(--border-rgb), 0.15);
  cursor: pointer;
  color: var(--color-text-muted);
  transition: all var(--transition-base);
}
.app-mobile-bar__btn:hover { color: var(--color-accent); border-color: rgba(85,217,255,0.3); }
.app-mobile-bar__btn svg { width: 16px; height: 16px; }
.app-mobile-bar__btn--locale {
  font-family: var(--font-mono);
  font-size: 0.62rem;
  letter-spacing: 0.08em;
}
</style>
