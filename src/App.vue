<script setup lang="ts">
import { ref } from "vue";
import example from "./ExampleTwo.vue";

const result = ref(0);

async function fetchSum({ n1, n2 }: { n1: number; n2: number }) {
  const url =
    "/sum?" +
    new URLSearchParams({
      n1: n1.toString(),
      n2: n2.toString(),
    });
  const data = await window.fetch(url);
  result.value = await data.json();
}
</script>

<template>
  <div>
    <h1>hello world!</h1>
  </div>
  <example :result="result" @calculate="fetchSum" />
</template>

<style scoped></style>
