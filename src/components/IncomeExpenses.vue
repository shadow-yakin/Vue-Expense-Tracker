<template>
  <div class="inc-exp-container">
    <div>
      <h4 class="income">Доход</h4>
      <p id="money-plus" class="money plus">+{{income}}</p>
    </div>
    <div>
      <h4 class="expense">Расход</h4>
      <p id="money-minus" class="money minus">{{expenses}}</p>
    </div>
  </div>
</template>

<script setup>
import { defineProps } from 'vue';

const props = defineProps({
  income: {
    type: Number,
    required: true
  },
  expenses: {
    type: Number,
    required: true
  }
})  
</script>

<style scoped>
.income {
  text-transform: capitalize;
  color: #2ecc71;
  font-size: 1.4rem;
}
.expense {
  text-transform: capitalize;
  color: #c0392b;
  font-size: 1.4rem;
}
</style>