<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import Header from '@/components/layout/Header.vue'
import Footer from '@/components/layout/Footer.vue'
import AiAssistant from '@/components/ai-assistant/AiAssistant.vue'
import { renderMarkdown } from '@/utils/markdown'

const route = useRoute()
const articleId = route.params.id as string
console.log('Article ID:', articleId)
const article = ref({
  title: '',
  date: '',
  category: '',
  content: ''
})
const renderedMarkdown = ref('')

// Mock fetch article
const getArticle = async () => {
  // Simulate API call
  article.value = {
    title: 'Vue3+TS封装通用表单组件（含代码示例）',
    date: '2026-02-28',
    category: '技术教程',
    content: `### 一、组件背景
在国企ERP项目中，存在大量重复表单场景（如用户录入、数据提交），传统写法冗余、维护成本高，因此封装通用表单组件，支持动态配置、表单校验、联动逻辑。

### 二、核心技术点
- Vue3 + TS（类型安全）
- Pinia（状态管理）
- 自定义校验规则
- 插槽灵活适配

### 三、核心代码实现
\`\`\`vue
<template>
  <el-form :model="form" :rules="rules" ref="formRef">
    <el-form-item 
      v-for="item in formItems" 
      :key="item.prop" 
      :label="item.label" 
      :prop="item.prop"
    >
      <el-input 
        v-model="form[item.prop]" 
        :placeholder="item.placeholder"
        :disabled="item.disabled"
      />
    </el-form-item>
    <el-form-item>
      <el-button type="primary" @click="submitForm">提交</el-button>
    </el-form-item>
  </el-form>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { ElForm, ElFormItem, ElInput, ElButton } from 'element-plus'

// 定义表单项类型（TS类型安全）
interface FormItem {
  prop: string
  label: string
  placeholder?: string
  disabled?: boolean
}

// 接收父组件传递的参数
const props = defineProps({
  formItems: {
    type: Array<FormItem>,
    required: true
  },
  rules: {
    type: Object,
    default: () => ({})
  }
})

const formRef = ref<InstanceType<typeof ElForm>>(null)
const form = ref({})

// 初始化表单数据
onMounted(() => {
  props.formItems.forEach(item => {
    form.value[item.prop] = ''
  })
})

// 提交表单
const submitForm = async () => {
  if (!formRef.value) return
  try {
    await formRef.value.validate()
    // 提交逻辑
    emit('submit', form.value)
  } catch (err) {
    console.log('表单校验失败：', err)
  }
}

const emit = defineEmits(['submit'])
<\/script>
\`\`\`

### 四、组件使用示例
\`\`\`vue
<template>
  <CommonForm 
    :formItems="formItems" 
    :rules="rules" 
    @submit="handleSubmit"
  />
</template>

<script setup lang="ts">
import CommonForm from '@/components/CommonForm.vue'

const formItems = [
  { prop: 'username', label: '用户名', placeholder: '请输入用户名' },
  { prop: 'password', label: '密码', placeholder: '请输入密码' }
]

const rules = {
  username: [{ required: true, message: '请输入用户名', trigger: 'blur' }],
  password: [{ required: true, message: '请输入密码', trigger: 'blur' }]
}

const handleSubmit = (formData) => {
  console.log('表单提交：', formData)
}
<\/script>
\`\`\`

### 五、优化点与注意事项
1. 支持更多表单类型（下拉框、单选框），可通过插槽扩展
2. 校验规则可自定义，支持异步校验（如手机号查重）
3. 适配不同屏幕尺寸，表单布局响应式调整`
  }
  
  renderedMarkdown.value = renderMarkdown(article.value.content)
}

onMounted(() => {
  getArticle()
})
</script>

<template>
  <div class="article-detail">
    <Header />
    <main class="detail-main">
      <div class="article-header">
        <h1 class="article-title">{{ article.title }}</h1>
        <div class="article-meta">
          <span>发布时间：{{ article.date }}</span>
          <span>分类：{{ article.category }}</span>
        </div>
      </div>
      
      <!-- Markdown Render -->
      <div class="article-content" v-html="renderedMarkdown"></div>
    </main>
    <Footer />
    <AiAssistant />
  </div>
</template>

<style scoped lang="scss">
.detail-main {
  max-width: 900px;
  margin: 0 auto;
  padding: 40px 20px;
  background-color: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.05);
  margin-top: 40px;
  margin-bottom: 40px;
  min-height: 60vh;
}

.article-header {
  margin-bottom: 40px;
  border-bottom: 1px solid var(--color-border);
  padding-bottom: 20px;
}

.article-title {
  font-size: 28px;
  color: var(--color-text-primary);
  margin-bottom: 16px;
  font-weight: 700;
}

.article-meta {
  font-size: 14px;
  color: var(--color-text-tertiary);
  display: flex;
  gap: 24px;
}

:deep(.article-content) {
  font-size: 16px;
  color: var(--color-text-primary);
  line-height: 1.8;
  
  h2 {
    font-size: 22px;
    margin: 32px 0 16px;
    color: var(--color-text-primary);
    font-weight: 600;
  }
  
  h3 {
    font-size: 18px;
    margin: 24px 0 12px;
    color: var(--color-text-primary);
    font-weight: 600;
  }
  
  p {
    margin-bottom: 16px;
  }
  
  pre {
    background-color: #F8F9FA;
    padding: 16px;
    border-radius: 6px;
    margin: 16px 0;
    overflow-x: auto;
    position: relative;
    border: 1px solid var(--color-border);
  }
  
  code {
    font-family: 'JetBrains Mono', 'Fira Code', monospace;
    font-size: 14px;
  }
  
  ul, ol {
    margin-bottom: 16px;
    padding-left: 20px;
    list-style: disc;
  }
  
  li {
    margin-bottom: 8px;
  }
}
</style>
