<template>
  <!--
    A estilização é feita com classes Tailwind CSS para ser visualmente agradável
    e adaptável (mobile first).
  -->
  <li :class="[
    'flex items-center justify-between p-4 mb-2 bg-white border border-gray-200 rounded-lg shadow-sm transition-all',
    task.done ? 'task-done' : 'hover:shadow-md'
  ]">
    <div class="flex items-center flex-grow">
      <!-- Checkbox para alternar o estado 'done'. A mudança é bidirecional no objeto. -->
      <input
        type="checkbox"
        v-model="task.done"
        class="mr-3 h-5 w-5 text-indigo-600 border-gray-300 rounded focus:ring-indigo-500 cursor-pointer"
      >
      <!-- Texto da tarefa com diferenciação visual se estiver concluída -->
      <span :class="['text-gray-800 break-words flex-grow', task.done ? 'text-gray-500 line-through' : '']">
        {{ task.text }}
      </span>
    </div>

    <!-- Botão de remoção que usa o evento @click para emitir o evento 'remove' -->
    <button
      @click="$emit('remove', index)"
      class="ml-4 p-2 text-sm font-medium text-red-600 bg-red-100 rounded-full hover:bg-red-200 transition duration-150 transform hover:scale-105"
      title="Remover Tarefa"
    >
      <!-- Ícone de lixeira SVG -->
      <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"></path></svg>
    </button>
  </li>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue';

// Define as propriedades (props) que este componente espera receber
const props = defineProps({
  task: {
    type: Object, // { text: string, done: boolean }
    required: true
  },
  index: {
    type: Number,
    required: true
  }
});

// Define os eventos que este componente pode emitir
const emit = defineEmits(['remove']);
</script>

<style scoped>
/* Estilo opcional para diferenciar visualmente a tarefa concluída */
.task-done {
    background-color: #f3f4f6; /* cinza claro */
}
</style>