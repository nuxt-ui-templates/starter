<script setup lang="ts">
const KEYWORD = 'text-(--code-keyword)'
const FUNCTION = 'text-(--code-function)'
const ATTRIBUTE = 'text-(--code-attribute)'
const STRING = 'text-(--code-string)'

const appConfig = useAppConfig()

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
    { tokens: [{ text: '      neutral: ' }, { text: `'${appConfig.ui.colors.neutral}'`, class: STRING }] },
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
    { tokens: [{ text: '    ' }, { text: 'size', class: ATTRIBUTE }, { text: '=' }, { text: '"xl"', class: STRING }] },
    { tokens: [{ text: '  />' }] },
    { tokens: [{ text: '</' }, { text: 'template', class: KEYWORD }, { text: '>' }] }
  ]
}))
</script>

<template>
  <div>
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
        /* The bottom border is drawn by the trigger until Reka UI mounts the
           indicator, so match the indicator's size and offset here or it
           jumps on hydration. */
        trigger: 'h-11 grow-0 px-2.5 lg:px-3 gap-1.5 lg:gap-2 rounded-none font-mono text-xs lg:text-[13px] data-[state=active]:text-highlighted in-[[data-slot=list]:not(:has([data-slot=indicator]))]:data-[state=active]:after:h-0.5 in-[[data-slot=list]:not(:has([data-slot=indicator]))]:data-[state=active]:after:bottom-0',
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
          class="py-4 lg:py-6 overflow-x-auto font-mono text-[11.5px]/[22px] lg:text-[15px]/7 text-default"
        >
          <div
            v-for="(line, index) in snippets[file.slot]"
            :key="index"
            class="px-3.5 lg:px-5 whitespace-pre"
            :class="line.highlight && 'bg-(--code-highlight)'"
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
</template>
