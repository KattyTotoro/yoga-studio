<template>
  <header class="header">
    <div class="container">
      <nav class="nav">
        <NuxtLink to="/" class="logo">
          <span class="logo-icon">🧘</span>
          <span class="logo-text">Yoga Studio</span>
        </NuxtLink>
        
        <ul class="nav-menu" :class="{ 'nav-menu--active': mobileMenuOpen }">
          <li><NuxtLink to="/" @click="closeMobileMenu">Главная</NuxtLink></li>
          <li><NuxtLink to="/schedule" @click="closeMobileMenu">Расписание</NuxtLink></li>
          <li><NuxtLink to="/pricing" @click="closeMobileMenu">Абонементы</NuxtLink></li>
          <li><NuxtLink to="/trainers" @click="closeMobileMenu">Тренеры</NuxtLink></li>
          <li><NuxtLink to="/blog" @click="closeMobileMenu">Блог</NuxtLink></li>
        </ul>
        
        <button class="nav-toggle" @click="toggleMobileMenu" aria-label="Меню">
          <span></span>
          <span></span>
          <span></span>
        </button>
      </nav>
    </div>
  </header>
</template>

<script setup>
const mobileMenuOpen = ref(false)

const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}
</script>

<style scoped>
.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  background: var(--color-white);
  box-shadow: var(--shadow-sm);
  z-index: 1000;
}

.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 0;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-family: var(--font-heading);
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--color-primary);
}

.logo-icon {
  font-size: 2rem;
}

.nav-menu {
  display: flex;
  list-style: none;
  gap: 2rem;
}

.nav-menu a {
  font-family: var(--font-heading);
  font-weight: 500;
  color: var(--color-dark);
  padding: 0.5rem 0;
  position: relative;
}

.nav-menu a:hover,
.nav-menu a.router-link-active {
  color: var(--color-primary);
}

.nav-menu a::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--color-primary);
  transition: width 0.3s ease;
}

.nav-menu a:hover::after,
.nav-menu a.router-link-active::after {
  width: 100%;
}

.nav-toggle {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 0.5rem;
}

.nav-toggle span {
  width: 25px;
  height: 3px;
  background: var(--color-dark);
  border-radius: 2px;
  transition: all 0.3s ease;
}

@media (max-width: 768px) {
  .nav-toggle {
    display: flex;
  }
  
  .nav-menu {
    position: fixed;
    top: 70px;
    left: 0;
    right: 0;
    background: var(--color-white);
    flex-direction: column;
    padding: 2rem;
    gap: 1.5rem;
    box-shadow: var(--shadow-lg);
    transform: translateY(-150%);
    opacity: 0;
    transition: all 0.3s ease;
  }
  
  .nav-menu--active {
    transform: translateY(0);
    opacity: 1;
  }
  
  .nav-menu a {
    display: block;
    font-size: 1.125rem;
  }
}
</style>
