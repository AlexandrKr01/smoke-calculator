<script setup>
let props = defineProps(['tableData', 'title'])
</script>
<template>
  <div>
    <h3>{{ title }}</h3>
    <table>
      <tbody>
        <tr v-for="day in props.tableData" :key="day.date" class="row">
          <td>{{ day.weekDay }}</td>
          <td>{{ new Date(day.date).toLocaleDateString('uk-UA') }}</td>
          <td>{{ day.smoked }} шт.</td>
          <td>Витримка: {{ day.maxInterval }}</td>
          <td>Мінімум: {{ day.minInterval }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>
