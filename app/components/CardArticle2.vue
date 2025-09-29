<template>
  <article class="relative max-w-sm rounded-2xl overflow-hidden bg-slate-900 text-slate-100 ring-1 ring-slate-800 shadow-lg flex flex-col h-[520px]">
    <!-- Image -->
    <NuxtLink :to="props.href" class="block group">
      <img
        :src="props.image || '/images/card.jpg'"
        :alt="props.imageAlt"
        class="h-48 w-full object-cover transition-transform duration-300 group-hover:scale-[1.02]"
        loading="lazy"
      />
    </NuxtLink>

    <!-- Body: prend l'espace restant -->
    <div class="p-6 flex-1 overflow-hidden">
      <h3 class="text-2xl font-extrabold leading-tight">
        <NuxtLink :to="props.href" class="hover:underline decoration-slate-400">
          {{ props.title }}
        </NuxtLink>
      </h3>

      <p class="mt-3 text-slate-300 line-clamp-6 overflow-hidden">
        {{ props.description }}
      </p>
    </div>

    <!-- Footer (réservé au bouton + badge) -->
    <footer class="px-6 py-4 border-t border-slate-800 bg-gradient-to-t from-transparent to-transparent relative">
      <div class="flex items-center justify-between gap-4">
        <!-- Left slot (meta ou vide) -->
        <div class="text-sm text-slate-400">
          <slot name="meta"></slot>
        </div>

        <!-- Right group: badge (wrapping) + button -->
        <div class="flex items-center gap-3">
          <!-- Badge : max width pour ne pas déborder, texte se wrap -->
          <span
            v-if="props.effactLabel"
            :class="badgeClass"
            role="status"
            :aria-label="`Label: ${props.effactLabel}`"
            class="max-w-[42%] break-words whitespace-normal"
          >
            {{ props.effactLabel }}
          </span>

          <!-- Action button -->
          <div class="relative" ref="btnWrapper">
            <button
              @click="toggleMenu"
              :aria-expanded="isOpen"
              class="inline-flex items-center gap-2 rounded-xl px-4 py-2 font-medium bg-sky-500 hover:bg-sky-400 text-slate-900 focus:outline-none focus:ring-2 focus:ring-sky-400"
            >
              Actions
              <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true">
                <path fill-rule="evenodd" d="M5.23 7.21a.75.75 0 011.06.02L10 11.293l3.71-4.063a.75.75 0 011.1 1.02l-4.25 4.657a.75.75 0 01-1.1 0L5.25 8.27a.75.75 0 01-.02-1.06z" clip-rule="evenodd" />
              </svg>
            </button>

            <!-- Dropdown menu (s'affiche à l'intérieur de la carte, au-dessus du footer) -->
            <div
              v-if="isOpen"
              ref="menu"
              class="absolute right-0 bottom-full mb-3 w-56 bg-slate-800 text-slate-100 rounded-lg shadow-lg ring-1 ring-slate-700 overflow-hidden z-40"
            >
              <ul class="py-2">
                <li>
                  <button
                    @click="onWrite(false)"
                    class="w-full text-left px-4 py-2 hover:bg-slate-700"
                  >
                    Écrire dans le grimoire
                  </button>
                </li>
                <li>
                  <button
                    @click="onWrite(true)"
                    class="w-full text-left px-4 py-2 hover:bg-slate-700"
                  >
                    Écrire et préparer
                  </button>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </footer>
  </article>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'
import { useNuxtApp } from '#app'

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

// dropdown state
const isOpen = ref(false)
const btnWrapper = ref<HTMLElement | null>(null)
const menu = ref<HTMLElement | null>(null)

function toggleMenu() {
  isOpen.value = !isOpen.value
}

// ferme si click en dehors
function handleClickOutside(e: MouseEvent) {
  const target = e.target as Node
  if (!btnWrapper.value) return
  if (!btnWrapper.value.contains(target)) {
    isOpen.value = false
  }
}

onMounted(() => {
  document.addEventListener('click', handleClickOutside)
})
onBeforeUnmount(() => {
  document.removeEventListener('click', handleClickOutside)
})

// badge variants
const badgeClass = computed(() => {
  const base = 'inline-flex items-center gap-2 px-3 py-1 text-sm font-semibold rounded-full shadow-sm transition-opacity'
  const variants: Record<string, string> = {
    primary: 'bg-sky-500 text-white',
    light: 'bg-white/90 text-slate-900',
    outline: 'bg-transparent text-white ring-1 ring-white/20'
  }
  return `${base} ${variants[props.effactVariant || 'primary']}`
})

// actions (émets ou exécute)
const nuxtApp = useNuxtApp()
function onWrite(prepare: boolean) {
  isOpen.value = false
  // Par défaut on émet des events custom et on log
  // Si tu veux gérer dans la page parent, écoute 'write' et 'write-prepare'
  const eventName = prepare ? 'write-prepare' : 'write'
  // émet vers l'app (exemple) — ou remplace par emit si utilisé en component local
  nuxtApp.$emit?.(eventName, { title: props.title, prepare })
  // fallback : console / alert
  console.log(`${eventName} →`, { title: props.title, prepare })
  // tu peux remplacer la ligne ci-dessous par ta logique réelle
  // alert(`${prepare ? 'Écrire et préparer' : 'Écrire'} : ${props.title}`)
}
</script>
