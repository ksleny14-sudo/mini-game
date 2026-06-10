<script setup>
import { computed } from 'vue'

const props = defineProps({
  score: { type: Number, required: true },
  health: { type: Number, required: true },
  timeSurvivedSec: { type: Number, required: true },
})

const healthPercent = computed(() => {
  const pct = (props.health / 100) * 100
  return Math.max(0, Math.min(100, pct))
})

const healthColor = computed(() => {
  const pct = healthPercent.value
  if (pct <= 25) return 'var(--px-danger)'
  if (pct <= 60) return 'var(--px-accent2)'
  return 'var(--px-accent)'
})
</script>

<template>
  <div class="hud" aria-label="Game HUD">
    <div class="hud__row">
      <div class="hud__item">
        <div class="hud__label">Score</div>
        <div class="hud__value">{{ score }}</div>
      </div>

      <div class="hud__item">
        <div class="hud__label">Health</div>
        <div class="hud__bar" role="progressbar" :aria-valuenow="health" aria-valuemin="0" aria-valuemax="100">
          <div class="hud__barFill" :style="{ width: `${healthPercent}%`, background: healthColor }" />
        </div>
      </div>

      <div class="hud__item">
        <div class="hud__label">Survive</div>
        <div class="hud__value">{{ timeSurvivedSec }}s</div>
      </div>
    </div>

    <div class="hud__hint">
      Use <b>←</b> <b>→</b> to move. Survive as long as you can.
    </div>
  </div>
</template>

<style lang="scss" scoped>
@use '../assets/pixelforge-survivor.scss' as *;

.hud {
  width: min(860px, 100%);
  padding: 12px 14px;
  background: var(--px-panel);
  border-radius: 14px;
  @include glow-border(var(--px-accent2));


  &__row {
    display: flex;
    gap: 14px;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
  }

  &__item {
    min-width: 140px;
  }

  &__label {
    opacity: 0.8;
    font-size: 12px;
    margin-bottom: 6px;
  }

  &__value {
    font-size: 20px;
    font-weight: 800;
    letter-spacing: 0.2px;
  }

  &__bar {
    height: 12px;
    background: rgba(255, 255, 255, 0.08);
    border-radius: 999px;
    overflow: hidden;
  }

  &__barFill {
    height: 100%;
    border-radius: 999px;
    transition: width 120ms linear;
  }

  &__hint {
    margin-top: 10px;
    font-size: 12px;
    opacity: 0.9;
    text-align: center;
  }
}
</style>

