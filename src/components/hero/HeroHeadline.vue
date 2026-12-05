<script setup>
defineProps({
  accentColor: { type: String, default: '#55d9ff' },
  roleLabel:   { type: String, default: 'Portfolio headline' },
  isVi:        { type: Boolean, default: false },
})
</script>

<template>
  <header class="hero-headline" :aria-label="roleLabel">
    <p class="hero-headline__eyebrow">
      <span class="hero-headline__line" aria-hidden="true" />
      {{ isVi ? 'IT – TSO · The Grand Hồ Tràm' : 'IT – TSO · The Grand Ho Tram' }}
    </p>
    <h1 class="hero-headline__title">
      <span class="hero-headline__title-row">
        <span class="hero-headline__index">01</span>
        Nguyễn
      </span>
      <span class="hero-headline__title-row hero-headline__title-row--accent">Hữu Hiếu<span class="hero-headline__period">.</span></span>
      <span class="hero-headline__title-row hero-headline__title-row--sm">
        <span class="hero-headline__slash">/</span>
        {{ isVi ? 'Technology Service Office' : 'Technology Service Office' }}
      </span>
    </h1>
  </header>
</template>

<style scoped>
.hero-headline {
  display: flex;
  flex-direction: column;
  gap: var(--space-5);
  overflow: hidden;
}

.hero-headline__eyebrow {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  font-family: var(--font-mono);
  font-size: 0.7rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--color-text-muted);
}

.hero-headline__line {
  display: inline-block;
  width: 2rem;
  height: 1px;
  background: var(--color-accent);
}

.hero-headline__title {
  display: flex;
  flex-direction: column;
  gap: 0;
  font-family: var(--font-display);
  font-weight: 700;
  font-size: clamp(3.15rem, 7.2vw, 7.25rem);
  line-height: 0.82;
  letter-spacing: -0.055em;
  text-transform: uppercase;
  clip-path: polygon(0 0, 100% 0, 100% 86%, 96% 86%, 96% 100%, 0 100%);
  color: var(--color-text-primary);
}

.hero-headline__title-row {
  display: block;
  overflow: hidden;
}

.hero-headline__title-row--accent {
  color: var(--color-accent);
  text-shadow: 0 0 44px var(--color-accent-glow);
  position: relative;
}
.hero-headline__title-row--accent::before,
.hero-headline__title-row--accent::after {
  content:'';
  position:absolute;
  inset:0;
  pointer-events:none;
  opacity:0;
}
.hero-headline__title-row--accent::before {
  border-left:2px solid #ff3bd4;
  transform:translateX(-3px);
  animation:glitchOne 5s steps(1) infinite;
}
.hero-headline__title-row--accent::after {
  border-right:2px solid #55d9ff;
  transform:translateX(3px);
  animation:glitchTwo 5s steps(1) infinite;
}
@keyframes glitchOne { 0%,91%,100% {opacity:0} 92% {opacity:.55;clip-path:inset(10% 0 70% 0)} 94% {opacity:.35;clip-path:inset(60% 0 12% 0)} }
@keyframes glitchTwo { 0%,88%,100% {opacity:0} 89% {opacity:.45;clip-path:inset(70% 0 8% 0)} 91% {opacity:.30;clip-path:inset(20% 0 48% 0)} }

.hero-headline__index {
  display: inline-grid;
  place-items: center;
  width: 32px;
  height: 32px;
  margin-inline-end: 12px;
  border: 1px solid rgba(85,217,255,0.24);
  border-radius: 50%;
  font-family: var(--font-mono);
  font-size: 0.64rem;
  letter-spacing: 0;
  vertical-align: middle;
  color: var(--color-accent);
}

.hero-headline__period { color: #a5b4fc; }

.hero-headline__slash {
  margin-inline-end: 8px;
  color: var(--color-accent);
}

.hero-headline__title-row--sm {
  display: flex;
  align-items: center;
  font-family: var(--font-mono);
  font-size: clamp(0.82rem, 1.35vw, 1.05rem);
  font-weight: 500;
  color: var(--color-text-secondary);
  margin-top: var(--space-5);
  letter-spacing: 0.08em;
  text-transform: uppercase;
}
</style>
