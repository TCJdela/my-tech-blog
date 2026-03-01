<script setup lang="ts">
import { ref } from 'vue'
import Header from '@/components/layout/Header.vue'
import Footer from '@/components/layout/Footer.vue'
import ArticleCard from '@/components/blog/ArticleCard.vue'
import AiAssistant from '@/components/ai-assistant/AiAssistant.vue'

// Mock data
const latestArticles = ref([
  { id: 1, title: 'Vue3+TS封装通用表单组件（含代码示例）', date: '2026-02-28', desc: '基于国企ERP项目实战，封装可复用表单组件，解决复杂表单校验、联动问题' },
  { id: 2, title: '前端工程化在政务系统中的实践', date: '2026-02-20', desc: '结合6年国企开发经验，分享前端工程化落地思路、规范与优化技巧' },
  { id: 3, title: 'AI小助手落地实践（Vue3+SSE流式输出）', date: '2026-02-15', desc: '从零实现博客AI助手，对接大模型API，实现流式对话、上下文管理' }
])
</script>

<template>
  <div class="home-container">
    <Header />
    
    <main class="home-main">
      <div class="profile">
        <h1 class="name">XXX（你的名字）</h1>
        <p class="intro">9年前端开发 | 国企6年ERP/政务/跨境电商 | Vue/TS/工程化 | AI应用落地实践</p>
        <div class="tags">
          <span class="tag">复杂业务前端</span>
          <span class="tag">工程化与架构</span>
          <span class="tag">AI前端应用开发</span>
        </div>
      </div>

      <div class="latest-articles">
        <h2 class="section-title">最新技术分享</h2>
        <div class="article-list">
          <ArticleCard v-for="article in latestArticles" :key="article.id" :article="article" />
        </div>
        <div class="more-container">
          <router-link to="/articles" class="more-btn">查看更多 →</router-link>
        </div>
      </div>
    </main>
    
    <Footer />
    <AiAssistant />
  </div>
</template>

<style scoped lang="scss">
.home-container {
  width: 100%;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.home-main {
  max-width: 1200px;
  width: 100%;
  margin: 0 auto;
  padding: 80px 20px;
  flex: 1;
}

.profile {
  text-align: center;
  margin-bottom: 80px;
}

.name {
  font-size: 32px;
  color: var(--color-text-primary);
  margin-bottom: 16px;
  font-weight: 700;
}

.intro {
  font-size: 16px;
  color: var(--color-text-secondary);
  margin-bottom: 24px;
  line-height: 1.6;
}

.tags {
  display: flex;
  justify-content: center;
  gap: 12px;
  flex-wrap: wrap;
}

.tag {
  padding: 6px 16px;
  background-color: #EBF3FF;
  color: var(--color-primary);
  border-radius: 20px;
  font-size: 14px;
  font-weight: 500;
  transition: all 0.3s;
  
  &:hover {
    background-color: var(--color-primary);
    color: #fff;
  }
}

.latest-articles {
  margin-top: 40px;
}

.section-title {
  font-size: 24px;
  color: var(--color-text-primary);
  margin-bottom: 32px;
  position: relative;
  display: inline-block;
  
  &::after {
    content: '';
    position: absolute;
    left: 0;
    bottom: -8px;
    width: 100%;
    height: 3px;
    background: linear-gradient(90deg, var(--color-primary), var(--color-secondary));
    border-radius: 2px;
  }
}

.article-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 24px;
  margin-bottom: 40px;
}

.more-container {
  text-align: center;
}

.more-btn {
  display: inline-block;
  color: var(--color-primary);
  font-size: 15px;
  font-weight: 500;
  padding: 8px 16px;
  border-radius: 4px;
  
  &:hover {
    background-color: rgba(22, 93, 255, 0.05);
  }
}
</style>
