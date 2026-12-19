<script setup>
let props = defineProps(['tabs'])
let currentTab = defineModel()
</script>




<template>
  <nav class="toggle">
    <button
      class="button toggle-button"
      v-for="curTab in props.tabs"
      :key="curTab.value"
      @click="currentTab = curTab.value"
      :class="{ active: currentTab === curTab.value }"
    >
      {{ curTab.name }}
    </button>
  </nav>
</template>

<style scoped>
.toggle {
  padding: 12px 0;
}
.toggle-button:not(:last-child) {
  border-right: none;
}
.toggle-button:first-child {
  border-radius: 24px 0 0 24px;
  padding-left: 12px;
}
.toggle-button:last-child {
  border-radius: 0 24px 24px 0;
  padding-right: 12px;
}
.toggle-button.active {
  background-color: black;
  color: whitesmoke;
}
</style>