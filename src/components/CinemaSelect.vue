<template>
  <div class="cinema-select">
    <p>测试子组件这倒霉孩子还活着吗</p>
    <p>cinemas 长度：{{ cinemas.length }}</p>
    <div
      v-for="cinema in cinemas"
      :key="cinema.id"
      class="cinema-card"
      :class="{ selected: selectedCinema && selectedCinema.id === cinema.id }"
      @click="selectCinema(cinema)"
    >
      <h3 class="cinema-name">{{ cinema.name }}</h3>
      <p class="cinema-address">{{ cinema.address }}</p>
    </div>
  </div>
</template>

<script setup>
// 定义props
const props = defineProps({
  cinemas: {
    type: Array,
    default: () => [],
  },
  selectedCinema: {
    type: Object,
    default: null,
  },
})

// 定义事件
const emit = defineEmits(['select-cinema'])

// 选择影院
const selectCinema = (cinema) => {
  emit('select-cinema', cinema)
}
</script>

<style scoped>
.cinema-select {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
}

.cinema-card {
  flex: 1 1 300px;
  padding: 15px;
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  cursor: pointer;
  transition: all 0.3s ease;
}

.cinema-card:hover {
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
  transform: translateY(-2px);
}

.cinema-card.selected {
  background-color: #e3f2fd;
  border: 2px solid #2196f3;
}

.cinema-name {
  color: #333;
  margin: 0 0 5px 0;
  font-size: 16px;
}

.cinema-address {
  color: #666;
  margin: 0;
  font-size: 14px;
}

@media (max-width: 768px) {
  .cinema-card {
    flex: 1 1 100%;
  }
}
</style>
