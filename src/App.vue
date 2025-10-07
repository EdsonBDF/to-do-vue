<template>
  <div class="bg-gray-50 min-h-screen flex items-start justify-center p-4 sm:p-8 font-sans">
    <div class="bg-white p-6 sm:p-10 rounded-xl shadow-2xl w-full max-w-xl">
      <h1 class="text-3xl font-extrabold text-indigo-700 mb-6 border-b pb-3">
        📋 LISTA DE TAREFAS
      </h1>

      <!-- Formulário para adicionar tarefa -->
      <form @submit.prevent="addTask" class="flex flex-col sm:flex-row gap-3 mb-6">
        <!-- Input com v-model: binding de dados bidirecional para newTaskText -->
        <input
          type="text"
          v-model="newTaskText"
          placeholder="Digite uma nova tarefa..."
          class="flex-grow p-3 border-2 border-indigo-200 rounded-lg focus:outline-none focus:border-indigo-500 transition duration-150"
          required
        >
        <!-- Botão com evento @click (ou @submit.prevent na tag form) -->
        <button
          type="submit"
          :disabled="!newTaskText.trim()"
          class="shrink-0 p-3 bg-indigo-600 text-white font-semibold rounded-lg shadow-md hover:bg-indigo-700 transition duration-150 disabled:opacity-50 disabled:cursor-not-allowed"
        >
          Adicionar
        </button>
      </form>

      <!-- Componente TaskList:
        - tasks é passado como prop (Listar)
        - @removeTask escuta o evento emitido pelo TaskList (Remover)
      -->
      <TaskList
        :tasks="tasks"
        @remove-task="removeTask"
      />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
// Verifique se o caminho './components/TaskList.vue' está correto,
// dependendo de onde o TaskList.vue foi salvo.
import TaskList from './components/TaskList.vue'; // Importa o componente filho

// 1. Estado da Aplicação (ref - reatividade)
const newTaskText = ref('');
const tasks = ref([
  { text: 'Configurar o projeto Vue com Vite', done: true },
  { text: 'Implementar a lógica de componentes', done: false },
  { text: 'Revisar o código e as funcionalidades', done: false }
]);

// 2. Funcionalidade: Adicionar Tarefa
const addTask = () => {
  const text = newTaskText.value.trim();
  if (text) {
    tasks.value.push({ text: text, done: false });
    newTaskText.value = ''; // Limpa o input (v-model)
  }
};

// 3. Funcionalidade: Remover Tarefa
const removeTask = (index) => {
  if (index >= 0 && index < tasks.value.length) {
    tasks.value.splice(index, 1);
  }
};
</script>

<style>
/* Importa o Tailwind CSS para estilização global, que deve ser configurado no main.js */
/* Nota: Se você estiver usando o template padrão do Vite, as importações de CSS
   geralmente ficam no arquivo src/main.js ou src/style.css, mas para este
   exemplo, presumimos que a configuração inicial do projeto está completa. */
</style>
