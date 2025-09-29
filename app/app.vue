<template>
  <main class="min-h-screen bg-slate-950 text-slate-100 p-6 grid place-items-center">
    <CardArticle
      title="Boule de feu"
      description="Lance une boule de feu et explose à l'impact bla, bla,bla,bla,bla,bla,bla,bla,bla,bla,"
      image=/fireball.png
      cta="Choisir"
      href="/about"
      effactLabel="3d8 de feu dans zone de 10 feets                        rrr"
      effactVariant="outline"
    />
  </main>
</template>

<script setup>
import CardArticle from '~/components/CardArticle3.vue'
</script>