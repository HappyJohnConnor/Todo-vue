<script setup lang="ts">
import type { Todo } from "~/types/type";
import { ref } from "vue";
import TodoList from "./components/TodoList.vue";
import AddDialog from "./components/AddDialog.vue";

const todos = ref<Todo[]>([
  {
    id: 1,
    done: false,
    title: "Vue Fes Japan 2025のチケット販売開始の宣伝をする",
    note: "XとBlueskyで宣伝する。\n会社のslackでも宣伝する。",
    dueDate: "2025-10-24",
  },
  {
    id: 2,
    done: true,
    title: "Vue Fes Japan ボランティアスタッフに応募する",
    note: "",
    dueDate: "",
  },
]);

const isOpen = ref<Boolean>(false);

const deleteTodo = (todo: Todo) => {
  const index = todos.value.findIndex((i) => i.id == todo.id);
  todos.value.splice(index, 1);
};

const handleSubmit = (formData: Todo) => {
  const todo: Todo = {
    id: Date.now(),
    done: false,
    title: formData.title,
    note: formData.note,
    dueDate: formData.dueDate,
  };

  todos.value.push(todo);
};
</script>
<template>
  <div class="container">
    <h1>Todo List</h1>

    <button @click="isOpen = true">開く</button>
    <AddDialog
      :open="isOpen"
      @close="isOpen = false"
      @submit="handleSubmit"
      @update:open="isOpen = $event"
    />
    <TodoList :todos="todos" @delete="deleteTodo" />
  </div>
</template>

<style scoped>
.btn {
  display: flex;
  justify-content: flex-end;
}
</style>
