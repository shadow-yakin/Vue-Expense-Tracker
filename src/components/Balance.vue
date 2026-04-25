<template>
  <h4>Мой Баланс</h4>
  <h1 id="balance">{{total}}</h1>
</template>

<script setup>
import { defineProps } from 'vue';

const props = defineProps({
  total: {
    type: Number,
    required: true,
  }
});
</script>

<style scoped>
h4 {
  text-transform: capitalize;
  font-size: 1.7rem;
  /* color: #5f5d5d; */
}
</style>