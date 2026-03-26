<template>
  <div class="blog-page">
    <!-- Hero -->
    <section class="page-hero">
      <div class="container">
        <h1 class="page-title">Блог</h1>
        <p class="page-subtitle">Статьи о йоге, здоровье и осознанной жизни</p>
      </div>
    </section>

    <!-- Категории -->
    <section class="categories-section">
      <div class="container">
        <div class="categories">
          <button 
            :class="['category-btn', { active: selectedCategory === 'all' }]"
            @click="selectedCategory = 'all'"
          >
            Все
          </button>
          <button 
            v-for="cat in categories" 
            :key="cat.id"
            :class="['category-btn', { active: selectedCategory === cat.id }]"
            @click="selectedCategory = cat.id"
          >
            {{ cat.name }}
          </button>
        </div>
      </div>
    </section>

    <!-- Статьи -->
    <section class="articles-section">
      <div class="container">
        <div class="articles-grid">
          <article 
            v-for="article in filteredArticles" 
            :key="article.id"
            class="article-card card"
          >
            <div class="article-image" :style="{ background: article.imageColor }">
              <span class="article-emoji">{{ article.emoji }}</span>
              <span class="article-category">{{ getCategoryName(article.category) }}</span>
            </div>
            <div class="article-content">
              <div class="article-meta">
                <span class="article-date">{{ article.date }}</span>
                <span class="article-read-time">⏱️ {{ article.readTime }} мин</span>
              </div>
              <h3 class="article-title">{{ article.title }}</h3>
              <p class="article-excerpt">{{ article.excerpt }}</p>
              <div class="article-footer">
                <div class="article-author">
                  <span class="author-avatar">{{ article.authorAvatar }}</span>
                  <span class="author-name">{{ article.author }}</span>
                </div>
                <button class="btn-read" @click="readArticle(article)">
                  Читать →
                </button>
              </div>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- Подписка -->
    <section class="subscribe-section">
      <div class="container">
        <div class="subscribe-content card">
          <div class="subscribe-text">
            <h2>Подпишитесь на рассылку</h2>
            <p>Получайте новые статьи и советы по йоге прямо на почту</p>
          </div>
          <form class="subscribe-form" @submit.prevent="subscribe">
            <input type="email" placeholder="Ваш email" required />
            <button type="submit" class="btn btn-primary">Подписаться</button>
          </form>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
const selectedCategory = ref('all')

const categories = [
  { id: 'practice', name: 'Практика' },
  { id: 'health', name: 'Здоровье' },
  { id: 'meditation', name: 'Медитация' },
  { id: 'nutrition', name: 'Питание' },
  { id: 'lifestyle', name: 'Образ жизни' }
]

const articles = ref([
  {
    id: 1,
    title: '10 основных асан для начинающих',
    excerpt: 'Полный гид по базовым позам йоги с подробными инструкциями и рекомендациями для новичков.',
    category: 'practice',
    date: '25 марта 2026',
    readTime: 8,
    author: 'Анна Петрова',
    authorAvatar: '👩‍🦰',
    emoji: '🧘',
    imageColor: 'linear-gradient(135deg, #40916C 0%, #2D6A4F 100%)'
  },
  {
    id: 2,
    title: 'Как йога помогает справиться со стрессом',
    excerpt: 'Научное обоснование влияния йоги на нервную систему. Практические техники для снятия напряжения.',
    category: 'health',
    date: '22 марта 2026',
    readTime: 6,
    author: 'Елена Смирнова',
    authorAvatar: '👩‍🦳',
    emoji: '🧠',
    imageColor: 'linear-gradient(135deg, #5E6472 0%, #3D405A 100%)'
  },
  {
    id: 3,
    title: 'Утренняя медитация: с чего начать',
    excerpt: 'Простое руководство по созданию утренней медитативной практики. Техники для концентрации и спокойствия.',
    category: 'meditation',
    date: '20 марта 2026',
    readTime: 5,
    author: 'Елена Смирнова',
    authorAvatar: '👩‍🦳',
    emoji: '🌅',
    imageColor: 'linear-gradient(135deg, #F4D35E 0%, #D4A373 100%)'
  },
  {
    id: 4,
    title: 'Йога и питание: аюрведический подход',
    excerpt: 'Основы аюрведы для практиков йоги. Как определить свою дошу и подобрать правильное питание.',
    category: 'nutrition',
    date: '18 марта 2026',
    readTime: 10,
    author: 'Анна Петрова',
    authorAvatar: '👩‍🦰',
    emoji: '🥗',
    imageColor: 'linear-gradient(135deg, #95D5B2 0%, #52B788 100%)'
  },
  {
    id: 5,
    title: 'Йога для офисных работников',
    excerpt: 'Комплекс упражнений для снятия напряжения после рабочего дня. Практики для офиса и дома.',
    category: 'lifestyle',
    date: '15 марта 2026',
    readTime: 7,
    author: 'Дмитрий Волков',
    authorAvatar: '👨',
    emoji: '💼',
    imageColor: 'linear-gradient(135deg, #E07A5F 0%, #C55A11 100%)'
  },
  {
    id: 6,
    title: 'Дыхательные практики для энергии',
    excerpt: 'Пранаямы для повышения жизненного тонуса. Техники дыхания для бодрости и концентрации.',
    category: 'practice',
    date: '12 марта 2026',
    readTime: 6,
    author: 'Мария Иванова',
    authorAvatar: '👱‍♀️',
    emoji: '🌬️',
    imageColor: 'linear-gradient(135deg, #9D4EDD 0%, #5A189A 100%)'
  },
  {
    id: 7,
    title: 'Как улучшить гибкость позвоночника',
    excerpt: 'Эффективные асаны для здоровья спины. Безопасный подход к развитию гибкости.',
    category: 'health',
    date: '10 марта 2026',
    readTime: 8,
    author: 'Алексей Морозов',
    authorAvatar: '🧔',
    emoji: '🦴',
    imageColor: 'linear-gradient(135deg, #40916C 0%, #2D6A4F 100%)'
  },
  {
    id: 8,
    title: 'Вечерняя йога для качественного сна',
    excerpt: 'Расслабляющий комплекс перед сном. Как йога помогает бороться с бессонницей.',
    category: 'meditation',
    date: '8 марта 2026',
    readTime: 5,
    author: 'Елена Смирнова',
    authorAvatar: '👩‍🦳',
    emoji: '🌙',
    imageColor: 'linear-gradient(135deg, #5E6472 0%, #3D405A 100%)'
  },
  {
    id: 9,
    title: 'Зелёные смузи для детокса',
    excerpt: 'Рецепты полезных смузи для очищения организма. Советы по сочетанию ингредиентов.',
    category: 'nutrition',
    date: '5 марта 2026',
    readTime: 4,
    author: 'Ольга Крылова',
    authorAvatar: '👩‍🦱',
    emoji: '🥤',
    imageColor: 'linear-gradient(135deg, #95D5B2 0%, #52B788 100%)'
  }
])

