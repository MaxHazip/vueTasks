<script setup>

import { ref, computed } from 'vue'

let id = 1
const taskText = ref("")
const alertMessage = ref("")


const tasks = ref([

  {
    "id": 1,
    "text": "firstTask",
    "isFinished": true
  },
  {
    "id": 2,
    "text": "secondTask",
    "isFinished": false
  }

])

const addTask = () => {

  if (taskText.value.trim().length !== 0) {

    if (tasks.value.length - 1 !== -1) {

      id = tasks.value[tasks.value.length - 1].id + 1

    } else {

      id = 1

    }

    tasks.value.push({

      "id": id,
      "text": taskText.value,
      "isFinished": false

    })

  } else {

    alertMessage.value = "Невозможно добваить пустую задачу"

  }

  taskText.value = ""
}

const deleteTask = (currentTask) => {

  tasks.value = tasks.value.filter(task => task != currentTask)

}

const isVisibleButtonText = ref("Не показывать выполненные")
const isVisible = ref(true)

const isVisibleClick = computed(() => {

  isVisible.value = !isVisible.value

  if (isVisible.value) {

    isVisibleButtonText.value = "Не показывать выполненные"

  } else {

    isVisibleButtonText.value = "Показывать выполненные"

  }
  
  return isVisible.value

})

const filtered = computed(() => {

  if (!isVisible.value) {

    return tasks.value.filter(task => !task.isFinished)

  } else {

    return tasks.value

  }

})

const isNotFinishedCount = computed(() => {

  return tasks.value.filter(task => !task.isFinished).length 

})

const areThereFinishedTasks = computed(() => {

  if (tasks.value.filter(task => task.isFinished).length === 0) {

    return true

  } else {

    return false

  }

})

const clearFinishedTasks = () => {

  tasks.value = tasks.value.filter(task => !task.isFinished)

}

</script>

<template>

<button @:click="isVisibleClick()">{{ isVisibleButtonText }}</button>

<form @submit.prevent="addTask">
  <input type="text" v-model="taskText">
  <button type="submit">Создать задачу</button>
</form>
<button @:click="clearFinishedTasks" :disabled="areThereFinishedTasks">Удалить завершенные</button>
<p class="alert">{{ alertMessage }}</p>
<ul>
  <li v-for="task in filtered" :key="task.id">
    Задача {{ task.id }}: <span :class="{finished: task.isFinished}">{{ task.text }}</span>
    <input type="checkbox" name="isFinished" id="isFinished" v-model="task.isFinished">
    <button @:click="deleteTask(task)">X</button>
  </li>
</ul>

<p>Не выполненных задач: {{ isNotFinishedCount }}</p>

</template>

<style scoped>
.finished {

  text-decoration: line-through;

}
</style>
