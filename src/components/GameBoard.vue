<script setup>
import { onMounted, onUnmounted, reactive, ref, watch } from 'vue'

const props = defineProps({
  activeHazards: { type: Array, required: true },
  isGameOver: { type: Boolean, required: true },
})

const emit = defineEmits({
  playerStep: (player) => {
    // payload is used in parent collision logic
    return !!player
  },
})


// Board coordinate system: normalized space [0..1] for X, [0..1] for Y.
// We'll render using a canvas at a fixed pixel size.
const canvasWidth = 820
const canvasHeight = 420

const canvas = ref(/** @type {import('vue').Ref<HTMLCanvasElement|null>} */ (null))

watch(
  canvas,
  (el) => {
    if (!el) return
    const ctx = el.getContext('2d')
    if (!ctx) return
    draw(ctx)
  },
  { immediate: true }
)


const player = reactive({
  x: 0.5,
  y: 0.86,
  size: 0.045,
})

const controls = reactive({
  left: false,
  right: false,
})

let rafId = 0
let lastTs = 0

const draw = (ctx) => {
  ctx.clearRect(0, 0, canvasWidth, canvasHeight)

  // Background grid
  ctx.fillStyle = 'rgba(255,255,255,0.03)'
  for (let gx = 0; gx < 18; gx++) {
    const x = (gx / 18) * canvasWidth
    ctx.fillRect(x, 0, 1, canvasHeight)
  }
  for (let gy = 0; gy < 10; gy++) {
    const y = (gy / 10) * canvasHeight
    ctx.fillRect(0, y, canvasWidth, 1)
  }

  // Player
  const px = player.x * canvasWidth
  const py = player.y * canvasHeight
  const pr = player.size * canvasWidth

  ctx.fillStyle = 'rgba(94, 234, 212, 0.95)'
  ctx.beginPath()
  ctx.arc(px, py, pr, 0, Math.PI * 2)
  ctx.fill()

  ctx.strokeStyle = 'rgba(96, 165, 250, 0.85)'
  ctx.lineWidth = 3
  ctx.beginPath()
  ctx.arc(px, py, pr, 0, Math.PI * 2)
  ctx.stroke()

  // Hazards
  for (const h of props.activeHazards) {
    const hx = h.x * canvasWidth
    const hy = h.y * canvasHeight
    const hr = h.size * canvasWidth

    if (h.kind === 'orb') {
      ctx.fillStyle = 'rgba(96, 165, 250, 0.9)'
      ctx.beginPath()
      ctx.arc(hx, hy, hr, 0, Math.PI * 2)
      ctx.fill()
    } else {
      // spike: triangle
      ctx.fillStyle = 'rgba(255, 77, 109, 0.9)'
      ctx.beginPath()
      ctx.moveTo(hx, hy - hr)
      ctx.lineTo(hx - hr, hy + hr)
      ctx.lineTo(hx + hr, hy + hr)
      ctx.closePath()
      ctx.fill()
    }
  }
}

const step = (ts) => {

  const dt = Math.min(0.05, (ts - lastTs) / 1000)
  lastTs = ts

  if (!props.isGameOver) {
    const speed = 0.52 // normalized per second
    if (controls.left) player.x -= speed * dt
    if (controls.right) player.x += speed * dt
    player.x = Math.max(0.05, Math.min(0.95, player.x))

    // Move hazards down continuously (their 'speed' is normalized per second)
    for (const h of props.activeHazards) {
      h.y += h.speed * dt
    }

    emit('playerStep', { x: player.x, y: player.y, size: player.size })
  }

  const ctx = canvas.value?.getContext('2d')
  if (ctx) draw(ctx)

  rafId = requestAnimationFrame(step)
}

let keyDownHandler = null
let keyUpHandler = null

onMounted(() => {
  const onKeyDown = (e) => {
    if (e.key === 'ArrowLeft') controls.left = true
    if (e.key === 'ArrowRight') controls.right = true
  }

  const onKeyUp = (e) => {
    if (e.key === 'ArrowLeft') controls.left = false
    if (e.key === 'ArrowRight') controls.right = false
  }

  keyDownHandler = onKeyDown
  keyUpHandler = onKeyUp

  window.addEventListener('keydown', onKeyDown)
  window.addEventListener('keyup', onKeyUp)

  rafId = requestAnimationFrame(step)
})

onUnmounted(() => {
  if (rafId) cancelAnimationFrame(rafId)
  if (keyDownHandler) window.removeEventListener('keydown', keyDownHandler)
  if (keyUpHandler) window.removeEventListener('keyup', keyUpHandler)
})

watch(
  () => props.isGameOver,
  (v) => {
    if (v) {
      controls.left = false
      controls.right = false
    }
  }
)
</script>

<template>
  <div class="board" aria-label="Game board">
    <canvas
      ref="canvas"
      :width="canvasWidth"
      :height="canvasHeight"
      class="board__canvas"
    />
  </div>
</template>

<style lang="scss" scoped>
@use '../assets/pixelforge-survivor.scss' as *;

.board {
  width: min(860px, 100%);
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.03), rgba(255, 255, 255, 0.01));
  border-radius: 18px;
  padding: 10px;
  @include glow-border(var(--px-accent2));
}

.board__canvas {
  width: 100%;
  height: auto;
  display: block;
  border-radius: 12px;
}
</style>

