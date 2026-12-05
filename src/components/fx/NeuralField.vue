<script setup>
import { onMounted, onUnmounted, ref } from 'vue'

const canvasRef = ref(null)
let animationFrame = 0
let resizeObserver = null

onMounted(() => {
  const canvas = canvasRef.value
  if (!canvas) return
  const context = canvas.getContext('2d')
  const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  const points = []

  function resize() {
    const ratio = Math.min(window.devicePixelRatio || 1, 2)
    const rect = canvas.getBoundingClientRect()
    canvas.width = Math.floor(rect.width * ratio)
    canvas.height = Math.floor(rect.height * ratio)
    context.setTransform(ratio, 0, 0, ratio, 0, 0)
    points.length = 0
    const count = Math.min(72, Math.max(28, Math.floor(rect.width / 18)))
    for (let i = 0; i < count; i++) {
      points.push({
        x: Math.random() * rect.width,
        y: Math.random() * rect.height,
        vx: (Math.random() - 0.5) * 0.12,
        vy: (Math.random() - 0.5) * 0.12,
        phase: Math.random() * Math.PI * 2,
      })
    }
  }

  function draw(time = 0) {
    const rect = canvas.getBoundingClientRect()
    context.clearRect(0, 0, rect.width, rect.height)

    for (const point of points) {
      if (!reduceMotion) {
        point.x += point.vx
        point.y += point.vy
        if (point.x < 0 || point.x > rect.width) point.vx *= -1
        if (point.y < 0 || point.y > rect.height) point.vy *= -1
      }
      context.beginPath()
      context.arc(point.x, point.y, 0.8 + Math.sin(time * 0.001 + point.phase) * 0.35, 0, Math.PI * 2)
      context.fillStyle = 'rgba(85,217,255,0.55)'
      context.fill()
    }

    for (let i = 0; i < points.length; i++) {
      for (let j = i + 1; j < points.length; j++) {
        const dx = points[i].x - points[j].x
        const dy = points[i].y - points[j].y
        const distance = Math.sqrt(dx * dx + dy * dy)
        if (distance < 128) {
          context.beginPath()
          context.moveTo(points[i].x, points[i].y)
          context.lineTo(points[j].x, points[j].y)
          context.strokeStyle = `rgba(85,217,255,${(1 - distance / 128) * 0.12})`
          context.lineWidth = 0.65
          context.stroke()
        }
      }
    }

    if (!reduceMotion) animationFrame = requestAnimationFrame(draw)
  }

  resize()
  resizeObserver = new ResizeObserver(resize)
  resizeObserver.observe(canvas)
  draw()
})

onUnmounted(() => {
  cancelAnimationFrame(animationFrame)
  resizeObserver?.disconnect()
})
</script>

<template>
  <canvas ref="canvasRef" class="neural-field" aria-hidden="true" />
</template>

<style scoped>
.neural-field {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  opacity: 0.72;
}
</style>
