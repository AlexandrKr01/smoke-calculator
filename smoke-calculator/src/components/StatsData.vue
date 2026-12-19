<script setup>
import { computed } from 'vue'
import BarDiagram from './BarDiagram.vue'
import StatsTable from './StatsTable.vue'

const props = defineProps(['data'])

const dayVocablurary = {
  0: 'Нд.',
  1: 'Пн.',
  2: 'Вт.',
  3: 'Ср.',
  4: 'Чт.',
  5: 'Пт.',
  6: 'Сб.',
}
const smokedPerDay = computed(() =>
  Object.entries(props.data).map(([date, list]) => ({
    date,
    smoked: list.filter((item) => item.isChecked).length,
    planned: list.length,
    weekDay: dayVocablurary[new Date(date).getDay()],
  }))
)

const totalSmoked = computed(() => {
  return smokedPerDay.value.reduce((acc, day) => {
    acc += day.smoked
    return acc
  }, 0)
})

const lastWeek = computed(() => {
  return smokedPerDay.value.slice(-7)
})

const lastWeekSmoked = computed(() => {
  return lastWeek.value.reduce((acc, day) => {
    acc += day.smoked
    return acc
  }, 0)
})

const pastDays = computed(() => {
  let today = new Date().toLocaleDateString('sv-SE')
  return smokedPerDay.value.filter((day) => day.date !== today)
})

const maxSmoked = computed(() => {
  return pastDays.value.length ? Math.max(0, ...pastDays.value.map((d) => d.smoked)) : null
})

const minSmoked = computed(() => {
  return pastDays.value.length ? Math.min(...pastDays.value.map((d) => d.smoked)) : null
})

const middleSmoked = computed(() => {
  if (smokedPerDay.value.length === 0) return 0
  return Number((totalSmoked.value / smokedPerDay.value.length).toFixed(2))
})

const scopeMiddles = computed(() => {
  let smoked = 0
  let day = 1
  return pastDays.value.reduce((acc, item) => {
    let obj = {}
    obj.date = item.date
    smoked += item.smoked
    obj.middle = smoked / day++
    acc.push(obj)
    return acc
  }, [])
})

const weekSckopeMiddles = computed(() => convertDataToDisplay(scopeMiddles.value.slice(-7)))

const totalSckopeMiddles = computed(() => convertDataToDisplay(scopeMiddles.value))

function convertDataToDisplay(data) {
  return data.map((item) => ({ smoked: Number(item.middle.toFixed(2)), date: item.date }))
}
</script>
<template>
  <div class="container">
    <table>
      <tbody>
        <tr>
          <td>Всього випалено:</td>
          <td>{{ totalSmoked }} шт.</td>
        </tr>
        <tr>
          <td>В середньому:</td>
          <td>{{ middleSmoked }} шт.</td>
        </tr>
        <tr>
          <td>За останні 7 днів випалено:</td>
          <td>{{ lastWeekSmoked }} шт.</td>
        </tr>
        <tr>
          <td>В середньому за 7 днів випалено:</td>
          <td>{{ (lastWeekSmoked / 7).toFixed(2) }} шт.</td>
        </tr>
        <tr>
          <td>Максимально випалено:</td>
          <td>{{ maxSmoked }} шт.</td>
        </tr>
        <tr>
          <td>Мінімальний рекорд:</td>
          <td>{{ minSmoked }} шт.</td>
        </tr>
      </tbody>
    </table>

    <div class="data-container">
      <StatsTable :tableData="lastWeek" title="Останній тиждень" />
      <BarDiagram :barData="lastWeek" :maxData="maxSmoked" title="Останній тиждень - діаграма" />
      <BarDiagram :barData="weekSckopeMiddles" :maxData="9" title="Середнє за тиждень - діаграма" />
      <StatsTable :tableData="smokedPerDay" title="Весь час" />
      <BarDiagram :barData="smokedPerDay" :maxData="maxSmoked" title="Весь час - діаграма" />
      <BarDiagram
        :barData="totalSckopeMiddles"
        :maxData="9"
        title="Середнє за весь час - діаграма"
      />
    </div>
  </div>
</template>
<style scoped>
.data-container {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 20px;
}
@media screen and (max-width: 560px) {
  .data-container {
    grid-template-columns: 1fr;
  }
}
table {
  width: 100%;
  margin-bottom: 24px;
}
</style>


