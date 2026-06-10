<script setup>
const props = defineProps({
  finalScore: { type: Number, required: true },
})

// Keep `props` referenced so ESLint doesn't flag it as unused.
// Template accesses `finalScore` directly, but the linter can't always infer that.
void props


const emit = defineEmits({
  restart: () => true,
})

const onRestart = () => emit('restart')
</script>

<template>
  <div class="overlay" role="dialog" aria-modal="true" aria-label="Game Over">
    <div class="panel">
      <div class="panel__title">Game Over</div>
      <div class="panel__score">
        Final score: <span class="panel__scoreValue">{{ finalScore }}</span>
      </div>
      <button class="panel__button" type="button" @click="onRestart">
        Restart
      </button>

      <div class="panel__small">Tip: keep your character between hazards and move with ← →.</div>
    </div>
  </div>
</template>

<style lang="scss" scoped>
@use '../assets/pixelforge-survivor.scss' as *;

.overlay {

  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.55);
  display: grid;
  place-items: center;
  padding: 18px;
}

.panel {
  width: min(520px, 100%);
  padding: 18px;
  background: var(--px-panel2);
  border-radius: 18px;
  @include glow-border(var(--px-danger));
  text-align: center;

  &__title {
    font-size: 28px;
    font-weight: 900;
    letter-spacing: 0.4px;
    margin-bottom: 10px;
  }

  &__score {
    font-size: 16px;
    opacity: 0.95;
    margin-bottom: 16px;
  }

  &__scoreValue {
    font-weight: 900;
    font-size: 22px;
    color: var(--px-accent2);
  }

  &__button {
    width: 100%;
    padding: 12px 14px;
    border: none;
    border-radius: 14px;
    background: linear-gradient(90deg, var(--px-accent2), var(--px-accent));
    color: #021018;
    font-weight: 900;
    font-size: 16px;
    cursor: pointer;
    transition: transform 120ms ease, filter 120ms ease;

    &:hover {
      transform: translateY(-1px);
      filter: brightness(1.05);
    }

    &:active {
      transform: translateY(0);
      filter: brightness(0.98);
    }
  }

  &__small {
    margin-top: 12px;
    font-size: 12px;
    opacity: 0.85;
  }
}
</style>

