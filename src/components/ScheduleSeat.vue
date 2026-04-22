<template>
  <div class="schedule-seat">
    <!-- 时间选择 -->
    <div class="schedule-section">
      <h3 class="section-subtitle">选择场次</h3>
      <div class="schedule-buttons">
        <button
          v-for="schedule in schedules"
          :key="schedule.id"
          class="schedule-btn"
          :class="{ selected: selectedSchedule && selectedSchedule.id === schedule.id }"
          @click="selectSchedule(schedule)"
        >
          {{ schedule.time }}<br />
          <span class="price">¥{{ schedule.price.toFixed(2) }}</span>
        </button>
      </div>
    </div>

    <!-- 座位选择 -->
    <div class="seat-section">
      <h3 class="section-subtitle">选择座位</h3>
      <div class="seat-container">
        <div class="screen">屏幕</div>
        <div class="seats">
          <div v-for="(seat, index) in seats" :key="seat.id" class="seat-row">
            <div
              class="seat"
              :class="{
                available: seat.status === 'available',
                sold: seat.status === 'sold',
                selected: isSeatSelected(seat),
              }"
              @click="toggleSeat(seat)"
            >
              {{ seat.row }}{{ seat.col }}
            </div>
          </div>
        </div>
        <div class="seat-legend">
          <div class="legend-item">
            <div class="legend-seat available"></div>
            <span>可选</span>
          </div>
          <div class="legend-item">
            <div class="legend-seat sold"></div>
            <span>已售</span>
          </div>
          <div class="legend-item">
            <div class="legend-seat selected"></div>
            <span>已选</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { defineProps, defineEmits, ref, watch } from 'vue'

// 定义props
const props = defineProps({
  schedules: {
    type: Array,
    default: () => [],
  },
  seats: {
    type: Array,
    default: () => [],
  },
  selectedSchedule: {
    type: Object,
    default: null,
  },
  selectedSeats: {
    type: Array,
    default: () => [],
  },
})

// 定义事件
const emit = defineEmits(['select-schedule', 'select-seats'])

// 本地选中的座位
const localSelectedSeats = ref([...props.selectedSeats])

// 监听外部选中座位变化
watch(
  () => props.selectedSeats,
  (newSeats) => {
    localSelectedSeats.value = [...newSeats]
  },
  { deep: true },
)

// 选择场次
const selectSchedule = (schedule) => {
  emit('select-schedule', schedule)
}

// 检查座位是否被选中
const isSeatSelected = (seat) => {
  return localSelectedSeats.value.some((s) => s.id === seat.id)
}

// 切换座位选择状态
const toggleSeat = (seat) => {
  if (seat.status === 'sold') return

  const index = localSelectedSeats.value.findIndex((s) => s.id === seat.id)
  if (index > -1) {
    // 取消选择
    localSelectedSeats.value.splice(index, 1)
  } else {
    // 限制最多选择5个座位
    if (localSelectedSeats.value.length >= 5) {
      alert('最多只能选择5个座位')
      return
    }
    // 选择座位
    localSelectedSeats.value.push(seat)
  }

  emit('select-seats', localSelectedSeats.value)
}
</script>

<style scoped>
.schedule-seat {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.section-subtitle {
  color: #333;
  margin: 0 0 10px 0;
  font-size: 16px;
}

.schedule-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.schedule-btn {
  padding: 10px 15px;
  background-color: white;
  border: 1px solid #ddd;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-align: center;
  min-width: 80px;
}

.schedule-btn:hover {
  border-color: #2196f3;
}

.schedule-btn.selected {
  background-color: #2196f3;
  color: white;
  border-color: #2196f3;
}

.price {
  font-size: 12px;
  margin-top: 5px;
  display: block;
}

.seat-container {
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.screen {
  width: 100%;
  height: 30px;
  background-color: #333;
  color: white;
  text-align: center;
  line-height: 30px;
  margin-bottom: 30px;
  border-radius: 4px;
}

.seats {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 10px;
  margin-bottom: 20px;
}

.seat {
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  transition: all 0.3s ease;
}

.seat.available {
  background-color: #e8f5e8;
  border: 1px solid #4caf50;
  color: #333;
}

.seat.available:hover {
  background-color: #c8e6c9;
}

.seat.sold {
  background-color: #ffebee;
  border: 1px solid #f44336;
  color: #333;
  cursor: not-allowed;
}

.seat.selected {
  background-color: #2196f3;
  border: 1px solid #1976d2;
  color: white;
}

.seat-legend {
  display: flex;
  gap: 20px;
  justify-content: center;
  margin-top: 20px;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 14px;
  color: #666;
}

.legend-seat {
  width: 20px;
  height: 20px;
  border-radius: 2px;
}

.legend-seat.available {
  background-color: #e8f5e8;
  border: 1px solid #4caf50;
}

.legend-seat.sold {
  background-color: #ffebee;
  border: 1px solid #f44336;
}

.legend-seat.selected {
  background-color: #2196f3;
  border: 1px solid #1976d2;
}

@media (max-width: 768px) {
  .seats {
    gap: 5px;
  }

  .seat {
    width: 30px;
    height: 30px;
    font-size: 10px;
  }

  .schedule-btn {
    min-width: 70px;
    padding: 8px 10px;
  }
}
</style>
