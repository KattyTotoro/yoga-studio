<template>
  <div class="home">
    <!-- Hero Section -->
    <section class="hero">
      <div class="hero-bg"></div>
      <div class="container">
        <div class="hero-content">
          <h1 class="hero-title">
            Найди свою <span class="highlight">внутреннюю гармонию</span>
          </h1>
          <p class="hero-subtitle">
            Современная студия йоги в центре города. 
            Практики для любого уровня подготовки.
          </p>
          <div class="hero-buttons">
            <NuxtLink to="/schedule" class="btn btn-primary">Записаться на занятие</NuxtLink>
            <NuxtLink to="/pricing" class="btn btn-secondary">Узнать цены</NuxtLink>
          </div>
          <div class="hero-stats">
            <div class="stat">
              <span class="stat-number">10+</span>
              <span class="stat-label">Лет опыта</span>
            </div>
            <div class="stat">
              <span class="stat-number">50+</span>
              <span class="stat-label">Занятий в неделю</span>
            </div>
            <div class="stat">
              <span class="stat-number">1000+</span>
              <span class="stat-label">Довольных клиентов</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Преимущества -->
    <section class="section features">
      <div class="container">
        <h2 class="section-title">Почему выбирают нас</h2>
        <p class="section-subtitle">
          Мы создали пространство, где каждый найдёт практику по душе
        </p>
        <div class="grid grid-4">
          <div class="feature-card card">
            <div class="feature-icon">🏆</div>
            <h3>Опытные тренеры</h3>
            <p>Сертифицированные специалисты с международным опытом</p>
          </div>
          <div class="feature-card card">
            <div class="feature-icon">🌿</div>
            <h3>Эко-пространство</h3>
            <p>Натуральные материалы, растения и чистый воздух</p>
          </div>
          <div class="feature-card card">
            <div class="feature-icon">📅</div>
            <h3>Гибкий график</h3>
            <p>Занятия утром, днём и вечером каждый день</p>
          </div>
          <div class="feature-card card">
            <div class="feature-icon">🎯</div>
            <h3>Индивидуальный подход</h3>
            <p>Программы под ваши цели и уровень подготовки</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Направления -->
    <section class="section directions">
      <div class="container">
        <h2 class="section-title">Направления</h2>
        <p class="section-subtitle">
          Выберите практику, которая подходит именно вам
        </p>
        <div class="grid grid-3">
          <div class="direction-card card" v-for="direction in directions" :key="direction.id">
            <div class="direction-image" :style="{ background: direction.color }">
              <span class="direction-emoji">{{ direction.emoji }}</span>
            </div>
            <div class="direction-content">
              <h3>{{ direction.name }}</h3>
              <p>{{ direction.description }}</p>
              <NuxtLink :to="`/schedule?direction=${direction.id}`" class="direction-link">
                Смотреть расписание →
              </NuxtLink>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA Section -->
    <section class="cta-section">
      <div class="container">
        <div class="cta-content card">
          <div class="cta-text">
            <h2>Первое занятие бесплатно</h2>
            <p>Попробуйте любое направление и убедитесь в преимуществах нашей студии</p>
          </div>
          <NuxtLink to="/schedule" class="btn btn-primary">Записаться</NuxtLink>
        </div>
      </div>
    </section>

    <!-- Отзывы -->
    <section class="section testimonials">
      <div class="container">
        <h2 class="section-title">Отзывы наших клиентов</h2>
        <p class="section-subtitle">
          Истории тех, кто уже нашёл свою гармонию
        </p>
        <div class="grid grid-3">
          <div class="testimonial-card card" v-for="review in reviews" :key="review.id">
            <div class="testimonial-rating">⭐⭐⭐⭐⭐</div>
            <p class="testimonial-text">"{{ review.text }}"</p>
            <div class="testimonial-author">
              <div class="author-avatar">{{ review.avatar }}</div>
              <div class="author-info">
                <span class="author-name">{{ review.name }}</span>
                <span class="author-role">{{ review.role }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
const directions = [
  {
    id: 'hatha',
    name: 'Хатха-йога',
    emoji: '🧘',
    color: 'linear-gradient(135deg, #40916C 0%, #2D6A4F 100%)',
    description: 'Классическая йога для укрепления тела и духа. Подходит для начинающих.'
  },
  {
    id: 'vinyasa',
    name: 'Виньяса Флоу',
    emoji: '🌊',
    color: 'linear-gradient(135deg, #5E6472 0%, #3D405A 100%)',
    description: 'Динамичная практика с плавным переходом между асанами.'
  },
  {
    id: 'yin',
    name: 'Инь Йога',
    emoji: '🌙',
    color: 'linear-gradient(135deg, #9D4EDD 0%, #5A189A 100%)',
    description: 'Медленная практика для глубокой растяжки и расслабления.'
  },
  {
    id: 'power',
    name: 'Power Yoga',
    emoji: '💪',
    color: 'linear-gradient(135deg, #E07A5F 0%, #C55A11 100%)',
    description: 'Силовая йога для развития выносливости и мышечного тонуса.'
  },
  {
    id: 'aero',
    name: 'Аэройога',
    emoji: '🎪',
    color: 'linear-gradient(135deg, #F4D35E 0%, #D4A373 100%)',
    description: 'Йога в гамаках. Невесомость и новая глубина практики.'
  },
  {
    id: 'meditation',
    name: 'Медитация',
    emoji: '🕉️',
    color: 'linear-gradient(135deg, #D8F3DC 0%, #95D5B2 100%)',
    description: 'Практики осознанности и дыхательные техники.'
  }
]

const reviews = [
  {
    id: 1,
    text: 'Занимаюсь уже полгода, результаты превзошли все ожидания. Ушли боли в спине, появилась гибкость и внутреннее спокойствие.',
    name: 'Анна Петрова',
    role: 'Занимается 6 месяцев',
    avatar: '👩'
  },
  {
    id: 2,
    text: 'Отличная студия с профессиональными тренерами. Хожу на виньясу и очень довольна. Атмосфера просто волшебная!',
    name: 'Мария Иванова',
    role: 'Занимается 1 год',
    avatar: '👱‍♀️'
  },
  {
    id: 3,
    text: 'Никогда не думал, что йога может быть такой эффективной. Power yoga — это просто огонь! Рекомендую всем.',
    name: 'Алексей Смирнов',
    role: 'Занимается 3 месяца',
    avatar: '👨'
  }
]

useHead({
  title: 'Главная - Студия йоги'
})
</script>

<style scoped>
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  padding: 120px 0 80px;
  overflow: hidden;
}

