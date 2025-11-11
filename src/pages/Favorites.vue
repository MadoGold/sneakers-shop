<script setup>
import axios from 'axios'
import { onMounted, ref } from 'vue'

import CardList from '@/components/CardList.vue'

const favorites = ref([])

onMounted(async () => {
  try {
    const { data } = await axios.get(
      `https://00cd260b70c18bd7.mokky.dev/favorites?_relations=items`,
    )
    favorites.value = data.map((obj) => obj.item)
  } catch (err) {
    console.log(err)
  }
})
</script>

<template>
  <h2 class="text-3xl font-bold mb-8">Мои закладки</h2>
  <div class="mt-10">
    <CardList :items="favorites" is-favorites />
  </div>
</template>
