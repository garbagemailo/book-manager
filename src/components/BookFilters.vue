<template>
  <div class="filters">
    <div class="search">
      <input
        :value="searchQuery"
        @input="onInput"
        type="text"
        placeholder="Поиск по названию или автору..."
      />
    </div>

    <div class="filter-buttons">
      <button
        v-for="option in filterOptions"
        :key="option.value"
        @click="$emit('update:filter', option.value)"
        :class="['filter-btn', { active: filter === option.value }]"
      >
        {{ option.label }}
      </button>
    </div>

    <div class="stats">
      <p>Всего: {{ total }} | Прочитано: {{ completed }} | Осталось: {{ total - completed }}</p>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
const props = defineProps({
  filter: { type: String, default: 'all' },
  books: { type: Array, default: () => [] },
  searchQuery: { type: String, default: '' }
})
const emit = defineEmits(['update:filter', 'update:searchQuery'])

const onInput = (e) => emit('update:searchQuery', e.target.value)

const filterOptions = [
  { value: 'all', label: 'Все' },
  { value: 'unread', label: 'Непрочитанные' },
  { value: 'read', label: 'Прочитанные' }
]
const total = computed(() => props.books.length)
const completed = computed(() => props.books.filter(b => b.completed).length)
</script>

<style scoped>
.filters { background: white; padding: 20px; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); margin-bottom: 20px; }
.search { margin-bottom: 15px; }
.search input { width: 100%; padding: 10px; border: 1px solid #ddd; border-radius: 4px; font-size: 1em; }
.filter-buttons { display: flex; gap: 10px; margin-bottom: 15px; }
.filter-btn { padding: 8px 16px; border: 1px solid #ddd; background: white; border-radius: 4px; cursor: pointer; transition: all 0.3s; }
.filter-btn:hover { background: #f0f0f0; }
.filter-btn.active { background: #4CAF50; color: white; border-color: #4CAF50; }
.stats { padding-top: 15px; border-top: 1px solid #eee; color: #666; font-size: 0.9em; }
</style>
