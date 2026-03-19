<script setup lang="ts">
import type { Todo } from "~/types/type";
defineProps<{
  todos: Todo[];
}>();
const emit = defineEmits(["delete"]);

const handleDeleteBtn = (todo: Todo) => {
  emit("delete", { id: todo.id });
};
</script>
<template>
  <table>
    <thead>
      <tr>
        <th>Title</th>
        <th>Note</th>
        <th>Due Date</th>
        <th></th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="todo in todos" :key="todo.id">
        <td>{{ todo.title }}</td>
        <td>{{ todo.note }}</td>
        <td>{{ todo.dueDate }}</td>
        <td><button @click="handleDeleteBtn(todo)">Delete</button></td>
      </tr>
    </tbody>
  </table>
</template>
