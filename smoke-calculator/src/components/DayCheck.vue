<script setup>
import { ref, reactive, computed, onMounted, watch } from 'vue'
import DayCard from './DayCard.vue'
import Tabs from './TabNav.vue'
import StatsData from './StatsData.vue'
import SettingsFields from './SettingsFields.vue'
import DaySearch from './DaySearch.vue'
// import { initOldData } from '../composables/useSmokeData'

const tab = ref('home')
const tabsArr = [
  { name: 'Відмітки', value: 'home' },
  { name: 'Попередні дні', value: 'daysearch' },
  { name: 'Статистика', value: 'stats' },
]

const dayVocablurary = {
  0: 'Нд.',
  1: 'Пн.',
  2: 'Вт.',
  3: 'Ср.',
  4: 'Чт.',
  5: 'Пт.',
  6: 'Сб.',
}

function getSmokeInMinutes(item) {
  let [hours, minutes] = item.time.split(':').map(Number)
  return hours * 60 + minutes
}

function getIntervals(acc, item, index, arr) {
  if (arr.length === 1) return []
  if (arr[index + 1] !== undefined) {
    acc.push(Number(arr[index + 1]) - Number(item))
  }
  return acc
}

function formatIntervalToTime(interval) {
  if (!isFinite(interval)) return 'Н/Д'
  let hour = String(Math.floor(interval / 60)).padStart(2, '0')
  let minute = String(interval % 60).padStart(2, '0')
  return `${hour}:${minute}`
}

const settings = ref(
  JSON.parse(localStorage.getItem('settings')) || {
    limit: '10',
    target: '7',
    daySlots: [
      '00:00',
      '01:00',
      '02:00',
      '03:00',
      '04:00',
      '05:00',
      '06:00',
      '07:00',
      '08:00',
      '09:00',
      '10:00',
      '11:00',
      '12:00',
      '13:00',
      '14:00',
      '15:00',
      '16:00',
      '17:00',
      '18:00',
      '19:00',
      '20:00',
      '21:00',
      '22:00',
      '23:00',
    ],
    selectedSlots: [],
    areSetingsInited: false,
    isFirstOpen: true,
  }
)

const times = computed(() => settings.value.selectedSlots)

const dataKey = 'data'

const checkboxModel = reactive({
  time: '08:00',
  isChecked: ref(false),
})

const today = ref(new Date())

const data = reactive(getData(dataKey))

const smokedPerDay = computed(() =>
  Object.entries(data)
    .sort(([a], [b]) => a.localeCompare(b))
    .map(([date, list]) => {
      let smokedArr = list.filter((item) => item.isChecked)
      let minutesArray = smokedArr.map(getSmokeInMinutes)
      let smoked = smokedArr.length
      let intervals = minutesArray.reduce(getIntervals, [])
      let formatedInterval = intervals.map(formatIntervalToTime)
      let maxInterval = formatIntervalToTime(Math.max(...intervals))
      let minInterval = formatIntervalToTime(Math.min(...intervals))
      let middleDayInterval = calculateMiddleInterval(intervals)
      return {
        date,
        smokedArr,
        smoked,
        planned: list.length,
        weekDay: dayVocablurary[new Date(date).getDay()],
        minutesArray,
        intervals,
        formatedInterval,
        maxInterval,
        minInterval,
        middleDayInterval,
      }
    })
)

const checkedFields = computed(() => {
  if (!dayList.value) return []
  return dayList.value.filter((item) => item.isChecked)
})

const curDate = computed(() => {
  let day = today.value.getDate()
  let month = today.value.getMonth() + 1
  let year = today.value.getFullYear()
  return `${String(year)}-${String(month).padStart(2, '0')}-${String(day).padStart(2, '0')}`
})

const isDanger = computed(() => dayList.value.length >= settings.value.limit)

const isInTarget = computed(() => dayList.value.length <= settings.value.target)

const dayList = ref(getTodaysData(curDate.value))

function calculateMiddleInterval(intervals) {
  let total = intervals.reduce((acc, val) => acc + val, 0)
  if (intervals.length === 0) return 'Н/Д'
  return formatIntervalToTime(Math.floor(total / intervals.length))
}

function syncSlots() {
  const slots = settings.value.selectedSlots
  slots.forEach(addCheckbox)
  dayList.value = dayList.value.filter((i) => slots.includes(i.time) || i.isChecked)
  saveData(dataKey)
}

watch(() => settings.value.selectedSlots, syncSlots)

function setDayList() {
  times.value.forEach(addCheckbox)
}

function saveData(key) {
  data[curDate.value] = dayList.value
  localStorage.setItem(key, JSON.stringify(data))
}

function savePrevData(date, dataArr) {
  if (!data[date]?.length) data[date] = []
  else {
    for (let dataEl of data[date]) {
      dataArr = dataArr.filter((item) => {
        return dataEl.time !== item.time
      })
    }
  }

  data[date] = [...data[date], ...dataArr]
  data[date].sort((a, b) => a.time.localeCompare(b.time))
  localStorage.setItem('data', JSON.stringify(data))
}

function getData(key) {
  try {
    return JSON.parse(localStorage.getItem(key)) || {}
  } catch {
    return {}
  }
}

function getTodaysData(date) {
  return data[date] || []
}

function addCheckbox(time) {
  if (dayList.value.some((item) => item.time === time)) return
  let obj = Object.assign({}, checkboxModel)
  obj.time = time
  dayList.value.push(obj)
  dayList.value.sort((a, b) => a.time.localeCompare(b.time))
  saveData(dataKey)
}

function removeCheckBox(time) {
  dayList.value = dayList.value.filter((item) => item.time !== time || item.isChecked)
  saveData(dataKey)
}

function changeCheckBox() {
  saveData(dataKey)
}

// const isDataInited = ref(localStorage.getItem('dataInited'))

onMounted(() => {
  if (!data[curDate.value] || !dayList.value.length) setDayList()
})
</script>
<template>
  <div>
    <!-- <button class="button" @click="initOldData" v-if="!isDataInited">Init</button> -->
    <SettingsFields v-model="settings" />
    <div v-if="settings.areSetingsInited">
      <Tabs :tabs="tabsArr" v-model="tab" />
      <DayCard
        v-if="tab === 'home'"
        :data="dayList"
        :checkedFields="checkedFields"
        :isDanger="isDanger"
        :isInTarget="isInTarget"
        @deleteCheckbox="removeCheckBox"
        @addCheckbox="addCheckbox"
        @changeCheckBox="changeCheckBox"
      />
      <DaySearch
        v-else-if="tab === 'daysearch'"
        :data="data"
        :smokedPerDay="smokedPerDay"
        @saveDay="savePrevData"
      />

      <StatsData v-else-if="tab === 'stats'" :smokedPerDay="smokedPerDay" />
    </div>
  </div>
</template>