.hero-bg {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, var(--color-accent) 0%, var(--color-sand) 100%);
  z-index: -1;
}

.hero-bg::before {
  content: '';
  position: absolute;
  top: -50%;
  right: -20%;
  width: 80%;
  height: 150%;
  background: linear-gradient(135deg, rgba(45, 106, 79, 0.1) 0%, rgba(64, 145, 108, 0.05) 100%);
  transform: rotate(-15deg);
  border-radius: 50%;
}

.hero-content {
  max-width: 800px;
}

.hero-title {
  font-size: 4rem;
  font-weight: 700;
  color: var(--color-dark);
  margin-bottom: 1.5rem;
  line-height: 1.1;
}

.hero-title .highlight {
  color: var(--color-primary);
  position: relative;
}

.hero-subtitle {
  font-size: 1.25rem;
  color: var(--color-gray);
  margin-bottom: 2.5rem;
  max-width: 600px;
}

.hero-buttons {
  display: flex;
  gap: 1rem;
  margin-bottom: 4rem;
}

.hero-stats {
  display: flex;
  gap: 4rem;
}

.stat {
  display: flex;
  flex-direction: column;
}

.stat-number {
  font-size: 2.5rem;
  font-weight: 700;
  color: var(--color-primary);
  font-family: var(--font-heading);
}

.stat-label {
  color: var(--color-gray);
  font-size: 0.875rem;
}

.features {
  background: var(--color-white);
}

.feature-card {
  padding: 2rem;
  text-align: center;
}

.feature-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.feature-card h3 {
  margin-bottom: 0.75rem;
  color: var(--color-dark);
}

.feature-card p {
  color: var(--color-gray);
  font-size: 0.95rem;
}

.directions {
  background: var(--color-light);
}

.direction-card {
  overflow: hidden;
}

.direction-image {
  height: 200px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.direction-emoji {
  font-size: 5rem;
  filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.2));
}

.direction-content {
  padding: 1.5rem;
}

.direction-content h3 {
  margin-bottom: 0.75rem;
  color: var(--color-dark);
}

.direction-content p {
  color: var(--color-gray);
  margin-bottom: 1rem;
  font-size: 0.95rem;
}

.direction-link {
  color: var(--color-primary);
  font-weight: 600;
  font-family: var(--font-heading);
}

.direction-link:hover {
  color: var(--color-primary-light);
}

.cta-section {
  padding: 60px 0;
  background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-primary-light) 100%);
}

.cta-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 3rem;
  background: var(--color-white);
}

.cta-text h2 {
  font-size: 2rem;
  margin-bottom: 0.5rem;
  color: var(--color-dark);
}

.cta-text p {
  color: var(--color-gray);
}

.testimonials {
  background: var(--color-white);
}

.testimonial-card {
  padding: 2rem;
}

.testimonial-rating {
  margin-bottom: 1rem;
  font-size: 1.25rem;
}

.testimonial-text {
  font-style: italic;
  color: var(--color-dark);
  margin-bottom: 1.5rem;
  line-height: 1.8;
}

.testimonial-author {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.author-avatar {
  font-size: 2.5rem;
}

.author-info {
  display: flex;
  flex-direction: column;
}

.author-name {
  font-weight: 600;
  color: var(--color-dark);
}

.author-role {
  font-size: 0.875rem;
  color: var(--color-gray);
}

@media (max-width: 992px) {
  .hero-title {
    font-size: 3rem;
  }
  
  .hero-stats {
    gap: 2rem;
  }
  
  .cta-content {
    flex-direction: column;
    text-align: center;
    gap: 1.5rem;
  }
}

@media (max-width: 768px) {
  .hero {
    padding: 100px 0 60px;
  }
  
  .hero-title {
    font-size: 2.5rem;
  }
  
  .hero-subtitle {
    font-size: 1rem;
  }
  
  .hero-buttons {
    flex-direction: column;
  }
  
  .hero-stats {
    flex-direction: column;
    gap: 1.5rem;
  }
  
  .section-title {
    font-size: 2rem;
  }
}
</style>
