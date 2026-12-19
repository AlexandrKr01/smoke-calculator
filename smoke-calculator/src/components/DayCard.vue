<script setup>
const props = defineProps(['data', 'checkedFields', 'isDanger', 'isInTarget'])
defineEmits(['deleteCheckbox', 'addCheckbox', 'changeCheckBox'])

function setTime(timeString) {
  let now = new Date()
  let [hour, minute] = timeString.split(':')
  now.setHours(Number(hour))
  now.setMinutes(Number(minute))
  let formater = new Intl.DateTimeFormat('uk-UA', {
    dateStyle: 'full',
    timeStyle: 'short',
  }).format(now)

  return formater
}

function getCurTime() {
  let now = new Date()
  let hour = String(now.getHours()).padStart(2, '0')
  let minute = String(now.getMinutes()).padStart(2, '0')
  return `${hour}:${minute}`
}
</script>

<template>
  <div>
    <h2>Випалено сигарет: {{ props.checkedFields.length }} шт.</h2>
    <div class="card-container">
      <div
        v-for="field in props.data"
        class="card"
        :key="field.time"
        :class="{ danger: isDanger, targt: isInTarget }"
      >
        <div>
          <h3>{{ field.time }}</h3>
          <label class="card-label">
            <input
              type="checkbox"
              v-model="field.isChecked"
              @change="$emit('changeCheckBox')"
              class="card-checkbox"
          /></label>
          <p>{{ setTime(field.time) }}</p>
        </div>
        <div class="controlls">
          <button
            @click="$emit('deleteCheckbox', field.time)"
            :disabled="field.isChecked"
            class="button--remove button"
            aria-label="Видалити"
          >
            <svg
              xmlns="http://www.w3.org/2000/svg"
              fill="currentColor"
              width="24px"
              height="24px"
              viewBox="0 0 1024 1024"
              aria-hidden="true"
              focusable="false"
            >
              <path
                d="M831.24 280.772c5.657 0 10.24-4.583 10.24-10.24v-83.528c0-5.657-4.583-10.24-10.24-10.24H194.558a10.238 10.238 0 00-10.24 10.24v83.528c0 5.657 4.583 10.24 10.24 10.24H831.24zm0 40.96H194.558c-28.278 0-51.2-22.922-51.2-51.2v-83.528c0-28.278 22.922-51.2 51.2-51.2H831.24c28.278 0 51.2 22.922 51.2 51.2v83.528c0 28.278-22.922 51.2-51.2 51.2z"
              />
              <path
                d="M806.809 304.688l-58.245 666.45c-.544 6.246-6.714 11.9-12.99 11.9H290.226c-6.276 0-12.447-5.654-12.99-11.893L218.99 304.688c-.985-11.268-10.917-19.604-22.185-18.619s-19.604 10.917-18.619 22.185l58.245 666.45c2.385 27.401 26.278 49.294 53.795 49.294h445.348c27.517 0 51.41-21.893 53.796-49.301l58.244-666.443c.985-11.268-7.351-21.201-18.619-22.185s-21.201 7.351-22.185 18.619zM422.02 155.082V51.3c0-5.726 4.601-10.342 10.24-10.342h161.28c5.639 0 10.24 4.617 10.24 10.342v103.782c0 11.311 9.169 20.48 20.48 20.48s20.48-9.169 20.48-20.48V51.3c0-28.316-22.908-51.302-51.2-51.302H432.26c-28.292 0-51.2 22.987-51.2 51.302v103.782c0 11.311 9.169 20.48 20.48 20.48s20.48-9.169 20.48-20.48z"
              />
              <path
                d="M496.004 410.821v460.964c0 11.311 9.169 20.48 20.48 20.48s20.48-9.169 20.48-20.48V410.821c0-11.311-9.169-20.48-20.48-20.48s-20.48 9.169-20.48 20.48zm-192.435 1.767l39.936 460.964c.976 11.269 10.903 19.612 22.171 18.636s19.612-10.903 18.636-22.171l-39.936-460.964c-.976-11.269-10.903-19.612-22.171-18.636s-19.612 10.903-18.636 22.171zm377.856-3.535l-39.936 460.964c-.976 11.269 7.367 21.195 18.636 22.171s21.195-7.367 22.171-18.636l39.936-460.964c.976-11.269-7.367-21.195-18.636-22.171s-21.195 7.367-22.171 18.636z"
              />
            </svg>
          </button>
          <span v-if="field.isChecked" class="status-text">Випалено</span>
        </div>
      </div>
    </div>
    <button class="button button--add" @click="$emit('addCheckbox', getCurTime())">+</button>
  </div>
</template> 
<style>
.card-container {
  display: flex;
  flex-wrap: wrap;
  gap: 0 24px;
}

.card {
  background: #00000011;
  padding: 16px 24px;
  margin: 12px 0;
  border-radius: 16px;
  border: 2px solid #000000;
  display: flex;
  justify-content: space-between;
  width: calc(50% - 12px);
}
.danger {
  background: rgba(255, 0, 0, 0.4);
  border-color: rgba(255, 0, 0, 0.8);
  color: #680b0b;
}

.targt {
  background: #43c71b67;
  border-color: #10410167;
  color: #2dc928;
}

.controlls {
  display: flex;
  flex-direction: row-reverse;
  position: relative;
  justify-content: center;
  align-items: center;
}
.card-checkbox {
  position: absolute;
  opacity: 0;
}

.card-label {
  position: relative;
  display: block;
  width: 27px;
  aspect-ratio: 1;
  border-radius: 5px;
  border: 3px solid #000000;
}

.card-label:has(.card-checkbox:checked) {
  background: #000000;
  padding: 3px;
  background-clip: content-box;
}
.card-label:has(.card-checkbox:focus-visible) {
  outline: 1px solid #000000;
  outline-offset: 3px;
}

.button {
  background: none;
  text-transform: uppercase;
  padding: 10px;
  color: #000000;
  font-weight: bold;
  border: 2px solid #000000;
  cursor: pointer;
  transition: 0.3s all linear;
}

.button:focus-visible {
  outline: 1px solid #000000;
  outline-offset: 2px;
}

.button:hover {
  background: #00000011;
}
.button:disabled {
  cursor: not-allowed;
  color: #6e6a6a;
  border-color: #6e6a6a;
  background: rgba(60, 60, 60, 0.12);
}

.button--remove {
  color: #e91256;
  border: none;
  background: none;
  padding: 0;
}

.button--remove:focus-visible {
  outline: 1px solid #e91256;
  outline-offset: 2px;
  border-radius: 5px;
}

.button--remove:disabled {
  border: none;
  background: none;
}

.button--danger {
  color: #e91256;
  border-color: #e91256;
  border-radius: 24px;
}
.button--danger:focus-visible {
  outline: 1px solid #e91256;
  outline-offset: 2px;
}
.button--add {
  font-size: 32px;
  font-weight: normal;
  width: 100%;
  border-radius: 16px;
  padding: 2px;
  line-height: 1em;
}
.button--add:focus-visible {
  outline: 1px solid #000000;
  outline-offset: 2px;
}

.status-text {
  padding-right: 12px;
}

@media screen and (max-width: 560px) {
  .card-container {
    display: block;
  }
  .card {
    width: 100%;
  }
}
</style>


