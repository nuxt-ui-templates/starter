<script setup lang="ts">
const scripts = [{
  command: 'pnpm dev',
  description: 'Start the dev server'
}, {
  command: 'pnpm build',
  description: 'Build for production'
}, {
  command: 'pnpm typecheck',
  description: 'Check types with vue-tsc'
}]
</script>

<template>
  <UContainer class="py-10 lg:py-12">
    <div class="flex flex-col lg:flex-row lg:items-center gap-10 lg:gap-18">
      <div class="grow min-w-0 lg:basis-auto flex flex-col">
        <p class="inline-flex items-center gap-2 font-mono text-xs lg:text-[13px] text-muted">
          <span
            aria-hidden="true"
            class="size-1.5 rounded-full bg-primary"
          />
          nuxt-ui-templates/starter
        </p>

        <h1 class="mt-3.5 lg:mt-5 text-[34px]/[1.08] lg:text-[56px]/[1.05] font-bold tracking-[-0.035em] text-balance text-highlighted">
          A clean slate for your next Nuxt app.
        </h1>

        <p class="mt-3 lg:mt-5 lg:max-w-[520px] text-[15px]/[1.55] lg:text-[17px]/[1.6] text-muted">
          Everything you need to start, nothing you'll delete. Nuxt UI, Tailwind CSS, TypeScript and ESLint, configured and ready to go.
        </p>

        <UButton
          to="https://ui.nuxt.com/docs/getting-started/installation/nuxt"
          target="_blank"
          label="Get started"
          trailing-icon="i-lucide-arrow-right"
          size="xl"
          class="self-start mt-5 lg:mt-8 h-11 px-4.5 rounded-lg font-semibold"
        />

        <dl class="hidden lg:flex flex-col mt-12 max-w-[520px] border-t border-muted">
          <div
            v-for="script in scripts"
            :key="script.command"
            class="flex items-center justify-between gap-4 py-3 border-b border-muted"
          >
            <dt class="font-mono text-[13px] text-highlighted">
              {{ script.command }}
            </dt>
            <dd class="text-sm text-muted">
              {{ script.description }}
            </dd>
          </div>
        </dl>
      </div>

      <CodePanel class="min-w-0 lg:shrink-0 lg:basis-[520px]" />
    </div>
  </UContainer>
</template>
