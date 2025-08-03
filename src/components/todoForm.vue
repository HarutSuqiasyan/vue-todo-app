<template>
  <div class="container">
    
    <input type="text" v-model="inputText"/>
    <div class="date">
      <select v-model="yearIndex">
        <option disabled value="">Select Year</option>
        <option v-for="(year, index) in years" :key="index" :value="year">{{ year }}</option>
      </select>
      
      <select v-model="monthIndex">
        <option disabled value="">Select Month</option>
        <option v-for="(month, index) in months" :key="index" :value="index">{{ month }}</option>
      </select>
      
      <select v-model="dayIndex">
        <option disabled value="">Select Day</option>
        <option v-for="day in monthDays" :key="day" :value="day">{{ day }}</option>
      </select>
      <select v-model="hourIndex">
        <option disabled value="">Select Hour</option>
        <option v-for="hour in hours" :key="hour" :value="hour">{{ hour }}</option>
      </select>

      <select v-model="minuteIndex">
        <option disabled value="">Select Minute</option>
        <option v-for="minute in minutes" :key="minute" :value="minute">{{ minute }}</option>
      </select>
    </div>
    <button @click="sendData">Add</button>
  </div>
  <p>{{ error }}</p>
</template>

<script setup>
import { ref, computed, reactive } from 'vue'

const emit = defineEmits(['addTodo'])

const yearIndex = ref(new Date().getFullYear())
const monthIndex = ref(0)
const dayIndex = ref(1)
const inputText = ref('')
const hourIndex = ref('00')
const minuteIndex = ref('00')
const error = ref()
const months = [
  'January', 'February', 'March', 'April', 'May', 'June',
  'July', 'August', 'September', 'October', 'November', 'December'
]
const hours = reactive([])
for(let i = 0; i < 24; i++){
  if(i < 10){
    hours.push('0' + i)
  }else{
    hours.push(String(i))
  }
}
const minutes = reactive([])
for(let i = 0; i < 60; i++){
  if(i < 10){
    minutes.push('0' + i)
  }else{
    minutes.push(String(i))
  }
}
console.log(minutes)
const years = []
for (let i = new Date().getFullYear(); i >= 1900; i--) {
  years.push(i)
}

const monthDays = computed(() => {
  const totalDays = new Date(yearIndex.value, monthIndex.value + 1, 0).getDate()
  const days = []
  for (let i = 1; i <= totalDays; i++) {
    days.push(i)
  }
  return days
})

function sendData() {
  if(inputText.value !== ''){
    emit('addTodo', {
        input: inputText.value,
        year: yearIndex.value,
        month: monthIndex.value,
        day: dayIndex.value,
        hour: hourIndex.value,
        minute: minuteIndex.value
      })
    error.value = ''
    inputText.value = ''
  }else{
    error.value = "Input value is empty"
    return
  }
}
</script>

<style scoped>
input,
select {
  padding: 0.5rem 1rem;
  border: 2px solid #0ea5e9;
  border-radius: 0.5rem;
  font-size: 1rem;
  color: #0ea5e9;
  background-color: #f0f9ff;
  outline: none;
  margin: 5px;
}

option {
  color: #0ea5e9;
}

.container {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  overflow: hidden;
}
p{
  color: rgb(150, 28, 28);
  text-align: center;
}

@media only screen and (max-width: 450px) {
  .date{
    display: flex;
    flex-direction: column;
  }
  .container{
    flex-direction: column;
  }

}
</style>
