<template>
  <div class="container">
    <div class="task">
      <!-- title -->
      <div class="title">
        <h1>To Do List</h1>
      </div>
      <!-- form -->
      <div class="form">
        <input type="text" placeholder="New Task" @keyup.enter="addTask" v-model="newTask" />
        <button><i @click="addTask" class="fas fa-plus"></i></button>
      </div>
      <!-- task lists -->
      <div class="taskItems">
        <ul>
          <TaskItem  v-bind:task="task" v-for="(task, index) in tasks" :key="task.id" @complete="completeTask(task)" @remove="removeTask(index)"></TaskItem>
          
        </ul>
      </div>
      <!-- buttons -->
      <div class="clearBtns">
        <button @click="clearCompleted">Clear completed</button>
        <button @click="clearAll">Clear all</button>
      </div>
      <!-- pending task -->
      <div class="pendingTasks">
        <span>Pending Tasks: {{ incomplete }}</span>
      </div>
    </div>
  </div>
</template>

<script>

import TaskItem from "./Task-item.vue";
export default {
  name: "Task",
  props: ['tasks'],
  data() {
    return {
      newTask: "",
    }
  },
  components: {
    TaskItem
  },
  computed: {
    incomplete() {
      return this.tasks.filter(this.inProgress).length;
    }
  },
  methods: {
    addTask() {
      if (this.newTask) {
        this.tasks.push({
          title: this.newTask,
          completed: false
        })
        this.newTask = '';
      }
    },
    inProgress(task) {
      return !this.isCompleted(task);
    },
    isCompleted(task) {
      return task.completed;
    },
    clearCompleted() {
      this.tasks = this.tasks.filter(this.inProgress);
    },
    clearAll() {
      this.tasks = [];
    },
    removeTask(index)
    {
      this.tasks.splice(index, 1);
    },
    completeTask(task)
    {
      task.completed = !task.completed
    }
  }
};
</script>
