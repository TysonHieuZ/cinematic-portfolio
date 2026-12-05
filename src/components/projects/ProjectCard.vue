<script setup>
import { computed } from 'vue'

const props = defineProps({
  title:       { type: String, required: true },
  category:    { type: String, required: true },
  year:        { type: [String, Number], required: true },
  description: { type: String, default: '' },
  tags:        { type: Array, default: () => [] },
  index:       { type: Number, default: 0 },
  link:        { type: String, default: '' },
  badge:       { type: String, default: '' },
})

const swatchColors = ['#55d9ff', '#7de2c3', '#7a8bff', '#b58cff', '#58a6ff', '#6ed5e5']
const swatchColor = computed(() => swatchColors[props.index % swatchColors.length])

const badgeClass = computed(() => {
  const map = {
    Current:    'badge--current',
    Internship: 'badge--internship',
    Academic:   'badge--academic',
    Personal:   'badge--personal',
  }
  return map[props.badge] ?? ''
})

const emit = defineEmits({ hoverChange: (val) => typeof val === 'boolean' })

function handleMouseEnter() { emit('hoverChange', true) }
function handleMouseLeave() { emit('hoverChange', false) }
function handleClick() {
  if (props.link) window.open(props.link, '_blank', 'noopener,noreferrer')
}
</script>

<template>
  <article
    class="project-card"
    :class="{ 'project-card--linked': link }"
    @mouseenter="handleMouseEnter"
    @mouseleave="handleMouseLeave"
    @click="handleClick"
  >
    <!-- Index number -->
    <span class="project-card__number">{{ String(index + 1).padStart(2, '0') }}</span>

    <!-- Gradient swatch -->
    <div class="project-card__swatch" aria-hidden="true">
      <div
        class="project-card__swatch-inner"
        :style="{ background: `linear-gradient(135deg, ${swatchColor}, transparent)` }"
      />
    </div>

    <div class="project-card__body">
      <header class="project-card__header">
        <div class="project-card__meta">
          <p class="project-card__category">{{ category }} · {{ year }}</p>
          <span v-if="badge" class="project-card__badge" :class="badgeClass">
            {{ badge }}
          </span>
        </div>
        <h3 class="project-card__title">{{ title }}</h3>
      </header>

      <p v-if="description" class="project-card__desc">{{ description }}</p>

      <footer class="project-card__footer">
        <ul class="project-card__tags" aria-label="Technologies">
          <li v-for="tag in tags" :key="tag" class="project-card__tag">{{ tag }}</li>
        </ul>
        <span v-if="link" class="project-card__arrow" aria-hidden="true">↗</span>
        <span v-else class="project-card__no-link" aria-hidden="true">—</span>
      </footer>
    </div>
  </article>
</template>

<style scoped>
.project-card {
  position: relative;
  display: grid;
  grid-template-columns: auto 1fr;
  gap: var(--space-5);
  padding: var(--space-6);
  background: linear-gradient(135deg, rgba(13,23,34,.94), rgba(9,16,25,.78));
  border: 1px solid rgba(85,217,255,.10);
  backdrop-filter: blur(16px);
  border-radius: var(--radius-sm);
  cursor: default;
  transition: border-color var(--transition-slow), box-shadow var(--transition-slow), transform var(--transition-slow);
  overflow: hidden;
}
.project-card--linked { cursor: pointer; }

.project-card:hover {
  border-color: rgba(85, 217, 255, 0.3);
  box-shadow: var(--shadow-md), var(--shadow-glow);
  transform: translateY(-3px);
}

.project-card__number {
  font-family: var(--font-mono);
  font-size: 0.65rem;
  color: var(--color-text-muted);
  letter-spacing: 0.1em;
  padding-top: 2px;
}

.project-card__swatch {
  position: absolute;
  top: 0; right: 0;
  width: 120px; height: 100%;
  opacity: 0.06;
  transition: opacity var(--transition-slow);
}
.project-card:hover .project-card__swatch { opacity: 0.12; }
.project-card__swatch-inner { width: 100%; height: 100%; }

.project-card__body {
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
}

.project-card__meta {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  flex-wrap: wrap;
}

.project-card__category {
  font-family: var(--font-mono);
  font-size: 0.65rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--color-text-muted);
}

/* Badge */
.project-card__badge {
  font-family: var(--font-mono);
  font-size: 0.55rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  padding: 0.15em 0.55em;
  border-radius: var(--radius-xs);
  border: 1px solid;
}
.badge--current    { color: #4caf50; border-color: rgba(76,175,80,0.4); background: rgba(76,175,80,0.08); }
.badge--internship { color: #55d9ff; border-color: rgba(85,217,255,0.4); background: rgba(85,217,255,0.08); }
.badge--academic   { color: #7a8b9e; border-color: rgba(122,139,158,0.4); background: rgba(122,139,158,0.08); }
.badge--personal   { color: #9e7a8b; border-color: rgba(158,122,139,0.4); background: rgba(158,122,139,0.08); }

.project-card__title {
  font-family: var(--font-display);
  font-size: clamp(1.15rem, 1.8vw, 1.45rem);
  font-weight: 600;
  letter-spacing: -0.035em;
  line-height: 1.1;
  color: var(--color-text-primary);
  transition: color var(--transition-base);
}
.project-card:hover .project-card__title { color: var(--color-accent); }

.project-card__desc {
  font-size: 0.83rem;
  color: var(--color-text-muted);
  line-height: 1.65;
}

.project-card__footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: var(--space-2);
}

.project-card__tags {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-2);
}
.project-card__tag {
  font-family: var(--font-mono);
  font-size: 0.6rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--color-text-muted);
  padding: 0.15em 0.5em;
  border: 1px solid rgba(107, 94, 72, 0.25);
  border-radius: var(--radius-xs);
}

.project-card__arrow {
  color: var(--color-text-muted);
  font-size: 1rem;
  transition: color var(--transition-base), transform var(--transition-base);
  flex-shrink: 0;
}
.project-card:hover .project-card__arrow {
  color: var(--color-accent);
  transform: translate(2px, -2px);
}
.project-card__no-link {
  color: rgba(107, 94, 72, 0.3);
  font-size: 0.9rem;
  flex-shrink: 0;
}

@media (prefers-reduced-motion: reduce) {
  .project-card { transition: none; }
  .project-card__arrow { transition: none; }
}
</style>
