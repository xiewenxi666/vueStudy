<template>
  <div class="home-container">
    <h1 class="app-title">电影票在线选座系统</h1>

    <!-- 影院选择 -->
    <section class="section">
      <h2 class="section-title">选择影院</h2>
      <CinemaSelect
        :cinemas="cinemas"
        :selectedCinema="selectedCinema"
        @select-cinema="handleSelectCinema"
      />
    </section>

    <!-- 影片选择 -->
    <section class="section">
      <h2 class="section-title">选择影片</h2>
      <MovieSelect
        :movies="movies"
        :selectedMovie="selectedMovie"
        @select-movie="handleSelectMovie"
      />
    </section>

    <!-- 时间和座位选择 -->
    <section class="section">
      <h2 class="section-title">选择场次和座位</h2>
      <ScheduleSeat
        :schedules="filteredSchedules"
        :seats="filteredSeats"
        :selectedSchedule="selectedSchedule"
        :selectedSeats="selectedSeats"
        @select-schedule="handleSelectSchedule"
        @select-seats="handleSelectSeats"
      />
    </section>

    <!-- 订单信息 -->
    <section class="order-section">
      <h2 class="section-title">订单信息</h2>
      <div
        class="order-info"
        v-if="selectedCinema && selectedMovie && selectedSchedule && selectedSeats.length > 0"
      >
        <p><strong>影院：</strong>{{ selectedCinema.name }}</p>
        <p><strong>影片：</strong>{{ selectedMovie.name }}</p>
        <p><strong>时间：</strong>{{ selectedSchedule.time }}</p>
        <p>
          <strong>座位：</strong
          >{{ selectedSeats.map((seat) => `${seat.row}${seat.col}`).join(', ') }}
        </p>
        <p>
          <strong>总价：</strong>¥{{ (selectedSchedule.price * selectedSeats.length).toFixed(2) }}
        </p>
        <button class="confirm-btn" @click="confirmOrder">确认订单</button>
      </div>
      <div class="order-info" v-else>
        <p>请完成选座操作</p>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import CinemaSelect from '@/components/CinemaSelect.vue'
import MovieSelect from '@/components/MovieSelect.vue'
import ScheduleSeat from '@/components/ScheduleSeat.vue'
import movieData from '@/data/movieData.json'

// 响应式数据
const cinemas = ref([])
const movies = ref([])
const schedules = ref([])
const seats = ref([])

const selectedCinema = ref(null)
const selectedMovie = ref(null)
const selectedSchedule = ref(null)
const selectedSeats = ref([])

// 计算属性：过滤当前影院和影片的场次
const filteredSchedules = computed(() => {
  if (!selectedCinema.value || !selectedMovie.value) return []
  return schedules.value.filter(
    (schedule) =>
      schedule.cinemaId === selectedCinema.value.id && schedule.movieId === selectedMovie.value.id,
  )
})

// 计算属性：过滤当前场次的座位
const filteredSeats = computed(() => {
  if (!selectedSchedule.value) return []
  return seats.value.filter((seat) => seat.scheduleId === selectedSchedule.value.id)
})

// 模拟异步接口请求
const fetchData = async () => {
  // 模拟网络延迟
  await new Promise((resolve) => setTimeout(resolve, 500))
  cinemas.value = movieData.cinemas
  movies.value = movieData.movies
  schedules.value = movieData.schedules
  seats.value = movieData.seats
  // 初始化默认选中
  if (cinemas.value.length > 0) {
    selectedCinema.value = cinemas.value[0]
  }
  if (movies.value.length > 0) {
    selectedMovie.value = movies.value[0]
  }
}

// 处理影院选择
const handleSelectCinema = (cinema) => {
  selectedCinema.value = cinema
  // 重置其他选择
  selectedSchedule.value = null
  selectedSeats.value = []
}

// 处理影片选择
const handleSelectMovie = (movie) => {
  selectedMovie.value = movie
  // 重置其他选择
  selectedSchedule.value = null
  selectedSeats.value = []
}

// 处理场次选择
const handleSelectSchedule = (schedule) => {
  selectedSchedule.value = schedule
  selectedSeats.value = []
}

// 处理座位选择
const handleSelectSeats = (seats) => {
  selectedSeats.value = seats
}

// 确认订单
const confirmOrder = () => {
  // 模拟更新本地数据
  seats.value = seats.value.map((seat) => {
    if (selectedSeats.value.some((s) => s.id === seat.id)) {
      return { ...seat, status: 'sold' }
    }
    return seat
  })

  // 模拟数据持久化
  localStorage.setItem(
    'movieData',
    JSON.stringify({
      cinemas: cinemas.value,
      movies: movies.value,
      schedules: schedules.value,
      seats: seats.value,
    }),
  )

  alert('订单确认成功！')
  // 重置选择
  selectedSeats.value = []
}

// 组件挂载时加载数据
onMounted(async () => {
  // 尝试从本地存储加载数据
  const storedData = localStorage.getItem('movieData')
  if (storedData) {
    const data = JSON.parse(storedData)
    cinemas.value = data.cinemas
    movies.value = data.movies
    schedules.value = data.schedules
    seats.value = data.seats

    // 初始化默认选中
    if (cinemas.value.length > 0) {
      selectedCinema.value = cinemas.value[0]
    }
    if (movies.value.length > 0) {
      selectedMovie.value = movies.value[0]
    }
  } else {
    await fetchData()
  }
})
</script>

<style scoped>
.home-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.app-title {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
}

.section {
  margin-bottom: 30px;
  padding: 20px;
  background-color: #f9f9f9;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.section-title {
  color: #333;
  margin-bottom: 15px;
  font-size: 18px;
}

.order-section {
  background-color: #e8f4f8;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  margin-top: 30px;
}

.order-info {
  background-color: white;
  padding: 15px;
  border-radius: 4px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.order-info p {
  margin: 8px 0;
  color: #333;
}

.confirm-btn {
  background-color: #4caf50;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
  margin-top: 15px;
  transition: background-color 0.3s;
}

.confirm-btn:hover {
  background-color: #45a049;
}

@media (max-width: 768px) {
  .home-container {
    padding: 10px;
  }

  .section {
    padding: 15px;
  }

  .app-title {
    font-size: 24px;
  }
}
</style>
