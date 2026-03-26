<template>
  <div class="trainers-page">
    <!-- Hero -->
    <section class="page-hero">
      <div class="container">
        <h1 class="page-title">Наши тренеры</h1>
        <p class="page-subtitle">Профессиональные инструкторы, которые помогут вам на пути к гармонии</p>
      </div>
    </section>

    <!-- Тренеры -->
    <section class="trainers-section">
      <div class="container">
        <div class="trainers-grid">
          <div 
            v-for="trainer in trainers" 
            :key="trainer.id"
            class="trainer-card card"
          >
            <div class="trainer-photo" :style="{ background: trainer.color }">
              <span class="trainer-avatar">{{ trainer.avatar }}</span>
            </div>
            <div class="trainer-info">
              <h3 class="trainer-name">{{ trainer.name }}</h3>
              <p class="trainer-role">{{ trainer.role }}</p>
              <div class="trainer-specialties">
                <span 
                  v-for="spec in trainer.specialties" 
                  :key="spec"
                  class="specialty-tag"
                >
                  {{ spec }}
                </span>
              </div>
              <p class="trainer-bio">{{ trainer.bio }}</p>
              <div class="trainer-stats">
                <div class="stat">
                  <span class="stat-value">{{ trainer.experience }}+</span>
                  <span class="stat-label">Лет опыта</span>
                </div>
                <div class="stat">
                  <span class="stat-value">{{ trainer.students }}+</span>
                  <span class="stat-label">Учеников</span>
                </div>
                <div class="stat">
                  <span class="stat-value">{{ trainer.classes }}+</span>
                  <span class="stat-label">Занятий</span>
                </div>
              </div>
              <div class="trainer-social">
                <a href="#" v-if="trainer.instagram" aria-label="Instagram">📷</a>
                <a href="#" v-if="trainer.telegram" aria-label="Telegram">✈️</a>
                <a href="#" v-if="trainer.email" aria-label="Email">✉️</a>
              </div>
              <button class="btn btn-secondary" @click="bookWithTrainer(trainer)">
                Записаться на занятие
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Цитата -->
    <section class="quote-section">
      <div class="container">
        <div class="quote-content">
          <blockquote>
            «Йога — это не о том, чтобы коснуться пальцев ног. Это о том, что вы узнаёте на пути вниз»
          </blockquote>
          <cite>— Джана Харрисон</cite>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
const trainers = ref([
  {
    id: 1,
    name: 'Анна Петрова',
    role: 'Ведущий инструктор Хатха-йоги',
    avatar: '👩‍🦰',
    color: 'linear-gradient(135deg, #40916C 0%, #2D6A4F 100%)',
    specialties: ['Хатха-йога', 'Медитация', 'Пранаяма'],
    bio: 'Анна практикует йогу более 12 лет. Прошла обучение в Индии в школе Sivananda. Специализируется на классической Хатха-йоге и медитативных практиках. Помогает ученикам найти баланс между телом и умом.',
    experience: 12,
    students: 500,
    classes: 3000,
    instagram: true,
    telegram: true,
    email: true
  },
  {
    id: 2,
    name: 'Мария Иванова',
    role: 'Инструктор Виньяса Флоу',
    avatar: '👱‍♀️',
    color: 'linear-gradient(135deg, #5E6472 0%, #3D405A 100%)',
    specialties: ['Виньяса Флоу', 'Power Yoga', 'Акробатика'],
    bio: 'Мария — сертифицированный преподаватель Yoga Alliance RYT-500. Её динамичные классы сочетают силу, гибкость и творческий подход. Любимая фраза: «Движение — это жизнь».',
    experience: 8,
    students: 350,
    classes: 2000,
    instagram: true,
    telegram: false,
    email: true
  },
  {
    id: 3,
    name: 'Дмитрий Волков',
    role: 'Инструктор Power Yoga',
    avatar: '👨',
    color: 'linear-gradient(135deg, #E07A5F 0%, #C55A11 100%)',
    specialties: ['Power Yoga', 'Аштанга', 'Функциональный тренинг'],
    bio: 'Дмитрий пришёл в йогу из большого спорта. Мастер спорта по гимнастике. Его классы — это вызов для тела и духа. Помогает развить силу, выносливость и ментальную устойчивость.',
    experience: 6,
    students: 280,
    classes: 1500,
    instagram: true,
    telegram: true,
    email: false
  },
  {
    id: 4,
    name: 'Елена Смирнова',
    role: 'Инструктор Инь-йоги и медитации',
    avatar: '👩‍🦳',
    color: 'linear-gradient(135deg, #9D4EDD 0%, #5A189A 100%)',
    specialties: ['Инь Йога', 'Медитация', 'Йога-нидра'],
    bio: 'Елена — психолог по образованию, объединяет йогу и mindfulness. Её классы помогают снять стресс, улучшить сон и найти внутреннее спокойствие. Автор курса «Йога для города».',
    experience: 10,
    students: 420,
    classes: 2500,
    instagram: false,
    telegram: true,
    email: true
  },
  {
    id: 5,
    name: 'Ольга Крылова',
    role: 'Инструктор Аэройоги',
    avatar: '👩‍🦱',
    color: 'linear-gradient(135deg, #F4D35E 0%, #D4A373 100%)',
    specialties: ['Аэройога', 'Акробатика', 'Растяжка'],
    bio: 'Ольга — бывшая воздушная гимнастка. Привнесла в студию уникальные методики работы в гамаках. Её классы — это полёт, свобода и радость движения.',
    experience: 5,
    students: 200,
    classes: 1000,
    instagram: true,
    telegram: true,
    email: true
  },
  {
    id: 6,
    name: 'Алексей Морозов',
    role: 'Инструктор Хатха-йоги для начинающих',
    avatar: '🧔',
    color: 'linear-gradient(135deg, #95D5B2 0%, #52B788 100%)',
    specialties: ['Хатха-йога', 'Терапевтическая йога', 'Работа с осанкой'],
    bio: 'Алексей специализируется на работе с новичками и людьми с ограничениями по здоровью. Бережный подход, внимание к деталям и адаптация практик под каждого ученика.',
    experience: 7,
    students: 310,
    classes: 1800,
    instagram: false,
    telegram: true,
    email: true
  }
])

