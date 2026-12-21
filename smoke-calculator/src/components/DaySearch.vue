<script setup>
import { defineProps, computed, ref, reactive, defineEmits } from 'vue'
const props = defineProps(['data', 'smokedPerDay'])
defineEmits(['saveDay'])

// const smokedPerDay = computed(() =>
//   Object.entries(props.data).map(([date, list]) => ({
//     date,
//     smoked: list
//       .filter((item) => item.isChecked)
//       .map((item, i) => {
//         item.interval =
//           i === 0
//             ? '-'
//             : props.smokedPerDay.find((item) => item.date === date).formatedInterval[i - 1]
//         return item
//       }),
//     planned: list.length,
//   }))
// )

const curDay = computed(
  () => props.smokedPerDay.find((data) => data.date === pickerDate.value) || {}
)

const curData = computed(() =>
  (curDay.value?.smokedArr ?? []).map((item, i) => ({
    ...item,
    interval: i === 0 ? '-' : curDay.value.formatedInterval[i - 1],
  }))
)

// const curData = computed(
//   () => smokedPerDay.value.find((data) => pickerDate.value === data.date)?.smoked
// )

const pickerDate = ref(new Date().toLocaleDateString('sv-SE'))
const dateLimit = ref(new Date().toLocaleDateString('sv-SE'))

const settings = JSON.parse(localStorage.getItem('settings'))

const dataArr = ref([])
const isFieldError = ref(false)

const sigModel = reactive({
  time: null,
  isChecked: true,
})

const isDayEdit = ref(false)

function addSlot() {
  if (!sigModel.time || dataArr.value.find((sigaret) => sigaret.time === sigModel.time)) {
    isFieldError.value = true
    return
  }
  isFieldError.value = false
  dataArr.value.push({ ...sigModel })
  sigModel.time = null
  dataArr.value.sort((a, b) => a.time.localeCompare(b.time))
}
function removeSlot(time) {
  dataArr.value = dataArr.value.filter((sigaret) => sigaret.time !== time)
}
</script>

<template>
  <div class="container">
    <input type="date" v-model="pickerDate" :max="dateLimit" class="input" name="datepicker" />
    <table>
      <tbody>
        <tr v-for="sigaret in curData" :key="sigaret.time" class="row">
          <td>{{ sigaret.time }}</td>
          <td>{{ sigaret.isChecked ? 'Випалено' : 'Не випалено' }}</td>
          <td>{{ sigaret.interval }}</td>
        </tr>
        <tr>
          <td colspan="3" :class="{ unbordered: curData?.length === 0 || !curData }">
            Усього випалено:
            {{ curData?.length ?? 0 }}
            шт.
          </td>
        </tr>
        <tr>
          <td colspan="3" :class="{ unbordered: curData?.length === 0 || !curData }">
            Максимільний інтервал дня:
            {{ curDay.maxInterval || 'Н/Д' }}
          </td>
        </tr>
        <tr>
          <td colspan="3" :class="{ unbordered: curData?.length === 0 || !curData }">
            Мінімальний інтервал дня:
            {{ curDay.minInterval || 'Н/Д' }}
          </td>
        </tr>
        <tr>
          <td colspan="3" :class="{ unbordered: curData?.length === 0 || !curData }">
            Середній інтервал дня:
            {{ curDay.middleDayInterval || 'Н/Д' }}
          </td>
        </tr>
      </tbody>
    </table>

    <button class="edit-opener button" @click="isDayEdit = true" v-if="pickerDate < dateLimit">
      Редагувати день
    </button>

    <div class="data-editor" v-if="isDayEdit">
      <div class="editor-wrapper">
        <button aria-label="Зачинити" @click="isDayEdit = false" class="close-button">X</button>
        <h2>Редагування дня</h2>
        <div class="slot-choose">
          <label class="slot-label"
            >Обрати слот:
            <input
              type="time"
              list="timeslots"
              placeholder="08:00"
              v-model="sigModel.time"
              class="input"
              :class="{ 'field--error': isFieldError }"
              @input="isFieldError = false"
          /></label>
          <datalist name="slotlist" id="timeslots">
            <option :value="slot" v-for="slot in settings.selectedSlots" :key="slot">
              {{ slot }}
            </option>
          </datalist>
          <button @click="addSlot" :disabled="!sigModel.time" class="button">Додати</button>
        </div>
        <table class="edit-table">
          <tbody>
            <tr v-for="sigaret in dataArr" :key="sigaret.time" class="row">
              <td>{{ sigaret.time }}</td>
              <td>{{ sigaret.isChecked ? 'Випалено' : 'Не випалено' }}</td>
              <td class="remove-cell">
                <button
                  @click="removeSlot(sigaret.time)"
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
              </td>
            </tr>
          </tbody>
        </table>
        <button
          @click="$emit('saveDay', pickerDate, dataArr), (dataArr.length = 0), (isDayEdit = false)"
          :disabled="dataArr.length === 0"
          class="button"
        >
          Додати до дня
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.edit-opener {
  margin-top: var(--standart-gap);
}
.card-label {
  margin-top: var(--standart-gap);
}
.data-editor {
  position: fixed;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
  background: #000000ba;
  display: flex;
  justify-content: center;
  align-items: center;
}
.editor-wrapper {
  background: #ffffff;
  padding: calc(2 * var(--standart-gap));
  width: 360px;
  border-radius: 12px;
  position: relative;
}
.slot-choose {
  display: flex;
  align-items: center;
  gap: 12px;
  margin: var(--standart-gap) 0;
}
.slot-label {
  display: flex;
  align-items: center;
  gap: 12px;
}

.slot-choose .input {
  margin: 0;
}
.button {
  border-radius: 9px;
  padding: var(--standart-gap);
}
.button--remove {
  padding: calc(var(--standart-gap) / 3);
}
.remove-cell {
  text-align: center;
}
.edit-table td {
  padding-top: 0;
  padding-bottom: 0;
}
.edit-table {
  margin-bottom: var(--standart-gap);
}

.field--error {
  border-color: var(--error-border);
  color: var(--error-text-color);
}
.close-button {
  position: absolute;
  right: 2px;
  top: 2px;
  border: 0;
  padding: calc(3 * var(--standart-gap) / 4);
  background: 0;
  font-size: 17px;
  cursor: pointer;
}
</style>