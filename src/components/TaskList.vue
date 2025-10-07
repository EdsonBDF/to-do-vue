<template>
  <div class="mt-8">
    <h2 class="text-xl font-semibold text-gray-700 mb-3">
      Minhas TarefaS ({{ tasks.length }})
    </h2>

    <ul v-if="tasks.length" class="list-none p-0">
      <!-- v-for: iteração sobre a lista de tarefas -->
      <TaskItem
        v-for="(task, index) in tasks"
        :key="index"
        :task="task"
        :index="index"
        @remove="$emit('removeTask', index)"
      />
    </ul>

    <p v-else class="text-gray-500 italic p-4 bg-yellow-50 border-l-4 border-yellow-400 rounded-md">
      Nenhuma tarefa pendente. Adicione uma nova acima!
    </p>
  </div>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue';
import TaskItem from './TaskItem.vue'; // Importa o componente filho

// Define as propriedades (props)
const props = defineProps({
  tasks: {
    type: Array,
    required: true
  }
});

// Define os eventos - 'removeTask' será usado pelo App.vue
const emit = defineEmits(['removeTask']);
</script>

<style scoped>
/* Estilização específica do TaskList (se necessário) */
</style>