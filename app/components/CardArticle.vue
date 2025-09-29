<template>
  <article
    class="relative max-w-sm rounded-2xl overflow-hidden bg-slate-900 text-slate-100 ring-1 ring-slate-800 shadow-lg"
  >
    <!-- Image (option: props.image ou fallback) -->
    <NuxtLink :to="props.href" class="block group">
      <img src="/fireball.png" alt="fireball" class="h-48 w-full object-cover" />
    </NuxtLink>

    <!-- Body -->
    <div class="p-6">
      <h3 class="text-2xl font-extrabold leading-tight">
        <NuxtLink :to="props.href" class="hover:underline decoration-slate-400">
          {{ props.title }}
        </NuxtLink>
      </h3>

      <p class="mt-2 text-slate-300">
        {{ props.description }}
      </p>

      <div class="mt-5">
        <NuxtLink
          :to="props.href"
          class="inline-flex items-center gap-2 rounded-xl px-4 py-2 font-medium
                 bg-sky-500 hover:bg-sky-400 active:bg-sky-600
                 text-slate-900 transition-colors"
        >
          {{ props.cta }}
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" class="w-4 h-4" fill="currentColor" aria-hidden="true">
            <path d="M13.5 4.5a1.5 1.5 0 0 1 3 0v9.379l2.44-2.44a1.5 1.5 0 1 1 2.12 2.122l-5.006 5.006a1.5 1.5 0 0 1-2.121 0L8.927 13.56a1.5 1.5 0 1 1 2.121-2.122l2.452 2.452V4.5Z"/>
          </svg>
        </NuxtLink>
      </div>
    </div>

    <!-- effact_label (bottom-right pill) -->
    <span
      v-if="props.effactLabel"
      :class="badgeClass"
      role="status"
      :aria-label="`Label: ${props.effactLabel}`"
      class="absolute bottom-4 right-4 select-none"
    >
      {{ props.effactLabel }}
    </span>
  </article>
</template>

<script setup lang="ts">
import { computed } from 'vue'

import cardImg from 'C:\Users\Utilisateur\Desktop\Test Tailwind\mon-app\public\fireball.png'

const props = withDefaults(defineProps<{
  title: string
  description?: string
  image?: string
  imageAlt?: string
  href?: string
  cta?: string
  effactLabel?: string
  effactVariant?: 'primary' | 'light' | 'outline'
}>(), {
  description: '',
  imageAlt: 'Card image',
  href: '#',
  cta: 'Read more',
  effactVariant: 'primary'
})

const badgeClass = computed(() => {
  const base = 'inline-flex items-center gap-2 px-3 py-1 text-sm font-semibold rounded-full shadow-sm transition-opacity'
  const variants: Record<string, string> = {
    primary: 'bg-sky-500 text-white',
    light: 'bg-white/90 text-slate-900',
    outline: 'bg-transparent text-white ring-1 ring-white/20'
  }
  return `${base} ${variants[props.effactVariant || 'primary']}`
})
</script>
