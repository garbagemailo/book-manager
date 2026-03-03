<template>
  <div class="card" :class="{ completed: book.completed }">
    <div class="card-body">
      <h3>{{ book.title }}</h3>
      <p class="meta">{{ book.author }} — {{ book.genre }}</p>

      <div class="controls">
        <button @click="$emit('toggle')" class="btn-small">
          {{ book.completed ? 'Отметить как непрочитанное' : 'Отметить как прочитанное' }}
        </button>
        <button @click="$emit('delete')" class="btn-small danger">Удалить</button>
      </div>

      <div class="rating" v-if="book.completed">
        <span v-for="n in 5" :key="n" class="star" @click="$emit('rate', n)">
          {{ n <= book.rating ? '★' : '☆' }}
        </span>
      </div>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({ book: Object })
</script>

<style scoped>
.card { padding: 15px; border: 1px solid #eee; border-radius: 8px; margin-bottom: 12px; background: #fff; }
.card.completed { opacity: 0.9; border-left: 4px solid #4CAF50; }
.card h3 { margin-bottom: 6px; }
.meta { color: #666; font-size: 0.9em; margin-bottom: 10px; }
.controls { display:flex; gap:10px; margin-bottom:8px; }
.btn-small { padding:6px 10px; border-radius:6px; border:1px solid #ddd; background:white; cursor:pointer; }
.btn-small.danger { color:#fff; background:#e74c3c; border-color:#e74c3c; }
.rating .star { cursor: pointer; font-size:1.2em; margin-right:4px; user-select:none; }
</style>
