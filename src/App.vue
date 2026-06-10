<script setup>
import { computed, onUnmounted, ref, watch } from 'vue'
import GameBoard from './components/GameBoard.vue'
import GameHUD from './components/GameHUD.vue'
import GameOver from './components/GameOver.vue'

const score = ref(0)
const health = ref(100)
const isGameOver = ref(false)

const difficulty = computed(() => {
  // Every 10 score increase pressure: spawn faster + hazards fall faster
  const scoreSteps = Math.floor(score.value / 10)
  return {
    hazardFallSpeedMultiplier: 1 + scoreSteps * 0.12,
    spawnIntervalMs: Math.max(260, 900 - scoreSteps * 55),
  }
})

const activeHazards = ref([])
// Player is controlled via keyboard in GameBoard.
// App owns the hazard list and collision / game-over.

let scoreTimer = null
let spawnTimer = null

const GAME_TICK_MS = 1000
const PLAYER_HIT_DAMAGE = 15

const reset = () => {
  score.value = 0
  health.value = 100
  isGameOver.value = false
  activeHazards.value = []
}

const endGame = () => {
  if (isGameOver.value) return
  isGameOver.value = true
  if (scoreTimer) clearInterval(scoreTimer)
  if (spawnTimer) clearInterval(spawnTimer)
}

const tickScoreAndSpawn = () => {
  // Score increments every second
  score.value += 1

  // Spawn interval already handled by spawnTimer
}

const spawnHazard = () => {
  if (isGameOver.value) return

  const x = Math.random() * 0.86 + 0.07 // keep inside board bounds
  const size = 0.05 + Math.random() * 0.05 // relative radius
  const speed = 0.03 * difficulty.value.hazardFallSpeedMultiplier
  const kindRoll = Math.random()

  // Two hazard types: "orb" and "spike" (both hurt, but different visuals)
  const kind = kindRoll < 0.7 ? 'orb' : 'spike'

  activeHazards.value.push({
    id: crypto.randomUUID(),
    x,
    y: -size,
    size,
    speed,
    kind,
  })
}

const applyHitIfColliding = (player) => {
  // Very simple collision: distance between hazard center and player center in normalized space.
  const px = player.x
  const py = player.y

  for (const h of activeHazards.value) {
    const dx = h.x - px
    const dy = h.y - py
    const dist2 = dx * dx + dy * dy
    const hitRadius = h.size * (h.kind === 'spike' ? 1.1 : 1.0) + player.size

    if (dist2 <= hitRadius * hitRadius) {
      health.value = Math.max(0, health.value - PLAYER_HIT_DAMAGE)
      // Remove the hazard that hit
      activeHazards.value = activeHazards.value.filter((x) => x.id !== h.id)

      if (health.value <= 0) endGame()
      return
    }
  }
}

// When difficulty changes, we restart the hazard spawn interval.
watch(
  () => difficulty.value.spawnIntervalMs,
  () => {
    if (isGameOver.value) return
    if (spawnTimer) clearInterval(spawnTimer)
    spawnTimer = setInterval(spawnHazard, difficulty.value.spawnIntervalMs)
  },
  { immediate: true }
)

const start = () => {
  reset()

  scoreTimer = setInterval(tickScoreAndSpawn, GAME_TICK_MS)
  spawnTimer = setInterval(spawnHazard, difficulty.value.spawnIntervalMs)
}

start()

onUnmounted(() => {
  if (scoreTimer) clearInterval(scoreTimer)
  if (spawnTimer) clearInterval(spawnTimer)
})

// Called from GameBoard each frame/tick.
const onPlayerStep = (player) => {
  applyHitIfColliding(player)
}

const onRestart = () => {
  // reset and restart timers
  start()
}

const boardSeed = ref(0)
const restartSeed = () => {
  boardSeed.value += 1
}

watch(isGameOver, (v) => {
  if (v) restartSeed()
})
</script>

<template>
  <div class="px-app">
    <div class="px-top">
      <GameHUD :score="score" :health="health" :timeSurvivedSec="score" />
    </div>

    <div class="px-main">
      <GameBoard
        :key="boardSeed"
        :activeHazards="activeHazards"
        :isGameOver="isGameOver"
        @playerStep="onPlayerStep"
      />
    </div>

    <GameOver v-if="isGameOver" :finalScore="score" @restart="onRestart" />
  </div>
</template>


<style scoped>
.px-app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-start;
  padding: 12px 10px;
  gap: 10px;
}

.px-top {
  width: min(860px, 100%);
}

.px-main {
  width: min(860px, 100%);
  display: flex;
  justify-content: center;
}

</style>