const filteredArticles = computed(() => {
  if (selectedCategory.value === 'all') {
    return articles.value
  }
  return articles.value.filter(article => article.category === selectedCategory.value)
})

const getCategoryName = (categoryId) => {
  const cat = categories.find(c => c.id === categoryId)
  return cat ? cat.name : categoryId
}

const readArticle = (article) => {
  alert(`Открытие статьи: "${article.title}"`)
}

const subscribe = () => {
  alert('Спасибо за подписку на блог!')
}

useHead({
  title: 'Блог - Студия йоги'
})
</script>

<style scoped>
.page-hero {
  background: linear-gradient(135deg, #9D4EDD 0%, #5A189A 100%);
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

.categories-section {
  background: var(--color-white);
  padding: 1.5rem 0;
  box-shadow: var(--shadow-sm);
  position: sticky;
  top: 80px;
  z-index: 100;
}

.categories {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
  justify-content: center;
}

.category-btn {
  padding: 0.75rem 1.5rem;
  border: 2px solid var(--color-accent);
  background: var(--color-white);
  border-radius: var(--radius-2xl);
  font-family: var(--font-heading);
  font-weight: 500;
  color: var(--color-dark);
  cursor: pointer;
  transition: all 0.3s ease;
}

.category-btn:hover {
  border-color: var(--color-primary);
  color: var(--color-primary);
}

.category-btn.active {
  background: var(--color-primary);
  border-color: var(--color-primary);
  color: var(--color-white);
}

.articles-section {
  padding: 3rem 0;
  background: var(--color-light);
}

.articles-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
}

.article-card {
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.article-image {
  height: 200px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

.article-emoji {
  font-size: 5rem;
  filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.2));
}

.article-category {
  position: absolute;
  top: 1rem;
  left: 1rem;
  background: rgba(255, 255, 255, 0.95);
  padding: 0.25rem 0.75rem;
  border-radius: var(--radius-2xl);
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  color: var(--color-primary-dark);
}

.article-content {
  padding: 1.5rem;
  flex: 1;
  display: flex;
  flex-direction: column;
}

.article-meta {
  display: flex;
  gap: 1rem;
  font-size: 0.875rem;
  color: var(--color-gray);
  margin-bottom: 0.75rem;
}

.article-title {
  font-size: 1.25rem;
  color: var(--color-dark);
  margin-bottom: 0.75rem;
  line-height: 1.4;
}

.article-excerpt {
  color: var(--color-gray);
  line-height: 1.7;
  margin-bottom: 1.5rem;
  flex: 1;
}

.article-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 1rem;
  border-top: 1px solid var(--color-accent);
}

.article-author {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.author-avatar {
  font-size: 1.5rem;
}

.author-name {
  font-size: 0.875rem;
  color: var(--color-dark);
  font-weight: 500;
}

.btn-read {
  background: none;
  border: none;
  color: var(--color-primary);
  font-family: var(--font-heading);
  font-weight: 600;
  cursor: pointer;
  transition: color 0.3s ease;
}

.btn-read:hover {
  color: var(--color-primary-light);
}

.subscribe-section {
  padding: 4rem 0;
  background: var(--color-white);
}

.subscribe-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 2.5rem;
  background: linear-gradient(135deg, var(--color-accent) 0%, rgba(216, 243, 220, 0.5) 100%);
}

.subscribe-text h2 {
  font-size: 1.75rem;
  color: var(--color-dark);
  margin-bottom: 0.5rem;
}

.subscribe-text p {
  color: var(--color-gray);
}

.subscribe-form {
  display: flex;
  gap: 0.75rem;
}

.subscribe-form input {
  padding: 14px 20px;
  border: 2px solid var(--color-primary);
  border-radius: var(--radius-md);
  font-family: var(--font-body);
  font-size: 1rem;
  min-width: 300px;
}

.subscribe-form input:focus {
  outline: none;
  border-color: var(--color-primary-dark);
}

@media (max-width: 992px) {
  .articles-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 768px) {
  .page-title {
    font-size: 2rem;
  }
  
  .articles-grid {
    grid-template-columns: 1fr;
  }
  
  .subscribe-content {
    flex-direction: column;
    text-align: center;
    gap: 1.5rem;
  }
  
  .subscribe-form {
    flex-direction: column;
    width: 100%;
  }
  
  .subscribe-form input {
    width: 100%;
  }
  
  .subscribe-form .btn {
    width: 100%;
  }
}
</style>
