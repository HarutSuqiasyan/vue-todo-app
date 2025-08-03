
<template>
  <h1 class="main-heading">
    Stay organized, focused, and productive with our simple yet powerful To-Do List App.
    Whether you're managing daily tasks, planning a project, or tracking long-term goals,
    this app helps you keep everything in one place.
  </h1>

  <todoForm @addTodo="addTodo" />

  <todoItem
  v-for="(todo, index) in todos"
  :index="index"
  :todo="todo"
  @delete="deleteTodo"
  />
</template>
<script setup>
import { reactive } from 'vue'
import todoForm from './components/todoForm.vue'
import todoItem from './components/todoItem.vue'

const todos = reactive([])

function addTodo(payload) {
  todos.push(payload)
  console.log(payload) 
}
function deleteTodo(payload){
  todos.splice(payload, 1)
}
</script>
<style>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap');

body {
  background-color: #f0f9ff;
  font-family: 'Poppins', sans-serif;
  margin: 0;
  padding: 0;

}
button {
  padding: 0.5rem 1.2rem;
  background-color: #0ea5e9;
  color: white;
  font-size: 1rem;
  font-weight: 600;
  border: none;
  border-radius: 0.5rem;
  cursor: pointer;
  transition: background-color 0.2s ease, box-shadow 0.2s ease;
  height: 100%;
  margin: 5px;
}

button:hover {
  background-color: #0284c7;
}

button:active {
  background-color: #0369a1;
  box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.15);
}

button:disabled {
  background-color: #94d6f2;
  cursor: not-allowed;
  opacity: 0.6;
}
.main-heading {
  font-size: 2.5rem;
  font-weight: 700;
  text-align: center;
  color: #0ea5e9;
  margin-bottom: 1rem;
  line-height: 1.2;
}
</style>