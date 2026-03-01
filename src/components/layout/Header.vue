<script setup lang="ts">
import { RouterLink } from 'vue-router'
</script>

<template>
  <header class="header">
    <div class="header-container">
      <RouterLink to="/" class="logo">
        <span class="name">MyTechBlog</span>
      </RouterLink>
      
      <nav class="nav">
        <RouterLink to="/" class="nav-item">首页</RouterLink>
        <RouterLink to="/" class="nav-item">文章</RouterLink>
        <RouterLink to="/" class="nav-item">项目</RouterLink>
        <RouterLink to="/" class="nav-item">关于</RouterLink>
      </nav>
    </div>
  </header>
</template>

<style scoped lang="scss">
.header {
  position: sticky;
  top: 0;
  z-index: 100;
  background-color: rgba(255, 255, 255, 0.8);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--color-border);
  height: 64px;
}

.header-container {
  max-width: 1200px;
  margin: 0 auto;
  height: 100%;
  padding: 0 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  font-size: 20px;
  font-weight: 700;
  color: var(--color-text-primary);
  display: flex;
  align-items: center;
  gap: 8px;
  
  &:hover {
    color: var(--color-primary);
  }
}

.nav {
  display: flex;
  gap: 32px;
}

.nav-item {
  font-size: 15px;
  color: var(--color-text-secondary);
  font-weight: 500;
  position: relative;
  
  &:hover, &.router-link-active {
    color: var(--color-primary);
  }
  
  &::after {
    content: '';
    position: absolute;
    bottom: -22px;
    left: 0;
    width: 0;
    height: 2px;
    background-color: var(--color-primary);
    transition: width 0.3s;
  }
  
  &:hover::after, &.router-link-active::after {
    width: 100%;
  }
}

@media (max-width: 768px) {
  .nav {
    display: none;
  }
}
</style>
