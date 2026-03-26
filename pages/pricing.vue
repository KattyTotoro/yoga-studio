<template>
  <div class="pricing-page">
    <!-- Hero -->
    <section class="page-hero">
      <div class="container">
        <h1 class="page-title">Абонементы</h1>
        <p class="page-subtitle">Выберите подходящий вариант посещения</p>
      </div>
    </section>

    <!-- Карточки тарифов -->
    <section class="pricing-section">
      <div class="container">
        <div class="pricing-grid">
          <div 
            v-for="plan in plans" 
            :key="plan.id"
            class="pricing-card card"
            :class="{ 'popular': plan.popular }"
          >
            <div v-if="plan.popular" class="popular-badge">Популярный</div>
            <div class="pricing-header">
              <h3 class="plan-name">{{ plan.name }}</h3>
              <div class="plan-price">
                <span class="price">{{ plan.price }}</span>
                <span class="period">{{ plan.period }}</span>
              </div>
            </div>
            <ul class="plan-features">
              <li v-for="feature in plan.features" :key="feature">
                <span class="check">✓</span> {{ feature }}
              </li>
            </ul>
            <button class="btn btn-primary" @click="selectPlan(plan)">
              Выбрать тариф
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- Сравнение -->
    <section class="comparison-section">
      <div class="container">
        <h2 class="section-title">Сравнение тарифов</h2>
        <div class="comparison-table-wrapper">
          <table class="comparison-table">
            <thead>
              <tr>
                <th>Возможности</th>
                <th v-for="plan in plans" :key="plan.id">{{ plan.name }}</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>Срок действия</td>
                <td v-for="plan in plans" :key="plan.id">{{ plan.validity }}</td>
              </tr>
              <tr>
                <td>Посещений в месяц</td>
                <td v-for="plan in plans" :key="plan.id">{{ plan.visitsPerMonth }}</td>
              </tr>
              <tr>
                <td>Любые направления</td>
                <td v-for="plan in plans" :key="plan.id">
                  <span class="check-icon" v-if="plan.unlimitedDirections">✓</span>
                  <span class="cross-icon" v-else>✕</span>
                </td>
              </tr>
              <tr>
                <td>Заморозка</td>
                <td v-for="plan in plans" :key="plan.id">
                  <span class="check-icon" v-if="plan.freeze">✓</span>
                  <span class="cross-icon" v-else>✕</span>
                </td>
              </tr>
              <tr>
                <td>Гостевой визит</td>
                <td v-for="plan in plans" :key="plan.id">
                  <span class="check-icon" v-if="plan.guestVisit">✓</span>
                  <span class="cross-icon" v-else>✕</span>
                </td>
              </tr>
              <tr>
                <td>Персональная тренировка</td>
                <td v-for="plan in plans" :key="plan.id">
                  <span class="check-icon" v-if="plan.personalTraining">✓</span>
                  <span class="cross-icon" v-else>✕</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- FAQ -->
    <section class="faq-section">
      <div class="container">
        <h2 class="section-title">Частые вопросы</h2>
        <div class="faq-grid">
          <div 
            v-for="faq in faqs" 
            :key="faq.id"
            class="faq-card card"
            @click="toggleFaq(faq.id)"
          >
            <div class="faq-question">
              <h4>{{ faq.question }}</h4>
              <span class="faq-toggle">{{ faq.open ? '−' : '+' }}</span>
            </div>
            <div v-if="faq.open" class="faq-answer">
              {{ faq.answer }}
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
const plans = ref([
  {
    id: 1,
    name: 'Старт',
    price: '3 900 ₽',
    period: '/ месяц',
    popular: false,
    features: [
      '8 посещений в месяц',
      'Любые групповые занятия',
      'Вводный инструктаж',
      'Доступ к раздевалкам'
    ],
    validity: '30 дней',
    visitsPerMonth: '8',
    unlimitedDirections: false,
    freeze: false,
    guestVisit: false,
    personalTraining: false
  },
  {
    id: 2,
    name: 'Базовый',
    price: '6 900 ₽',
    period: '/ месяц',
    popular: true,
    features: [
      '12 посещений в месяц',
      'Все направления йоги',
      'Персональная программа',
      'Заморозка 7 дней',
      'Скидка 10% на доп. услуги'
    ],
    validity: '45 дней',
    visitsPerMonth: '12',
    unlimitedDirections: true,
    freeze: true,
    guestVisit: false,
    personalTraining: false
  },
  {
    id: 3,
    name: 'Безлимит',
    price: '9 900 ₽',
    period: '/ месяц',
    popular: false,
    features: [
      'Безлимитные посещения',
      'Все направления йоги',
      'Заморозка 14 дней',
      'Гостевой визит для друга',
      'Скидка 15% на доп. услуги',
      'Приоритетная запись'
    ],
    validity: '60 дней',
    visitsPerMonth: '∞',
    unlimitedDirections: true,
    freeze: true,
    guestVisit: true,
    personalTraining: false
  },
  {
    id: 4,
    name: 'VIP',
    price: '19 900 ₽',
    period: '/ месяц',
    popular: false,
    features: [
      'Безлимитные посещения',
      'Все направления йоги',
      '2 персональные тренировки',
      'Заморозка 30 дней',
      'Гостевые визиты',
      'Скидка 20% на доп. услуги',
      'Индивидуальный план питания'
    ],
    validity: '90 дней',
    visitsPerMonth: '∞',
    unlimitedDirections: true,
    freeze: true,
    guestVisit: true,
    personalTraining: true
  }
])

