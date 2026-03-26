<template>
  <div class="schedule-page">
    <!-- Hero -->
    <section class="page-hero">
      <div class="container">
        <h1 class="page-title">Расписание занятий</h1>
        <p class="page-subtitle">Выберите удобное время и направление для практики</p>
      </div>
    </section>

    <!-- Фильтры -->
    <section class="filters-section">
      <div class="container">
        <div class="filters">
          <div class="filter-group">
            <label>День недели</label>
            <div class="day-filter">
              <button 
                v-for="day in weekDays" 
                :key="day.id"
                :class="['day-btn', { active: selectedDay === day.id }]"
                @click="selectedDay = day.id"
              >
                {{ day.name }}
              </button>
            </div>
          </div>
          
          <div class="filter-group">
            <label>Направление</label>
            <select v-model="selectedDirection" class="direction-select">
              <option value="all">Все направления</option>
              <option v-for="dir in directions" :key="dir.id" :value="dir.id">
                {{ dir.name }}
              </option>
            </select>
          </div>
        </div>
      </div>
    </section>

    <!-- Расписание -->
    <section class="schedule-section">
      <div class="container">
        <div class="schedule-grid">
          <div 
            v-for="classItem in filteredClasses" 
            :key="classItem.id"
            class="class-card card"
          >
            <div class="class-time">
              <span class="time">{{ classItem.time }}</span>
              <span class="duration">{{ classItem.duration }} мин</span>
            </div>
            <div class="class-info">
              <div class="class-header">
                <span class="class-direction" :style="{ background: getDirectionColor(classItem.direction) }">
                  {{ getDirectionName(classItem.direction) }}
                </span>
                <span class="class-level" :class="classItem.level">
                  {{ getLevelText(classItem.level) }}
                </span>
              </div>
              <h3 class="class-title">{{ classItem.title }}</h3>
              <div class="class-meta">
                <span class="trainer">👤 {{ classItem.trainer }}</span>
                <span class="spots" :class="{ 'low-spots': classItem.spots < 5 }">
                  📍 {{ classItem.spots }} мест
                </span>
              </div>
            </div>
            <button class="btn-book" @click="bookClass(classItem)">
              Записаться
            </button>
          </div>
        </div>
        
        <div v-if="filteredClasses.length === 0" class="no-classes">
          <p>На выбранный день нет занятий</p>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
const selectedDay = ref('monday')
const selectedDirection = ref('all')

const weekDays = [
  { id: 'monday', name: 'Пн' },
  { id: 'tuesday', name: 'Вт' },
  { id: 'wednesday', name: 'Ср' },
  { id: 'thursday', name: 'Чт' },
  { id: 'friday', name: 'Пт' },
  { id: 'saturday', name: 'Сб' },
  { id: 'sunday', name: 'Вс' }
]

const directions = [
  { id: 'hatha', name: 'Хатха-йога', color: '#40916C' },
  { id: 'vinyasa', name: 'Виньяса Флоу', color: '#5E6472' },
  { id: 'yin', name: 'Инь Йога', color: '#9D4EDD' },
  { id: 'power', name: 'Power Yoga', color: '#E07A5F' },
  { id: 'aero', name: 'Аэройога', color: '#F4D35E' },
  { id: 'meditation', name: 'Медитация', color: '#95D5B2' }
]

