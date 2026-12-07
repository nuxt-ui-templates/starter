<script setup lang="ts">
useHead({
  meta: [
    { name: 'viewport', content: 'width=device-width, initial-scale=1' }
  ],
  link: [
    { rel: 'icon', href: '/favicon.ico' }
  ],
  htmlAttrs: {
    lang: 'en'
  }
})

const title = 'Nuxt Starter Template'
const description = 'A clean slate for your next Nuxt app. Everything you need to start, nothing you\'ll delete. Nuxt UI, Tailwind CSS, TypeScript and ESLint, configured and ready to go.'

useSeoMeta({
  title,
  description,
  ogTitle: title,
  ogDescription: description,
  ogImage: 'https://ui.nuxt.com/assets/templates/nuxt/starter-light.png',
  twitterCard: 'summary_large_image'
})

const links = [{
  label: 'Docs',
  to: 'https://ui.nuxt.com/docs/getting-started',
  target: '_blank' as const
}, {
  label: 'Components',
  to: 'https://ui.nuxt.com/docs/components',
  target: '_blank' as const
}, {
  label: 'Templates',
  to: 'https://ui.nuxt.com/templates',
  target: '_blank' as const
}]
</script>

<template>
  <UApp>
    <div class="flex flex-col min-h-screen">
      <UHeader :ui="{ root: 'border-transparent' }">
        <template #left>
          <NuxtLink
            to="/"
            class="focus-visible:outline-3 outline-primary/25 rounded-md p-1 -ms-1"
          >
            <AppLogo class="w-auto h-6 shrink-0" />
          </NuxtLink>

          <TemplateMenu />
        </template>

        <template #right>
          <UButton
            v-for="link in links"
            :key="link.label"
            :to="link.to"
            :label="link.label"
            :target="link.target"
            color="neutral"
            variant="ghost"
            class="hidden lg:inline-flex font-medium text-muted hover:text-highlighted"
          />

          <USeparator
            orientation="vertical"
            class="hidden lg:block h-5 mx-2"
          />

          <UButton
            to="https://github.com/nuxt-ui-templates/starter"
            target="_blank"
            icon="i-simple-icons-github"
            aria-label="GitHub"
            color="neutral"
            variant="ghost"
          />

          <UColorModeButton />
        </template>

        <template #body>
          <UNavigationMenu
            :items="links"
            orientation="vertical"
            class="-mx-2.5"
          />
        </template>
      </UHeader>

      <UMain class="flex-1 flex items-center min-h-0">
        <NuxtPage />
      </UMain>

      <UFooter :ui="{ root: 'border-t border-muted', container: 'py-4 lg:py-4' }">
        <template #left>
          <p class="text-[13px] text-dimmed">
            Get started by editing
            <code class="font-mono text-xs text-toned">app/pages/index.vue</code>
          </p>
        </template>

        <template #right>
          <p class="hidden lg:block text-[13px] text-dimmed">
            Built with
            <NuxtLink
              to="https://ui.nuxt.com"
              target="_blank"
              class="font-medium text-toned"
            >
              Nuxt UI
            </NuxtLink>
            · © {{ new Date().getFullYear() }}
          </p>
        </template>
      </UFooter>
    </div>
  </UApp>
</template>
