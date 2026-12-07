<script setup lang="ts">
// `--ui-primary` resolves to the 500 shade in light and the 400 shade in dark,
// so each swatch carries both and shows the colour it would actually apply.
const colors = [
  { name: 'green', light: '#00C16A', dark: '#00DC82' },
  { name: 'blue', light: '#2B7FFF', dark: '#50A2FF' },
  { name: 'violet', light: '#8E51FF', dark: '#A684FF' },
  { name: 'orange', light: '#FF6900', dark: '#FF8904' },
  { name: 'rose', light: '#FF2056', dark: '#FF637E' }
]

const appConfig = useAppConfig()
</script>

<template>
  <div
    role="group"
    aria-label="Primary color"
    class="flex items-center"
  >
    <button
      v-for="color in colors"
      :key="color.name"
      type="button"
      :aria-label="`Use ${color.name} as primary color`"
      :aria-pressed="appConfig.ui.colors.primary === color.name"
      class="flex items-center justify-center size-9 lg:size-7 rounded-full cursor-pointer focus-visible:outline-3 outline-primary/25"
      :style="{ '--swatch': color.light, '--swatch-dark': color.dark }"
      @click="appConfig.ui.colors.primary = color.name"
    >
      <span
        aria-hidden="true"
        class="rounded-full size-[18px] lg:size-3.5 bg-(--swatch) dark:bg-(--swatch-dark) outline-offset-2"
        :class="appConfig.ui.colors.primary === color.name && 'outline-2 outline-(--swatch) dark:outline-(--swatch-dark)'"
      />
    </button>
  </div>
</template>
