<template>
  <div class="ai-assistant">
    <!-- 小助手图标（折叠状态） -->
    <div class="assistant-icon" @click="toggleVisible" v-if="!visible">
      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <path d="M12 1a3 3 0 0 0-3 3v8a3 3 0 0 0 6 0V4a3 3 0 0 0-3-3z"/>
        <path d="M19 10v2a7 7 0 0 1-14 0v-2"/>
        <line x1="12" y1="19" x2="12" y2="23"/>
        <line x1="8" y1="23" x2="16" y2="23"/>
      </svg>
    </div>
    
    <!-- 对话面板（展开状态） -->
    <div class="assistant-panel" v-if="visible">
      <!-- 面板头部 -->
      <div class="panel-header">
        <h3>个人AI助手</h3>
        <button class="close-btn" @click="toggleVisible">×</button>
      </div>
      
      <!-- 对话内容区 -->
      <div class="chat-container">
        <div class="message-list" ref="messageList">
          <!-- 欢迎消息 -->
          <MessageItem 
            :message="welcomeMessage" 
            isAssistant 
            key="welcome"
          />
          
          <!-- 历史消息 -->
          <MessageItem 
            v-for="(msg, index) in messages" 
            :key="index" 
            :message="msg.content" 
            :isAssistant="msg.role === 'assistant'"
          />
          
          <!-- 加载中（流式输出时） -->
          <div class="loading" v-if="loading">
            <span class="dot">.</span>
            <span class="dot">.</span>
            <span class="dot">.</span>
          </div>
        </div>
      </div>
      
      <!-- 输入区 -->
      <div class="input-container">
        <input 
          type="text" 
          v-model="inputValue" 
          placeholder="请输入你的问题（如：作者擅长什么技术？）"
          @keyup.enter="sendMessage"
        />
        <button class="send-btn" @click="sendMessage" :disabled="!inputValue || loading">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <line x1="22" y1="2" x2="11" y2="13"/>
            <polygon points="22 2 15 22 11 13 2 9 22 2"/>
          </svg>
        </button>
        <button class="clear-btn" @click="clearMessages" v-if="messages.length">
          清空
        </button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, watch, onMounted } from 'vue'
import MessageItem from './MessageItem.vue'

// 状态管理
const visible = ref(false) // 面板显示/隐藏
const inputValue = ref('') // 输入框内容
const messages = ref<{ role: 'user' | 'assistant', content: string }[]>([]) // 历史消息
const loading = ref(false) // 加载状态
const welcomeMessage = ref('你好！我是陈工的个人AI助手，可回答关于作者的技术栈、项目经验、职业方向，以及博客文章相关问题～')

// 本地预设问答库（精准匹配你的背景）
const qaLibrary = [
  {
    keywords: ['技术栈', '擅长', '会什么', '技术'],
    answer: '陈工核心技术栈：Vue2/Vue3（精通）、TypeScript、Nuxt.js，熟悉前端工程化、组件封装、性能优化；同时掌握AI前端应用开发，可实现流式对话、RAG检索展示等AI交互能力。'
  },
  {
    keywords: ['工作经验', '经历', '国企', '年限'],
    answer: '陈工拥有9年前端开发经验，其中6年国企工作经历，主要负责跨境电商、政务平台、ERP系统的前端开发，擅长复杂业务场景下的前端工程化落地。'
  },
  {
    keywords: ['项目', '做过什么', '案例'],
    answer: '陈工主导/参与的核心项目：1. 跨境电商平台（Vue3+TS）：负责核心表单与数据可视化模块；2. 政务平台（Vue2）：解决海量数据表格渲染性能问题；3. ERP系统：封装通用组件库，提升开发效率40%；4. 个人技术博客：集成AI小助手，实现流式对话交互。'
  },
  {
    keywords: ['转型', 'AI', '职业方向', '规划'],
    answer: '陈工目前聚焦AI前端应用开发方向，依托9年前端工程化经验，落地大模型应用、AI对话界面、RAG检索展示等场景，目标是成为「前端+AI」复合型工程师。'
  },
  {
    keywords: ['简历', '岗位', '求职', '期望'],
    answer: '陈工期望岗位：AI前端工程师、大模型应用开发、全栈工程师（偏AI应用）；核心优势：复杂业务前端开发+AI应用落地能力，可独立完成AI产品前端从0到1落地。'
  },
  {
    keywords: ['博客', '文章', '内容'],
    answer: '陈工的技术博客包含三类内容：1. 工作难点复盘（ERP/政务系统性能优化）；2. 技术教程（Vue3+TS组件封装、工程化实践）；3. 行业观点（前端AI转型、大龄前端发展）。'
  },
  {
    keywords: ['你是谁', '助手', '介绍'],
    answer: '我是陈工的个人AI助手，专门解答关于陈工的技术背景、项目经验、职业规划等问题，不回答无关内容哦～'
  }
]