const bookWithTrainer = (trainer) => {
  alert(`Запись к тренеру ${trainer.name}. Выберите удобное время в расписании.`)
}

useHead({
  title: 'Тренеры - Студия йоги'
})
</script>

<style scoped>
.page-hero {
  background: linear-gradient(135deg, #5E6472 0%, #3D405A 100%);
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
  max-width: 700px;
  margin: 0 auto;
}

.trainers-section {
  padding: 4rem 0;
  background: var(--color-light);
}

.trainers-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 2rem;
}

.trainer-card {
  display: flex;
  overflow: hidden;
}

.trainer-photo {
  width: 200px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.trainer-avatar {
  font-size: 8rem;
  filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.2));
}

.trainer-info {
  padding: 2rem;
  flex: 1;
  display: flex;
  flex-direction: column;
}

.trainer-name {
  font-size: 1.5rem;
  color: var(--color-dark);
  margin-bottom: 0.5rem;
}

.trainer-role {
  color: var(--color-primary);
  font-weight: 500;
  margin-bottom: 1rem;
}

.trainer-specialties {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.specialty-tag {
  background: var(--color-accent);
  color: var(--color-primary-dark);
  padding: 0.25rem 0.75rem;
  border-radius: var(--radius-2xl);
  font-size: 0.875rem;
  font-weight: 500;
}

.trainer-bio {
  color: var(--color-gray);
  line-height: 1.8;
  margin-bottom: 1.5rem;
  flex: 1;
}

.trainer-stats {
  display: flex;
  gap: 2rem;
  padding: 1rem 0;
  border-top: 1px solid var(--color-accent);
  border-bottom: 1px solid var(--color-accent);
  margin-bottom: 1rem;
}

.trainer-stats .stat {
  display: flex;
  flex-direction: column;
}

.stat-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--color-primary);
  font-family: var(--font-heading);
}

.stat-label {
  font-size: 0.75rem;
  color: var(--color-gray);
}

.trainer-social {
  display: flex;
  gap: 1rem;
  margin-bottom: 1rem;
}

.trainer-social a {
  font-size: 1.5rem;
  transition: transform 0.3s ease;
}

.trainer-social a:hover {
  transform: scale(1.2);
}

.trainer-info .btn {
  align-self: flex-start;
}

.quote-section {
  padding: 6rem 0;
  background: linear-gradient(135deg, var(--color-sand) 0%, #F4E4BA 100%);
}

.quote-content {
  text-align: center;
  max-width: 800px;
  margin: 0 auto;
}

.quote-content blockquote {
  font-size: 1.75rem;
  font-style: italic;
  color: var(--color-dark);
  line-height: 1.6;
  margin-bottom: 1.5rem;
  font-family: var(--font-heading);
}

.quote-content cite {
  font-size: 1.125rem;
  color: var(--color-gray);
  font-style: normal;
}

@media (max-width: 992px) {
  .trainers-grid {
    grid-template-columns: 1fr;
  }
  
  .trainer-card {
    flex-direction: column;
  }
  
  .trainer-photo {
    width: 100%;
    height: 200px;
  }
  
  .trainer-avatar {
    font-size: 6rem;
  }
}

@media (max-width: 768px) {
  .page-title {
    font-size: 2rem;
  }
  
  .trainer-stats {
    gap: 1rem;
  }
  
  .stat-value {
    font-size: 1.25rem;
  }
  
  .quote-content blockquote {
    font-size: 1.25rem;
  }
}
</style>
