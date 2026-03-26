<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-grid">
        <div class="footer-section">
          <div class="footer-logo">
            <span class="logo-icon">🧘</span>
            <span class="logo-text">Yoga Studio</span>
          </div>
          <p class="footer-desc">
            Студия йоги для гармонии тела и души. Профессиональные тренеры, 
            современные методики и уютная атмосфера.
          </p>
          <div class="social-links">
            <a href="#" aria-label="Instagram">📷</a>
            <a href="#" aria-label="Facebook">📘</a>
            <a href="#" aria-label="Telegram">✈️</a>
            <a href="#" aria-label="YouTube">📹</a>
          </div>
        </div>
        
        <div class="footer-section">
          <h4>Навигация</h4>
          <ul>
            <li><NuxtLink to="/schedule">Расписание</NuxtLink></li>
            <li><NuxtLink to="/pricing">Абонементы</NuxtLink></li>
            <li><NuxtLink to="/trainers">Тренеры</NuxtLink></li>
            <li><NuxtLink to="/blog">Блог</NuxtLink></li>
          </ul>
        </div>
        
        <div class="footer-section">
          <h4>Контакты</h4>
          <ul class="contact-list">
            <li>📍 ул. Примерная, 123</li>
            <li>📞 +7 (999) 123-45-67</li>
            <li>✉️ info@yogastudio.ru</li>
            <li>🕐 Ежедневно 7:00 - 22:00</li>
          </ul>
        </div>
        
        <div class="footer-section">
          <h4>Подписка</h4>
          <p>Получайте новости и специальные предложения</p>
          <form class="subscribe-form" @submit.prevent="subscribe">
            <input type="email" placeholder="Ваш email" required />
            <button type="submit" class="btn btn-primary">OK</button>
          </form>
        </div>
      </div>
      
      <div class="footer-bottom">
        <p>&copy; 2026 Yoga Studio. Все права защищены.</p>
      </div>
    </div>
  </footer>
</template>

<script setup>
const subscribe = () => {
  alert('Спасибо за подписку!')
}
</script>

<style scoped>
.footer {
  background: var(--color-dark);
  color: var(--color-light);
  padding: 60px 0 30px;
  margin-top: 80px;
}

.footer-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 2rem;
  margin-bottom: 3rem;
}

.footer-section h4 {
  color: var(--color-white);
  font-size: 1.125rem;
  margin-bottom: 1.25rem;
}

.footer-logo {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-family: var(--font-heading);
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--color-white);
  margin-bottom: 1rem;
}

.footer-desc {
  color: rgba(255, 255, 255, 0.8);
  line-height: 1.8;
  margin-bottom: 1.5rem;
}

.social-links {
  display: flex;
  gap: 1rem;
}

.social-links a {
  font-size: 1.5rem;
  transition: transform 0.3s ease;
}

.social-links a:hover {
  transform: scale(1.2);
}

.footer-section ul {
  list-style: none;
}

.footer-section ul li {
  margin-bottom: 0.75rem;
}

.footer-section a {
  color: rgba(255, 255, 255, 0.8);
  transition: color 0.3s ease;
}

.footer-section a:hover {
  color: var(--color-accent);
}

.contact-list li {
  color: rgba(255, 255, 255, 0.8);
}

.subscribe-form {
  display: flex;
  gap: 0.5rem;
  margin-top: 1rem;
}

.subscribe-form input {
  flex: 1;
  padding: 12px;
  border: none;
  border-radius: var(--radius-sm);
  font-family: var(--font-body);
}

.footer-bottom {
  text-align: center;
  padding-top: 2rem;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  color: rgba(255, 255, 255, 0.6);
}

@media (max-width: 992px) {
  .footer-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 576px) {
  .footer-grid {
    grid-template-columns: 1fr;
  }
  
  .subscribe-form {
    flex-direction: column;
  }
}
</style>
