<script setup lang="ts">
import { RouterLink } from 'vue-router'

interface Article {
  id: number | string
  title: string
  date: string
  desc: string
}

defineProps<{
  article: Article
}>()
</script>

<template>
  <div class="article-card">
    <div class="meta">
      <span class="date">{{ article.date }}</span>
    </div>
    <h3 class="title">
      <RouterLink :to="`/article/${article.id}`">{{ article.title }}</RouterLink>
    </h3>
    <p class="desc">{{ article.desc }}</p>
    <RouterLink :to="`/article/${article.id}`" class="read-more">
      阅读全文
      <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <line x1="5" y1="12" x2="19" y2="12"></line>
        <polyline points="12 5 19 12 12 19"></polyline>
      </svg>
    </RouterLink>
  </div>
</template>

<style scoped lang="scss">
.article-card {
  background: #fff;
  border-radius: 8px;
  padding: 24px;
  transition: all 0.3s ease;
  border: 1px solid transparent;
  
  &:hover {
    transform: translateY(-4px);
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
    border-color: var(--color-border);
  }
}

.meta {
  margin-bottom: 12px;
}

.date {
  font-size: 13px;
  color: var(--color-text-tertiary);
  background: #F2F3F5;
  padding: 4px 8px;
  border-radius: 4px;
}

.title {
  font-size: 18px;
  font-weight: 600;
  margin: 0 0 12px;
  line-height: 1.4;
  
  a {
    color: var(--color-text-primary);
    
    &:hover {
      color: var(--color-primary);
    }
  }
}

.desc {
  font-size: 14px;
  color: var(--color-text-secondary);
  line-height: 1.6;
  margin-bottom: 20px;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.read-more {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  font-size: 14px;
  color: var(--color-primary);
  font-weight: 500;
  
  svg {
    transition: transform 0.3s;
  }
  
  &:hover svg {
    transform: translateX(4px);
  }
}
</style>
