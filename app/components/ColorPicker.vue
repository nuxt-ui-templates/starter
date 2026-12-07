<script setup lang="ts">
const colors = [
  { name: 'green', hex: '#00DC82' },
  { name: 'blue', hex: '#60A5FA' },
  { name: 'violet', hex: '#A78BFA' },
  { name: 'orange', hex: '#FB923C' },
  { name: 'rose', hex: '#FB7185' }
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
      @click="appConfig.ui.colors.primary = color.name"
    >
      <span
        aria-hidden="true"
        class="rounded-full size-[18px] lg:size-3.5"
        :style="{
          backgroundColor: color.hex,
          outline: appConfig.ui.colors.primary === color.name ? `2px solid ${color.hex}` : undefined,
          outlineOffset: '2px'
        }"
      />
    </button>
  </div>
</template>
