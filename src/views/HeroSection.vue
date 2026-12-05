<script setup>
import { ref, computed, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { storeToRefs } from 'pinia'

import { useCinematicScroll } from '@/composables/useCinematicScroll'
import { useTimeTracker }      from '@/composables/useTimeTracker'
import { useAppStore }         from '@/stores/appStore'

import HeroHeadline  from '@/components/hero/HeroHeadline.vue'
import HeroScrollCue from '@/components/hero/HeroScrollCue.vue'
import NeuralField from '@/components/fx/NeuralField.vue'
import FooterClock   from '@/components/footer/FooterClock.vue'
import BaseButton    from '@/components/ui/BaseButton.vue'

const appStore = useAppStore()
const { accentColor, isReducedMotion, isVi } = storeToRefs(appStore)
const router = useRouter()

const t = computed(() => isVi.value ? {
  subCopy:  'Từ Frontend Developer đến IT Operations — vận hành hệ thống, hỗ trợ người dùng, triển khai phần cứng và xử lý sự cố tại',
  work:     'Xem dự án',
  about:    'Về tôi ↗',
  projects: 'Dự án',
  experience: 'Kinh nghiệm',
  ambition: 'Tham vọng',
  available: 'Sẵn sàng cơ hội',
} : {
  subCopy:  'Frontend developer evolved into IT operations — infrastructure, end-user support, hardware deployment and incident troubleshooting at',
  work:     'Selected Work',
  about:    'About Me ↗',
  projects: 'Project',
  experience: 'Experience',
  ambition: 'Ambition',
  available: 'Available for opportunities',
})

const { animateHeroEntrance, animateParallaxLayer, triggerPageLeaveTransition } = useCinematicScroll()
const { formattedTime, formattedDate, timeZoneLabel, isTicking } = useTimeTracker()

const headlineRef   = ref(null)
const subCopyRef    = ref(null)
const ctaRef        = ref(null)
const avatarRef     = ref(null)
const parallaxBgRef = ref(null)

function handleNavigateToProjects() {
  if (isReducedMotion.value) { router.push('/projects'); return }
  triggerPageLeaveTransition(() => router.push('/projects'))
}
function handleNavigateToAbout() {
  if (isReducedMotion.value) { router.push('/about'); return }
  triggerPageLeaveTransition(() => router.push('/about'))
}

function handleAvatarMove(event) {
  if (isReducedMotion.value) return
  const frame = event.currentTarget
  const rect = frame.getBoundingClientRect()
  const x = (event.clientX - rect.left) / rect.width - 0.5
  const y = (event.clientY - rect.top) / rect.height - 0.5
  frame.style.transform = `perspective(900px) rotateX(${y * -5}deg) rotateY(${x * 7}deg) scale3d(1.015,1.015,1.015)`
}

function handleAvatarLeave(event) {
  event.currentTarget.style.transform = ''
}

onMounted(() => {
  if (isReducedMotion.value) return
  animateHeroEntrance({
    headline: headlineRef.value,
    subCopy:  subCopyRef.value,
    cta:      ctaRef.value,
    reel:     avatarRef.value,
  })
  if (parallaxBgRef.value) animateParallaxLayer(parallaxBgRef.value, 'slow')
})
</script>

<template>
  <div class="hero-page">

    <section class="hero-section" aria-label="Hero" role="region">
      <div ref="parallaxBgRef" class="hero-section__bg" aria-hidden="true" />
      <NeuralField />
      <div class="hero-section__grain" aria-hidden="true" />
      <div class="hero-section__mesh" aria-hidden="true" />

      <div class="hero-section__hud" aria-label="System status">
        <div class="hero-section__hud-item"><span>UNIT</span><strong>HZ–001</strong></div>
        <div class="hero-section__hud-divider" />
        <div class="hero-section__hud-item"><span>STATUS</span><strong><i />ACTIVE</strong></div>
      </div>

      <!-- Vertical index line -->
      <div class="hero-section__index-line" aria-hidden="true">
        <span class="hero-section__index-label">001</span>
        <div class="hero-section__index-track" />
      </div>

      <div class="hero-section__grid">
        <!-- Left -->
        <div class="hero-section__content">
          <div ref="headlineRef" class="hero-section__headline-wrap">
            <HeroHeadline :accent-color="accentColor" :is-vi="isVi" />
          </div>

          <p ref="subCopyRef" class="hero-section__sub-copy">
            {{ t.subCopy }}
            <span class="hero-section__inline-link">The Grand Hồ Tràm</span>.
          </p>

          <div ref="ctaRef" class="hero-section__cta-group">
            <BaseButton variant="primary" size="lg" @click="handleNavigateToProjects">
              {{ t.work }}
            </BaseButton>
            <BaseButton variant="ghost" size="lg" @click="handleNavigateToAbout">
              {{ t.about }}
            </BaseButton>
          </div>

          <div class="hero-section__stats">
            <div class="hero-section__stat">
              <span class="hero-section__stat-value">IT</span>
              <span class="hero-section__stat-label">{{ t.projects }}</span>
            </div>
            <div class="hero-section__stat-divider" aria-hidden="true" />
            <div class="hero-section__stat">
              <span class="hero-section__stat-value">TSO</span>
              <span class="hero-section__stat-label">{{ t.experience }}</span>
            </div>
            <div class="hero-section__stat-divider" aria-hidden="true" />
            <div class="hero-section__stat">
              <span class="hero-section__stat-value">∞</span>
              <span class="hero-section__stat-label">{{ t.ambition }}</span>
            </div>
          </div>
        </div>

        <!-- Right: avatar -->
        <div ref="avatarRef" class="hero-section__avatar-wrap">
          <div
            class="hero-section__avatar-frame"
            @mousemove="handleAvatarMove"
            @mouseleave="handleAvatarLeave"
          >
            <span class="hero-section__avatar-orbit hero-section__avatar-orbit--outer" aria-hidden="true" />
            <span class="hero-section__avatar-orbit hero-section__avatar-orbit--inner" aria-hidden="true" />
            <span class="hero-section__robot-eye hero-section__robot-eye--left" aria-hidden="true" />
            <span class="hero-section__robot-eye hero-section__robot-eye--right" aria-hidden="true" />
            <span class="hero-section__corner hero-section__corner--tl" aria-hidden="true" />
            <span class="hero-section__corner hero-section__corner--br" aria-hidden="true" />
            <img src="/avatar.jpg" alt="Nguyễn Hữu Hiếu" class="hero-section__avatar-img" loading="eager" />
            <div class="hero-section__avatar-overlay" aria-hidden="true" />
            <div class="hero-section__portrait-hud" aria-hidden="true">
              <span>HUMAN/SUBJECT</span>
              <strong>HZ–001</strong>
              <i>97.4%</i>
            </div>
          </div>
          <p class="hero-section__avatar-label" aria-hidden="true">
            <span class="hero-section__avatar-dot" />
            {{ t.available }}
          </p>
        </div>
      </div>

      <div class="hero-section__scroll-cue">
        <HeroScrollCue />
      </div>
    </section>

    <FooterClock
      :formatted-time="formattedTime"
      :formatted-date="formattedDate"
      :time-zone-label="timeZoneLabel"
      :is-ticking="isTicking"
    />
  </div>
</template>

<style scoped>
.hero-page {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  background: var(--color-bg-base);
}

.hero-section {
  position: relative;
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  min-height: 100vh;
}

.hero-section__bg {
  position: absolute;
  inset: -25%;
  background:
    radial-gradient(circle at 68% 38%, rgba(85,217,255,0.16) 0%, transparent 26%),
    radial-gradient(circle at 18% 78%, rgba(91,107,255,0.10) 0%, transparent 32%),
    linear-gradient(135deg, #05080d 0%, #091019 48%, #05080d 100%),
    repeating-linear-gradient(90deg, transparent 0, transparent 79px, rgba(85,217,255,0.025) 80px),
    repeating-linear-gradient(0deg, transparent 0, transparent 79px, rgba(85,217,255,0.025) 80px);
  will-change: transform;
  z-index: 0;
}

[data-theme="light"] .hero-section__bg {
  background:
    radial-gradient(circle at 68% 38%, rgba(8,127,161,0.10) 0%, transparent 28%),
    linear-gradient(135deg, #edf6f8 0%, #f5fafb 48%, #edf6f8 100%),
    repeating-linear-gradient(90deg, transparent 0, transparent 79px, rgba(8,127,161,0.035) 80px),
    repeating-linear-gradient(0deg, transparent 0, transparent 79px, rgba(8,127,161,0.035) 80px);
}

.hero-section__grain {
  position: absolute; inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='1'/%3E%3C/svg%3E");
  background-repeat: repeat;
  background-size: 200px 200px;
  opacity: 0.025;
  pointer-events: none;
  z-index: 1;
}

.hero-section__mesh {
  position:absolute;
  inset:0;
  z-index:1;
  pointer-events:none;
  background-image:
    linear-gradient(rgba(85,217,255,.035) 1px, transparent 1px),
    linear-gradient(90deg, rgba(85,217,255,.035) 1px, transparent 1px);
  background-size:72px 72px;
  mask-image: linear-gradient(to right, transparent 2%, #000 38%, #000 78%, transparent 100%);
  animation: meshShift 18s linear infinite;
}
@keyframes meshShift { to { background-position:72px 72px; } }

.hero-section :deep(.neural-field) { z-index: 1; }

.hero-section__hud {
  position:absolute;
  top: var(--space-8);
  right: clamp(var(--space-6), 4vw, var(--space-16));
  z-index:6;
  display:flex;
  align-items:center;
  gap:var(--space-4);
  padding:10px 14px;
  border:1px solid rgba(85,217,255,.12);
  background:rgba(5,8,13,.46);
  backdrop-filter:blur(14px);
}
.hero-section__hud-item { display:flex; flex-direction:column; gap:2px; }
.hero-section__hud-item span,
.hero-section__hud-item strong { font-family:var(--font-mono); }
.hero-section__hud-item span { font-size:.52rem; letter-spacing:.16em; color:var(--color-text-muted); }
.hero-section__hud-item strong { font-size:.62rem; letter-spacing:.10em; color:var(--color-text-secondary); }
.hero-section__hud-item strong i { display:inline-block; width:5px; height:5px; margin-right:7px; border-radius:50%; background:#55ef86; box-shadow:0 0 10px #55ef86; }
.hero-section__hud-divider { width:1px; height:26px; background:rgba(85,217,255,.14); }

.hero-section__index-line {
  position: absolute;
  left: var(--space-8);
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--space-3);
  z-index: 5;
}
.hero-section__index-label {
  font-family: var(--font-mono);
  font-size: 0.58rem;
  letter-spacing: 0.15em;
  color: var(--color-text-muted);
  writing-mode: vertical-rl;
}
.hero-section__index-track {
  width: 1px; height: 80px;
  background: linear-gradient(to bottom, transparent, var(--color-accent), transparent);
  opacity: 0.4;
}

.hero-section__grid {
  position: relative;
  z-index: 2;
  flex: 1;
  display: grid;
  grid-template-columns: minmax(0, 1.08fr) minmax(340px, .92fr);
  align-items: center;
  gap: clamp(var(--space-8), 4vw, var(--space-16));
  padding: 112px clamp(var(--space-8), 5vw, var(--space-16)) var(--space-12);
  padding-inline-start: clamp(var(--space-8), 5vw, var(--space-16));
  max-width: 1400px;
  margin: 0 auto;
  width: 100%;
}

.hero-section__content {
  display: flex;
  flex-direction: column;
  gap: var(--space-8);
}
.hero-section__headline-wrap { overflow: hidden; }

.hero-section__sub-copy {
  font-family: var(--font-body);
  font-size: clamp(0.95rem, 1.4vw, 1.1rem);
  line-height: 1.7;
  color: var(--color-text-primary);
  max-width: 42ch;
  opacity: 1;
}
.hero-section__inline-link {
  color: var(--color-accent);
  border-bottom: 1px solid rgba(85,217,255,0.3);
  transition: border-color var(--transition-base);
}
.hero-section__inline-link:hover { border-color: var(--color-accent); }

.hero-section__cta-group {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-4);
  opacity: 1;
}

.hero-section__stats {
  display: flex;
  align-items: center;
  gap: var(--space-6);
  padding-top: var(--space-4);
  border-top: 1px solid rgba(107, 94, 72, 0.15);
}
.hero-section__stat { display: flex; flex-direction: column; gap: 2px; }
.hero-section__stat-value {
  font-family: var(--font-mono);
  font-size: 1.15rem;
  font-weight: 600;
  color: var(--color-text-primary);
  line-height: 1;
}
.hero-section__stat-label {
  font-family: var(--font-mono);
  font-size: 0.6rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--color-text-muted);
}
.hero-section__stat-divider {
  width: 1px; height: 32px;
  background: rgba(107, 94, 72, 0.2);
}

/* Avatar */
.hero-section__avatar-wrap {
  opacity: 1;
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
  align-items: center;
}
.hero-section__avatar-frame {
  position: relative;
  width: 100%;
  max-width: 470px;
  aspect-ratio: 4 / 5;
  border-radius: 180px 180px 6px 6px;
  border: 1px solid rgba(85, 217, 255, 0.15);
  border-radius: var(--radius-sm);
  overflow: hidden;
  background: var(--color-surface-raised);
  transform-style: preserve-3d;
  transition: transform .35s cubic-bezier(.22,.61,.36,1);
  box-shadow: 0 32px 90px rgba(0,0,0,.38), 0 0 48px rgba(85,217,255,.06);
}
.hero-section__avatar-frame::before {
  content:'';
  position:absolute;
  inset:0;
  z-index:3;
  pointer-events:none;
  background: linear-gradient(110deg, transparent 0 38%, rgba(85,217,255,.12) 47%, transparent 52%);
  transform:translateX(-120%);
  animation: avatarScan 6s ease-in-out infinite;
}
.hero-section__avatar-frame::after {
  content:'';
  position:absolute;
  inset:10px;
  z-index:2;
  border:1px solid rgba(255,255,255,.05);
  pointer-events:none;
}
@keyframes avatarScan { 0%,55%{transform:translateX(-120%)} 78%,100%{transform:translateX(120%)} }
.hero-section__avatar-orbit {
  position:absolute;
  z-index:4;
  right:-58px;
  top:14%;
  width:116px;
  height:116px;
  border:1px solid rgba(85,217,255,.28);
  border-radius:50%;
  box-shadow: inset 0 0 20px rgba(85,217,255,.05);
  pointer-events:none;
}
.hero-section__avatar-orbit::after {
  content:'';
  position:absolute;
  left:-3px;
  top:50%;
  width:6px;
  height:6px;
  border-radius:50%;
  background:var(--color-accent);
  box-shadow:0 0 12px var(--color-accent);
}

.hero-section__portrait-hud {
  position:absolute;
  left:16px;
  bottom:16px;
  z-index:5;
  display:grid;
  grid-template-columns:auto auto;
  gap:3px 12px;
  min-width:150px;
  padding:9px 10px;
  border-left:1px solid var(--color-accent);
  background:rgba(5,8,13,.72);
  backdrop-filter:blur(10px);
  font-family:var(--font-mono);
}
.hero-section__portrait-hud span { grid-column:1 / -1; color:var(--color-text-muted); font-size:.48rem; letter-spacing:.16em; }
.hero-section__portrait-hud strong { color:var(--color-text-primary); font-size:.62rem; letter-spacing:.12em; }
.hero-section__portrait-hud i { color:#55ef86; font-size:.58rem; font-style:normal; text-align:right; }

.hero-section__avatar-orbit--outer { animation:orbitSpin 14s linear infinite; }
.hero-section__avatar-orbit--inner {
width:72px;
height:72px;
left:-38px;
right:auto;
top:72%;
border-style:dashed;
animation:orbitSpin 9s linear infinite reverse;
}
.hero-section__robot-eye {
position:absolute;
z-index:6;
top:27%;
width:18px;
height:3px;
border-radius:999px;
background:#8ef3ff;
box-shadow:0 0 12px #55d9ff, 0 0 24px rgba(85,217,255,.7);
opacity:.72;
animation:eyePulse 3.2s ease-in-out infinite;
}
.hero-section__robot-eye--left { left:41%; }
.hero-section__robot-eye--right { left:54%; }
@keyframes orbitSpin { to { transform:rotate(360deg); } }
@keyframes eyePulse { 0%,88%,100% {transform:scaleX(1);opacity:.72} 91% {transform:scaleX(.15);opacity:1} 94% {transform:scaleX(1);opacity:.72} }

.hero-section__avatar-img {
  width: 100%; height: 100%;
  object-fit: cover;
  object-position: center top;
  display: block;
  transition: transform 0.6s ease;
}
.hero-section__avatar-frame:hover .hero-section__avatar-img { transform: scale(1.04); }
.hero-section__avatar-overlay {
  position: absolute; inset: 0;
  background:
    linear-gradient(to top, rgba(10,9,5,0.5) 0%, transparent 50%),
    linear-gradient(to bottom, rgba(10,9,5,0.15) 0%, transparent 30%);
  pointer-events: none;
}
.hero-section__corner {
  position: absolute;
  width: 20px; height: 20px;
  border-color: var(--color-accent);
  border-style: solid;
  opacity: 0.7;
  z-index: 2;
}
.hero-section__corner--tl { top: 8px; left: 8px; border-width: 1px 0 0 1px; }
.hero-section__corner--br { bottom: 8px; right: 8px; border-width: 0 1px 1px 0; }

.hero-section__avatar-label {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  font-family: var(--font-mono);
  font-size: 0.65rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--color-text-muted);
}
.hero-section__avatar-dot {
  width: 5px; height: 5px;
  border-radius: 50%;
  background: #4caf50;
  box-shadow: 0 0 6px rgba(76,175,80,0.6);
  animation: pulse-green 2s ease-in-out infinite;
}
@keyframes pulse-green {
  0%, 100% { opacity: 1; transform: scale(1); }
  50%       { opacity: 0.4; transform: scale(0.7); }
}

.hero-section__scroll-cue {
  position: absolute;
  bottom: var(--space-8);
  left: 50%;
  transform: translateX(-50%);
  z-index: 5;
}

/* Responsive */
@media (max-width: 900px) {
  .hero-section__grid {
    grid-template-columns: 1fr;
    padding: var(--space-16) var(--space-6) var(--space-8);
    padding-inline-start: var(--space-6);
    gap: var(--space-10);
  }
  .hero-section__avatar-wrap { order: -1; }
  .hero-section__avatar-frame { max-width: 240px; aspect-ratio: 1 / 1; }
  .hero-section__index-line { display: none; }
  .hero-section__hud { top: 68px; right: var(--space-6); }
  .hero-section__mesh { background-size:48px 48px; }
  .hero-section__cta-group { flex-direction: column; align-items: flex-start; }
  .hero-section__avatar-orbit { display:none; }
}

@media (prefers-reduced-motion: reduce) {
  .hero-section__sub-copy,
  .hero-section__cta-group,
  .hero-section__avatar-wrap { opacity: 1; }
  .hero-section__bg { will-change: auto; }
  .hero-section__avatar-dot { animation: none; }
}
</style>
