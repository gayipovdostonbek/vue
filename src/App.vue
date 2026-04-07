<template>
  <div class="container">
    <h1>To Do List</h1>
    <div class="add-container">
      <input
        @keyup.enter="addTask"
        v-model="newtask"
        placeholder="Add a new task"
        type="text"
      />
      <button @click="addTask">Add</button>
    </div>
    <ul>
      <li v-for="task in tasks" :key="task.id">
        {{ task.title }}
        <button class="delete-btn" @click="removeTask(task.id)">Remove</button>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref } from "vue";

const defaultTasks = [
  {
    id: 1,
    title: "Buy groceries",
    completed: false,
  },
  {
    id: 2,
    title: "Walk the dog",
    completed: true,
  },
];

const newtask = ref("");
const tasks = ref(defaultTasks);

const addTask = () => {
  if (newtask.value.trim() !== "") {
    tasks.value.push({
      id: tasks.value.length + 1,
      title: newtask.value,
      completed: false,
    });
    newtask.value = "";
  }
};

const removeTask = (id) => {
  tasks.value = tasks.value.filter((task) => task.id !== id);
};

console.log(newtask);
</script>

<style>
.container {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
}
.add-container {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}
input {
  flex: 1;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
}
button {
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
  background-color: #007bff;
  color: #fff;
  cursor: pointer;
}
button:hover {
  background-color: #0056b3;
}
ul {
  list-style: none;
  padding: 0;
}
li {
  padding: 10px;
  border-bottom: 1px solid #ccc;
}
.delete-btn {
  margin-left: 20px;
  background-color: #dc3545;
}
.delete-btn:hover {
  background-color: #c82333;
}
</style>