const faqs = ref([
  {
    id: 1,
    question: 'Можно ли заморозить абонемент?',
    answer: 'Да, в тарифах «Базовый», «Безлимит» и «VIP» доступна заморозка на 7, 14 и 30 дней соответственно. Заморозка позволяет продлить срок действия абонемента на период паузы.',
    open: false
  },
  {
    id: 2,
    question: 'Можно ли посещать любые направления?',
    answer: 'В тарифах «Базовый», «Безлимит» и «VIP» доступен доступ ко всем направлениям йоги. В тарифе «Старт» — только базовые групповые занятия.',
    open: false
  },
  {
    id: 3,
    question: 'Что происходит по истечении срока абонемента?',
    answer: 'По истечении срока действия абонемент автоматически сгорает. Вы можете продлить его, купив новый абонемент по действующим ценам.',
    open: false
  },
  {
    id: 4,
    question: 'Можно ли вернуть абонемент?',
    answer: 'Возврат абонемента возможен в течение 14 дней с момента покупки при условии, что вы не использовали ни одного посещения.',
    open: false
  },
  {
    id: 5,
    question: 'Есть ли скидки для студентов и пенсионеров?',
    answer: 'Да, мы предоставляем скидку 10% на все абонементы для студентов дневной формы обучения и пенсионеров при предъявлении соответствующего документа.',
    open: false
  }
])

const toggleFaq = (id) => {
  const faq = faqs.value.find(f => f.id === id)
  if (faq) {
    faq.open = !faq.open
  }
}

const selectPlan = (plan) => {
  alert(`Выбран тариф "${plan.name}". Для оформления обратитесь к администратору.`)
}

useHead({
  title: 'Абонементы - Студия йоги'
})
</script>

<style scoped>
.page-hero {
  background: linear-gradient(135deg, var(--color-coral) 0%, #E67E50 100%);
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

.pricing-section {
  padding: 4rem 0;
  background: var(--color-light);
}

.pricing-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1.5rem;
}

.pricing-card {
  padding: 2rem;
  position: relative;
  display: flex;
  flex-direction: column;
}

.pricing-card.popular {
  border: 2px solid var(--color-primary);
  transform: scale(1.05);
}

.popular-badge {
  position: absolute;
  top: -12px;
  left: 50%;
  transform: translateX(-50%);
  background: var(--color-primary);
  color: var(--color-white);
  padding: 0.5rem 1rem;
  border-radius: var(--radius-2xl);
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
}

.pricing-header {
  text-align: center;
  margin-bottom: 1.5rem;
  padding-bottom: 1.5rem;
  border-bottom: 1px solid var(--color-accent);
}

.plan-name {
  font-size: 1.5rem;
  color: var(--color-dark);
  margin-bottom: 1rem;
}

.plan-price {
  display: flex;
  align-items: baseline;
  justify-content: center;
}

.price {
  font-size: 2.5rem;
  font-weight: 700;
  color: var(--color-primary);
  font-family: var(--font-heading);
}

.period {
  color: var(--color-gray);
  font-size: 1rem;
  margin-left: 0.25rem;
}

.plan-features {
  list-style: none;
  margin-bottom: 2rem;
  flex: 1;
}

.plan-features li {
  padding: 0.75rem 0;
  display: flex;
  align-items: flex-start;
  gap: 0.75rem;
  color: var(--color-dark);
}

.plan-features li .check {
  color: var(--color-primary);
  font-weight: 700;
  flex-shrink: 0;
}

.pricing-card .btn {
  width: 100%;
}

.comparison-section {
  padding: 4rem 0;
  background: var(--color-white);
}

.comparison-table-wrapper {
  overflow-x: auto;
}

.comparison-table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 2rem;
}

.comparison-table th,
.comparison-table td {
  padding: 1rem;
  text-align: center;
  border-bottom: 1px solid var(--color-accent);
}

.comparison-table th {
  font-family: var(--font-heading);
  font-weight: 600;
  color: var(--color-dark);
  background: var(--color-light);
}

.comparison-table td:first-child,
.comparison-table th:first-child {
  text-align: left;
  font-weight: 500;
}

.check-icon {
  color: var(--color-primary);
  font-weight: 700;
  font-size: 1.25rem;
}

.cross-icon {
  color: var(--color-gray);
  font-size: 1.25rem;
}

.faq-section {
  padding: 4rem 0;
  background: var(--color-light);
}

.faq-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.5rem;
  margin-top: 2rem;
}

.faq-card {
  padding: 1.5rem;
  cursor: pointer;
  transition: all 0.3s ease;
}

.faq-card:hover {
  box-shadow: var(--shadow-lg);
}

.faq-question {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 1rem;
}

.faq-question h4 {
  font-size: 1.125rem;
  color: var(--color-dark);
}

.faq-toggle {
  font-size: 1.5rem;
  color: var(--color-primary);
  font-weight: 300;
  flex-shrink: 0;
}

.faq-answer {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid var(--color-accent);
  color: var(--color-gray);
  line-height: 1.8;
}

@media (max-width: 1200px) {
  .pricing-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .pricing-card.popular {
    transform: none;
  }
}

@media (max-width: 768px) {
  .page-title {
    font-size: 2rem;
  }
  
  .pricing-grid {
    grid-template-columns: 1fr;
  }
  
  .faq-grid {
    grid-template-columns: 1fr;
  }
  
  .comparison-table {
    font-size: 0.875rem;
  }
  
  .comparison-table th,
  .comparison-table td {
    padding: 0.75rem 0.5rem;
  }
}
</style>