// 默认回答（无匹配关键词时）
const defaultAnswer = '抱歉，我暂时无法回答这个问题，你可以尝试问：\n1. 作者的技术栈是什么？\n2. 作者有哪些工作经验？\n3. 作者的职业转型方向？'

// 匹配问答（根据关键词）
const matchAnswer = (question: string) => {
  const lowerQ = question.toLowerCase()
  for (const item of qaLibrary) {
    if (item.keywords.some(key => lowerQ.includes(key.toLowerCase()))) {
      return item.answer
    }
  }
  return defaultAnswer
}

// 模拟流式输出（核心展示效果）
const simulateStreamOutput = (fullAnswer: string) => {
  let index = 0
  const currentMsgIndex = messages.value.length
  // 添加空消息用于拼接
  messages.value.push({ role: 'assistant', content: '' })
  
  const timer = setInterval(() => {
    if (index < fullAnswer.length) {
      // 逐字拼接，模拟流式打字
      messages.value[currentMsgIndex].content += fullAnswer.charAt(index)
      index++
      // 滚动到底部
      scrollToBottom()
    } else {
      clearInterval(timer)
      loading.value = false
    }
  }, 30) // 打字速度（越小越快）
}

// 切换面板显示/隐藏
const toggleVisible = () => {
  visible.value = !visible.value
}

// 清空历史消息
const clearMessages = () => {
  messages.value = []
}

// 发送消息（本地版，无API调用）
const sendMessage = async () => {
  const content = inputValue.value.trim()
  if (!content) return
  
  // 添加用户消息
  messages.value.push({ role: 'user', content })
  inputValue.value = ''
  loading.value = true
  
  // 匹配回答
  const answer = matchAnswer(content)
  // 模拟加载延迟（更真实）
  setTimeout(() => {
    // 模拟流式输出
    simulateStreamOutput(answer)
  }, 500)
}

// 滚动到底部（消息更新时）
const scrollToBottom = () => {
  const messageList = document.querySelector('.message-list')
  if (messageList) {
    messageList.scrollTop = messageList.scrollHeight
  }
}

// 监听消息变化，自动滚动到底部
watch(messages, scrollToBottom, { deep: true })

// 组件挂载时，自动滚动到底部（显示欢迎消息）
onMounted(scrollToBottom)
</script>

<style scoped lang="scss">
.ai-assistant {
  position: fixed;
  bottom: 40px;
  right: 40px;
  z-index: 9999;
}

// 小助手图标
.assistant-icon {
  width: 56px;
  height: 56px;
  border-radius: 50%;
  background-color: #165DFF;
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  box-shadow: 0 4px 12px rgba(22, 93, 255, 0.3);
  transition: all 0.3s;
  &:hover {
    background-color: #0F4CD3;
    transform: scale(1.05);
  }
}

// 对话面板
.assistant-panel {
  width: 360px;
  height: 500px;
  background-color: #fff;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.1);
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

// 面板头部
.panel-header {
  height: 56px;
  background-color: #165DFF;
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 16px;
  font-size: 18px;
  font-weight: 600;
}

.close-btn {
  background: transparent;
  border: none;
  color: #fff;
  font-size: 20px;
  cursor: pointer;
  &:hover {
    opacity: 0.8;
  }
}

// 对话内容区
.chat-container {
  flex: 1;
  padding: 16px;
  overflow-y: auto;
  background-color: #F5F7FA;
}

.message-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

// 加载中动画
.loading {
  display: flex;
  gap: 4px;
  justify-content: flex-start;
  padding: 8px 12px;
}

.dot {
  font-size: 16px;
  animation: dotFlashing 1.4s infinite both;
}

.dot:nth-child(2) {
  animation-delay: 0.2s;
}

.dot:nth-child(3) {
  animation-delay: 0.4s;
}

@keyframes dotFlashing {
  0% { opacity: 0.4; }
  50% { opacity: 1; }
  100% { opacity: 0.4; }
}

// 输入区
.input-container {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px 16px;
  border-top: 1px solid #E5E6EB;
}

.input-container input {
  flex: 1;
  height: 40px;
  padding: 0 12px;
  border: 1px solid #E5E6EB;
  border-radius: 20px;
  font-size: 14px;
  outline: none;
  &:focus {
    border-color: #165DFF;
  }
}

.send-btn {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background-color: #165DFF;
  color: #fff;
  border: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  &:disabled {
    background-color: #C9D5FF;
    cursor: not-allowed;
  }
}

.clear-btn {
  padding: 6px 12px;
  border: 1px solid #E5E6EB;
  border-radius: 20px;
  background-color: transparent;
  color: #4E5969;
  font-size: 14px;
  cursor: pointer;
  &:hover {
    background-color: #F5F7FA;
  }
}

// 响应式适配（手机端）
@media (max-width: 768px) {
  .assistant-panel {
    width: calc(100% - 40px);
    height: 400px;
  }
  
  .ai-assistant {
    bottom: 20px;
    right: 20px;
  }
}
</style>