const classes = ref([
  // Понедельник
  { id: 1, day: 'monday', time: '07:00', duration: 60, direction: 'hatha', title: 'Утренняя Хатха', trainer: 'Анна Петрова', level: 'beginner', spots: 8 },
  { id: 2, day: 'monday', time: '10:00', duration: 90, direction: 'vinyasa', title: 'Виньяса Флоу', trainer: 'Мария Иванова', level: 'intermediate', spots: 5 },
  { id: 3, day: 'monday', time: '14:00', duration: 60, direction: 'yin', title: 'Инь Йога', trainer: 'Елена Смирнова', level: 'all', spots: 12 },
  { id: 4, day: 'monday', time: '18:00', duration: 75, direction: 'power', title: 'Power Yoga', trainer: 'Дмитрий Волков', level: 'advanced', spots: 3 },
  { id: 5, day: 'monday', time: '20:00', duration: 45, direction: 'meditation', title: 'Вечерняя медитация', trainer: 'Анна Петрова', level: 'all', spots: 15 },
  
  // Вторник
  { id: 6, day: 'tuesday', time: '08:00', duration: 60, direction: 'vinyasa', title: 'Виньяса Флоу', trainer: 'Мария Иванова', level: 'intermediate', spots: 7 },
  { id: 7, day: 'tuesday', time: '12:00', duration: 75, direction: 'power', title: 'Power Yoga', trainer: 'Дмитрий Волков', level: 'advanced', spots: 4 },
  { id: 8, day: 'tuesday', time: '16:00', duration: 60, direction: 'aero', title: 'Аэройога', trainer: 'Ольга Крылова', level: 'beginner', spots: 6 },
  { id: 9, day: 'tuesday', time: '19:00', duration: 90, direction: 'hatha', title: 'Классическая Хатха', trainer: 'Анна Петрова', level: 'all', spots: 10 },
  
  // Среда
  { id: 10, day: 'wednesday', time: '07:00', duration: 60, direction: 'hatha', title: 'Утренняя Хатха', trainer: 'Анна Петрова', level: 'beginner', spots: 9 },
  { id: 11, day: 'wednesday', time: '10:00', duration: 60, direction: 'yin', title: 'Инь Йога', trainer: 'Елена Смирнова', level: 'all', spots: 11 },
  { id: 12, day: 'wednesday', time: '14:00', duration: 75, direction: 'vinyasa', title: 'Виньяса Флоу', trainer: 'Мария Иванова', level: 'intermediate', spots: 6 },
  { id: 13, day: 'wednesday', time: '18:00', duration: 60, direction: 'aero', title: 'Аэройога', trainer: 'Ольга Крылова', level: 'intermediate', spots: 4 },
  { id: 14, day: 'wednesday', time: '20:00', duration: 45, direction: 'meditation', title: 'Вечерняя медитация', trainer: 'Елена Смирнова', level: 'all', spots: 14 },
  
  // Четверг
  { id: 15, day: 'thursday', time: '08:00', duration: 75, direction: 'power', title: 'Power Yoga', trainer: 'Дмитрий Волков', level: 'advanced', spots: 5 },
  { id: 16, day: 'thursday', time: '12:00', duration: 60, direction: 'hatha', title: 'Хатха-йога', trainer: 'Анна Петрова', level: 'beginner', spots: 8 },
  { id: 17, day: 'thursday', time: '16:00', duration: 90, direction: 'vinyasa', title: 'Виньяса Флоу', trainer: 'Мария Иванова', level: 'intermediate', spots: 7 },
  { id: 18, day: 'thursday', time: '19:00', duration: 60, direction: 'yin', title: 'Инь Йога', trainer: 'Елена Смирнова', level: 'all', spots: 10 },
  
  // Пятница
  { id: 19, day: 'friday', time: '07:00', duration: 60, direction: 'hatha', title: 'Утренняя Хатха', trainer: 'Анна Петрова', level: 'beginner', spots: 10 },
  { id: 20, day: 'friday', time: '10:00', duration: 60, direction: 'aero', title: 'Аэройога', trainer: 'Ольга Крылова', level: 'beginner', spots: 8 },
  { id: 21, day: 'friday', time: '14:00', duration: 75, direction: 'power', title: 'Power Yoga', trainer: 'Дмитрий Волков', level: 'advanced', spots: 2 },
  { id: 22, day: 'friday', time: '18:00', duration: 90, direction: 'vinyasa', title: 'Вечерняя Виньяса', trainer: 'Мария Иванова', level: 'intermediate', spots: 6 },
  { id: 23, day: 'friday', time: '20:00', duration: 60, direction: 'yin', title: 'Инь Йога', trainer: 'Елена Смирнова', level: 'all', spots: 12 },
  
  // Суббота
  { id: 24, day: 'saturday', time: '09:00', duration: 90, direction: 'hatha', title: 'Утренняя Хатха', trainer: 'Анна Петрова', level: 'all', spots: 15 },
  { id: 25, day: 'saturday', time: '11:00', duration: 75, direction: 'power', title: 'Power Yoga', trainer: 'Дмитрий Волков', level: 'intermediate', spots: 8 },
  { id: 26, day: 'saturday', time: '14:00', duration: 60, direction: 'aero', title: 'Аэройога', trainer: 'Ольга Крылова', level: 'beginner', spots: 10 },
  { id: 27, day: 'saturday', time: '16:00', duration: 60, direction: 'yin', title: 'Инь Йога', trainer: 'Елена Смирнова', level: 'all', spots: 14 },
  { id: 28, day: 'saturday', time: '18:00', duration: 75, direction: 'vinyasa', title: 'Виньяса Флоу', trainer: 'Мария Иванова', level: 'intermediate', spots: 9 },
  
  // Воскресенье
  { id: 29, day: 'sunday', time: '09:00', duration: 90, direction: 'vinyasa', title: 'Воскресная Виньяса', trainer: 'Мария Иванова', level: 'all', spots: 12 },
  { id: 30, day: 'sunday', time: '11:00', duration: 60, direction: 'hatha', title: 'Хатха-йога', trainer: 'Анна Петрова', level: 'beginner', spots: 11 },
  { id: 31, day: 'sunday', time: '14:00', duration: 75, direction: 'power', title: 'Power Yoga', trainer: 'Дмитрий Волков', level: 'advanced', spots: 6 },
  { id: 32, day: 'sunday', time: '16:00', duration: 60, direction: 'aero', title: 'Аэройога', trainer: 'Ольга Крылова', level: 'intermediate', spots: 8 },
  { id: 33, day: 'sunday', time: '18:00', duration: 45, direction: 'meditation', title: 'Вечерняя медитация', trainer: 'Елена Смирнова', level: 'all', spots: 16 }
])

