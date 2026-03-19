<template>
  <dialog ref="dialogRef">
    <div id="dialog-container">
      <form method="dialog" @submit="handleSubmit">
        <p>Add Todo</p>
        <div>
          <label for="title">Title</label>
          <input id="title" v-model="inputTitle" type="text" />
        </div>
        <div>
          <label for="note">Note</label>
          <input id="note" v-model="inputNote" type="text" />
        </div>
        <div>
          <label for="dueDate">Due Date</label>
          <input id="dueDate" v-model="inputDueDate" type="text" />
        </div>
        <button type="submit">Save</button>
      </form>
      <button @click="$emit('close')">閉じる</button>
    </div>
  </dialog>
</template>

<script setup lang="ts">
import { ref, watch } from "vue";

const props = defineProps({ open: Boolean });
const emit = defineEmits(["close", "submit", "update:open"]);
const dialogRef = ref<HTMLDialogElement | null>(null);
const inputTitle = ref<string>("");
const inputNote = ref<string>("");
const inputDueDate = ref<string>("");

const handleSubmit = (e: SubmitEvent) => {
  e.preventDefault();
  emit("submit", {
    title: inputTitle.value,
    note: inputNote.value,
    dueDate: inputDueDate.value,
  });
  emit("update:open", false);
  dialogRef.value?.close();
};

watch(
  () => props.open,
  (val) => {
    val ? dialogRef.value?.showModal() : dialogRef.value?.close();
    if (val) {
      document.addEventListener("mousedown", handleClick);
    } else {
      document.removeEventListener("mousedown", handleClick);
    }
  },
);

const handleClick = (e: MouseEvent) => {
  if (!dialogRef.value) return;

  const target = e.target;
  // TypeScriptの型アサーション（`as`）を使わず、実行時に判定する
  if (target instanceof Element && !target.closest("#dialog-container")) {
    dialogRef.value.close();
  }
};
</script>

<style>
dialog {
  
}
</style>
