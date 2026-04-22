<template>
  <div class="movie-select">
    <div
      v-for="movie in movies"
      :key="movie.id"
      class="movie-card"
      :class="{ selected: selectedMovie && selectedMovie.id === movie.id }"
      @click="selectMovie(movie)"
    >
      <img :src="movie.poster" :alt="movie.name" class="movie-poster" />
      <h3 class="movie-name">{{ movie.name }}</h3>
    </div>
  </div>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue'

// 定义props
const props = defineProps({
  movies: {
    type: Array,
    default: () => [],
  },
  selectedMovie: {
    type: Object,
    default: null,
  },
})

// 定义事件
const emit = defineEmits(['select-movie'])

// 选择影片
const selectMovie = (movie) => {
  emit('select-movie', movie)
}
</script>

<style scoped>
.movie-select {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.movie-card {
  flex: 1 1 150px;
  max-width: 200px;
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  cursor: pointer;
  transition: all 0.3s ease;
  overflow: hidden;
}

.movie-card:hover {
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
  transform: translateY(-2px);
}

.movie-card.selected {
  border: 2px solid #2196f3;
}

.movie-poster {
  width: 100%;
  height: 220px;
  object-fit: cover;
}

.movie-name {
  padding: 10px;
  margin: 0;
  color: #333;
  font-size: 14px;
  text-align: center;
}

@media (max-width: 768px) {
  .movie-card {
    flex: 1 1 120px;
    max-width: 150px;
  }

  .movie-poster {
    height: 180px;
  }
}
</style>
