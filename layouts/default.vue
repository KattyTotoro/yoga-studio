<template>
  <div class="layout">
    <AppHeader />
    <main class="main-content">
      <slot />
    </main>
    <AppFooter />
  </div>
</template>

<style scoped>
.main-content {
  min-height: 100vh;
  padding-top: 80px;
}
</style>