const filteredClasses = computed(() => {
  return classes.value.filter(item => {
    const dayMatch = item.day === selectedDay.value
    const directionMatch = selectedDirection.value === 'all' || item.direction === selectedDirection.value
    return dayMatch && directionMatch
  })
})

const getDirectionColor = (directionId) => {
  const dir = directions.find(d => d.id === directionId)
  return dir ? dir.color : '#6B7280'
}

const getDirectionName = (directionId) => {
  const dir = directions.find(d => d.id === directionId)
  return dir ? dir.name : directionId
}

const getLevelText = (level) => {
  const levels = {
    beginner: 'Новичок',
    intermediate: 'Средний',
    advanced: 'Продвинутый',
    all: 'Все уровни'
  }
  return levels[level] || level
}

const bookClass = (classItem) => {
  alert(`Запись на занятие "${classItem.title}" в ${classItem.time}`)
}

useHead({
  title: 'Расписание - Студия йоги'
})
</script>

<style scoped>
.page-hero {
  background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-primary-light) 100%);
  padding: 120px 0 80px;
  text-align: center;
}

.page-title {
  color: var(--color-white);
  font-size: 3rem;
  margin-bottom: 1rem;
}

.page-subtitle {
  color: rgba(255, 255, 255, 0.9);
  font-size: 1.25rem;
}

.filters-section {
  background: var(--color-white);
  padding: 2rem 0;
  box-shadow: var(--shadow-md);
  position: sticky;
  top: 80px;
  z-index: 100;
}

.filters {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1.5rem;
}

.filter-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.filter-group label {
  font-family: var(--font-heading);
  font-weight: 600;
  color: var(--color-dark);
  font-size: 0.875rem;
}

