<script setup>
import { ref } from 'vue'
let props = defineProps(['barData', 'maxData', 'title'])
const settings = ref(JSON.parse(localStorage.getItem('settings')))
</script>
<template>
  <div>
    <h3>{{ title }}</h3>
    <div class="bar--cobtainer">
      <div
        v-for="day in props.barData"
        :key="day.date"
        class="bar--elem"
        :style="{ height: (day.smoked / (props.maxData || 1)) * 100 + '%' }"
        :class="{
          'bar--danger': day.smoked >= settings.limit,
          'bar--super': day.smoked <= settings.target,
        }"
      >
        {{ day.smoked }}
      </div>
    </div>
  </div>
</template>

<style scoped>
.bar--cobtainer {
  display: flex;
  align-items: flex-end;
  /* justify-content: safe flex-end; */
  gap: 0 12px;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  width: 300px;
  aspect-ratio: 3 / 2;
  padding: 6px;
  padding-bottom: 0;
  border-left: 2px solid #000000;
  border-bottom: 2px solid #000000;
}
.bar--elem {
  width: 30px;
  display: block;
  background: #00000067;
  color: #000000;
  text-align: center;
  font-size: 14px;
  flex-shrink: 0;
}
.bar--danger {
  background: #ff010167;
  color: #ff0000;
}
.bar--super {
  background: #43c71b67;
  color: #2dc928;
}
</style>