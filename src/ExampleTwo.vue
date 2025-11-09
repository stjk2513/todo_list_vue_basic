<script lang="ts" setup>
import { ref, watchEffect } from "vue";

const n1 = ref(0);
const n2 = ref(0);
const result = ref(0);

watchEffect(async () => {
  const url =
    "/sum" +
    new URLSearchParams({ n1: n1.value.toString(), n2: n2.value.toString() });
  const data = await window.fetch(url);
  result.value = await data.json();
});
</script>

<template>
  <input v-model.number="n1" />
  <input v-model.number="n2" />
  <div>{{ n1 }} + {{ n2 }} is {{ result }}.</div>
</template>
