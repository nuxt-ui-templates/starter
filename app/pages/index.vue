<script setup lang="ts">
const KEYWORD = 'text-[var(--code-keyword)]'
const FUNCTION = 'text-[var(--code-function)]'
const ATTRIBUTE = 'text-[var(--code-attribute)]'
const STRING = 'text-[var(--code-string)]'

const appConfig = useAppConfig()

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

const files = [{
  label: 'app.config.ts',
  value: 'config',
  slot: 'config' as const,
  tag: 'TS',
  tagColor: 'var(--file-typescript)'
}, {
  label: 'index.vue',
  value: 'page',
  slot: 'page' as const,
  tag: 'V',
  tagColor: 'var(--file-vue)'
}]

const snippets = computed(() => ({
  config: [
    { tokens: [{ text: 'export default', class: KEYWORD }, { text: ' ' }, { text: 'defineAppConfig', class: FUNCTION }, { text: '({' }] },
    { tokens: [{ text: '  ui: {' }] },
    { tokens: [{ text: '    colors: {' }] },
    { tokens: [{ text: '      primary: ' }, { text: `'${appConfig.ui.colors.primary}'`, class: 'text-primary' }, { text: ',' }], highlight: true },
    { tokens: [{ text: '      neutral: ' }, { text: '\'zinc\'', class: STRING }] },
    { tokens: [{ text: '    }' }] },
    { tokens: [{ text: '  }' }] },
    { tokens: [{ text: '})' }] }
  ],
  page: [
    { tokens: [{ text: '<' }, { text: 'template', class: KEYWORD }, { text: '>' }] },
    { tokens: [{ text: '  <' }, { text: 'UButton', class: FUNCTION }] },
    { tokens: [{ text: '    ' }, { text: 'label', class: ATTRIBUTE }, { text: '=' }, { text: '"Get started"', class: STRING }] },
    { tokens: [{ text: '    ' }, { text: 'color', class: ATTRIBUTE }, { text: '=' }, { text: '"primary"', class: 'text-primary' }], highlight: true },
    { tokens: [{ text: '    ' }, { text: 'trailing-icon', class: ATTRIBUTE }, { text: '=' }, { text: '"i-lucide-arrow-right"', class: STRING }] },
    { tokens: [{ text: '  />' }] },
    { tokens: [{ text: '</' }, { text: 'template', class: KEYWORD }, { text: '>' }] },
    { tokens: [{ text: ' ' }] }
  ]
}))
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

      <div class="min-w-0 lg:shrink-0 lg:basis-[520px]">
        <UTabs
          :items="files"
          default-value="config"
          :unmount-on-hide="false"
          variant="link"
          size="sm"
          :ui="{
            root: 'gap-0 border border-default rounded-xl bg-default overflow-hidden shadow-2xl shadow-black/5 dark:shadow-black/40',
            list: 'px-1.5 lg:px-3 py-0 h-11 bg-muted border-muted',
            indicator: 'h-0.5 -bottom-px rounded-none',
            trigger: 'h-11 grow-0 px-2.5 lg:px-3 gap-1.5 lg:gap-2 rounded-none font-mono text-xs lg:text-[13px] data-[state=active]:text-highlighted',
            content: 'w-full rounded-none focus-visible:-outline-offset-3'
          }"
        >
          <template #leading="{ item }">
            <span
              aria-hidden="true"
              class="font-sans text-[10px] font-bold"
              :style="{ color: item.tagColor }"
            >{{ item.tag }}</span>
          </template>

          <template #list-trailing>
            <ColorPicker class="hidden lg:flex ms-auto" />
          </template>

          <template
            v-for="file in files"
            :key="file.value"
            #[file.slot]
          >
            <div
              :aria-label="file.label"
              class="py-4 lg:py-6 overflow-x-auto font-mono text-[11.5px]/[22px] lg:text-[15px]/7 text-default"
            >
              <div
                v-for="(line, index) in snippets[file.slot]"
                :key="index"
                class="px-3.5 lg:px-5 whitespace-pre"
                :class="line.highlight && 'bg-[var(--code-highlight)]'"
              >
                <span
                  class="inline-block w-[22px] lg:w-7"
                  :class="line.highlight ? 'text-muted' : 'text-dimmed'"
                >{{ index + 1 }}</span><span
                  v-for="(token, tokenIndex) in line.tokens"
                  :key="tokenIndex"
                  :class="token.class"
                >{{ token.text }}</span>
              </div>
            </div>
          </template>
        </UTabs>

        <div class="flex lg:hidden items-center justify-between mt-3 px-1">
          <span class="text-[13px] font-medium text-muted">Primary color</span>

          <ColorPicker />
        </div>
      </div>
    </div>
  </UContainer>
</template>