.day-filter {
  display: flex;
  gap: 0.5rem;
}

.day-btn {
  padding: 0.75rem 1.25rem;
  border: 2px solid var(--color-accent);
  background: var(--color-white);
  border-radius: var(--radius-md);
  font-family: var(--font-heading);
  font-weight: 500;
  color: var(--color-dark);
  cursor: pointer;
  transition: all 0.3s ease;
}

.day-btn:hover {
  border-color: var(--color-primary);
  color: var(--color-primary);
}

.day-btn.active {
  background: var(--color-primary);
  border-color: var(--color-primary);
  color: var(--color-white);
}

.direction-select {
  padding: 0.75rem 1.25rem;
  border: 2px solid var(--color-accent);
  border-radius: var(--radius-md);
  font-family: var(--font-body);
  font-size: 1rem;
  color: var(--color-dark);
  background: var(--color-white);
  cursor: pointer;
  min-width: 200px;
}

.direction-select:focus {
  outline: none;
  border-color: var(--color-primary);
}

.schedule-section {
  padding: 3rem 0;
  background: var(--color-light);
  min-height: 60vh;
}

.schedule-grid {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.class-card {
  display: flex;
  align-items: center;
  gap: 2rem;
  padding: 1.5rem;
  transition: all 0.3s ease;
}

.class-card:hover {
  transform: translateX(5px);
}

.class-time {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: var(--color-accent);
  padding: 1rem 1.5rem;
  border-radius: var(--radius-md);
  min-width: 120px;
}

.time {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--color-primary-dark);
  font-family: var(--font-heading);
}

.duration {
  font-size: 0.875rem;
  color: var(--color-gray);
}

.class-info {
  flex: 1;
}

.class-header {
  display: flex;
  gap: 0.75rem;
  margin-bottom: 0.5rem;
}

.class-direction {
  padding: 0.25rem 0.75rem;
  border-radius: var(--radius-sm);
  color: var(--color-white);
  font-size: 0.875rem;
  font-weight: 500;
}

.class-level {
  padding: 0.25rem 0.75rem;
  border-radius: var(--radius-sm);
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
}

.class-level.beginner {
  background: #D8F3DC;
  color: #1B4332;
}

.class-level.intermediate {
  background: #FFE5D9;
  color: #C55A11;
}

.class-level.advanced {
  background: #FFD6D6;
  color: #C1121F;
}

.class-level.all {
  background: #E0E1DD;
  color: #5A5A5A;
}

.class-title {
  font-size: 1.25rem;
  color: var(--color-dark);
  margin-bottom: 0.5rem;
}

.class-meta {
  display: flex;
  gap: 1.5rem;
  color: var(--color-gray);
  font-size: 0.95rem;
}

.class-meta span {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.low-spots {
  color: var(--color-coral);
  font-weight: 600;
}

.btn-book {
  padding: 12px 24px;
  background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-primary-light) 100%);
  color: var(--color-white);
  border: none;
  border-radius: var(--radius-md);
  font-family: var(--font-heading);
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  white-space: nowrap;
}

.btn-book:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-lg);
}

.no-classes {
  text-align: center;
  padding: 4rem 0;
  color: var(--color-gray);
  font-size: 1.125rem;
}

@media (max-width: 768px) {
  .page-title {
    font-size: 2rem;
  }
  
  .filters {
    flex-direction: column;
    align-items: stretch;
  }
  
  .day-filter {
    flex-wrap: wrap;
  }
  
  .day-btn {
    flex: 1;
    min-width: 60px;
    text-align: center;
  }
  
  .direction-select {
    width: 100%;
  }
  
  .class-card {
    flex-direction: column;
    text-align: center;
    gap: 1rem;
  }
  
  .class-header,
  .class-meta {
    justify-content: center;
  }
  
  .btn-book {
    width: 100%;
  }
}
</style>
