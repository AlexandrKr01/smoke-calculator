<script setup>
import { ref } from 'vue'
const settings = defineModel()

const isModalOpen = ref(false)

const temp = ref({ selectedSlots: [] })

function saveSettings() {
  const next = { ...temp.value, areSetingsInited: true, isFirstOpen: false }
  next.selectedSlots = temp.value.selectedSlots
  next.daySlots = settings.value.daySlots
  if (!(next.limit && next.target)) {
    return
  }
  settings.value = next
  localStorage.setItem('settings', JSON.stringify(next))
  isModalOpen.value = false
}

function settingsOpen() {
  Object.assign(temp.value, settings.value)
  settings.value.areSetingsInited = false
  isModalOpen.value = true
}
function settingsClose() {
  settings.value.areSetingsInited = true
  isModalOpen.value = false
}

function validateSettings() {
  temp.value.limit = Math.max(Number(temp.value.limit) || 0, 0)
  const maxTarget = Math.max(temp.value.limit - 1, 0)
  temp.value.target = Math.min(Math.max(Number(temp.value.target) || 0, 0), maxTarget)
}
</script>

<template>
  <div>
    <div v-if="!isModalOpen && !settings.isFirstOpen">
      <button
        class="button button--danger settings-button"
        @click="settingsOpen"
        aria-label="Налаштування"
      >
        <svg
          width="16"
          height="16"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
        >
          <circle cx="12" cy="12" r="3"></circle>
          <path
            d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"
          ></path>
        </svg>
      </button>
    </div>
    <div v-else class="settings-container">
      <label
        >Денний ліміт:<input
          type="number"
          name="limit"
          v-model="temp.limit"
          @input="validateSettings"
      /></label>
      <label
        >Мета за день:<input
          type="number"
          name="target"
          v-model="temp.target"
          @input="validateSettings"
      /></label>
      <p>Часові слоти</p>
      <div class="slots-container">
        <div v-for="(slot, index) in settings.daySlots" :key="slot + index" class="slots">
          <label class="slots-label">
            <input
              type="checkbox"
              v-model="temp.selectedSlots"
              name="selectedSlots"
              :value="slot"
              class="slots-input"
            />
          </label>
          <span>{{ slot }}</span>
        </div>
      </div>

      <div class="button-group">
        <button class="button" @click="saveSettings">Зберегти</button>
        <button
          class="button button--danger"
          @click="settingsClose"
          :disabled="settings.isFirstOpen"
        >
          Відмінити
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.settings-container {
  border: 2px solid #000000;
  padding: 12px;
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  width: 320px;
  margin: 0 auto;
}
label {
  display: flex;
  flex-direction: column;
  width: 100%;
}
button {
  margin: 6px 0;
  border-radius: 8px;
}
.button:focus-visible {
  outline: 1px solid #000000;
  outline-offset: 2px;
}
.settings-button:focus-visible {
  outline: 1px solid #e91256;
  outline-offset: 2px;
}
.button-group {
  display: flex;
  flex-direction: column;
  margin-top: 10px;
}
.settings-button {
  padding: 6px;
  display: flex;
}
.slots-container {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
.slots {
  display: flex;
  flex-direction: row;
  align-items: center;
  margin-bottom: var(--standart-gap);
  width: 30%;
  justify-content: space-around;
}

.slots-label input {
  position: absolute;
  opacity: 0;
}

.slots-label {
  position: relative;
  display: block;
  width: 27px;
  aspect-ratio: 1;
  border-radius: 5px;
  border: 3px solid #000000;
  margin: 0 8px;
}

.slots-label:has(.slots-input:checked) {
  background: #000000;
  padding: 3px;
  background-clip: content-box;
}
.slots-label:has(.slots-input:focus-visible) {
  outline: 1px solid #000000;
  outline-offset: 2px;
}
</style>