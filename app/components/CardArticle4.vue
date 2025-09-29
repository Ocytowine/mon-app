<template>
  <div :class="cardClass" role="group" aria-label="Card article">
    <header class="px-4 pt-4">
      <slot name="header">
        <h3 class="text-lg font-semibold">Titre</h3>
      </slot>
    </header>

    <div class="px-4 py-3 flex-1">
      <slot>
        Contenu de la card...
      </slot>
    </div>

    <footer class="px-4 pb-4">
      <slot name="footer">
        <div class="text-right text-sm text-gray-500">Pied de card</div>
      </slot>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

/*
  Minimal : on attend une prop `selected` (string).
  - si selected === FIRST_CHOICE  -> contour VERT
  - si selected === SECOND_CHOICE -> contour BLEU
  - sinon -> pas de contour coloré (border-transparent)
 
  Les valeurs FIRST_CHOICE et SECOND_CHOICE correspondent aux deux choix que tu as déjà.
  Par défaut je mets 'write' (1er) et 'write-prepare' (2e) comme dans ton usage précédent.
  Si tes valeurs réelles sont différentes, remplace simplement les constantes ci-dessous.
*/

const props = defineProps({
  selected: { type: String, default: 'Actions' },
  // si tu veux changer largeur/hauteur, modifie ces defaults
  width: { type: String, default: 'w-[360px]' },
  height: { type: String, default: 'h-[460px]' }
})

// <-- Modifie ces constantes seulement si tes "keys" diffèrent.
const FIRST_CHOICE = 'write'           // 1er choix -> VERT
const SECOND_CHOICE = 'write-prepare'  // 2e choix -> BLEU

const selectedValue = computed(() => (props.selected ?? 'Actions').trim())

const cardClass = computed(() => {
  const base = `${props.width} ${props.height} rounded-2xl overflow-hidden flex flex-col transform-gpu transition-transform duration-300 border-2 border-transparent bg-white`
  const hoverEffect = 'hover:-translate-y-2 hover:scale-[1.01]'

  // highlight minimal: vert pour 1er choix, bleu pour 2e, sinon transparent
  let highlight = 'border-transparent'
  if (selectedValue.value === FIRST_CHOICE) {
    highlight = 'border-emerald-500 ring-4 ring-emerald-200/30 shadow-[0_12px_30px_rgba(52,211,153,0.08)]'
  } else if (selectedValue.value === SECOND_CHOICE) {
    highlight = 'border-sky-500 ring-4 ring-sky-200/40 shadow-[0_18px_60px_rgba(59,130,246,0.16)]'
  }

  return `${base} ${hoverEffect} ${highlight}`
})
</script>

<style scoped>
/* Rien d'autre nécessaire : Tailwind gère le style */
</style>
