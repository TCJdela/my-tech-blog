<script setup lang="ts">
import { ref, watch, onMounted, nextTick } from 'vue'
import { MessageSquare, X, Send, Trash2 } from 'lucide-vue-next'
import MessageItem from './MessageItem.vue'

// State
const visible = ref(false)
const inputValue = ref('')
const messages = ref<{ role: 'user' | 'assistant', content: string }[]>([])
const loading = ref(false)
const welcomeMessage = '你好！我是XXX的个人AI助手，可回答关于作者的技术栈、项目经验、职业方向，以及博客文章相关问题～'
const messageListRef = ref<HTMLElement | null>(null)

// Actions
const toggleVisible = () => {
  visible.value = !visible.value
}

const clearMessages = () => {
  messages.value = []
}

const scrollToBottom = async () => {
  await nextTick()
  if (messageListRef.value) {
    messageListRef.value.scrollTop = messageListRef.value.scrollHeight
  }
}

const sendMessage = async () => {
  const content = inputValue.value.trim()
  if (!content) return
  
  messages.value.push({ role: 'user', content })
  inputValue.value = ''
  loading.value = true
  await scrollToBottom()
  
  // Simulate API call with delay
  setTimeout(() => {
    messages.value.push({ role: 'assistant', content: '这是一个模拟的AI回复。实际部署时请对接真实的大模型API。' })
    loading.value = false
    scrollToBottom()
  }, 1000)
}

watch(visible, (val) => {
  if (val) {
    scrollToBottom()
  }
})

onMounted(() => {
  // Optional: Auto open on first visit or something
})
</script>

<template>
  <div class="ai-assistant">
    <!-- Icon (Collapsed) -->
    <div class="assistant-icon" @click="toggleVisible" v-if="!visible">
      <MessageSquare :size="24" />
    </div>
    
    <!-- Panel (Expanded) -->
    <div class="assistant-panel" v-if="visible">
      <div class="panel-header">
        <h3>个人AI助手</h3>
        <button class="close-btn" @click="toggleVisible">
          <X :size="20" />
        </button>
      </div>
      
      <div class="chat-container" ref="messageListRef">
        <div class="message-list">
          <MessageItem 
            :message="welcomeMessage" 
            :isAssistant="true" 
            key="welcome"
          />
          
          <MessageItem 
            v-for="(msg, index) in messages" 
            :key="index" 
            :message="msg.content" 
            :isAssistant="msg.role === 'assistant'"
          />
          
          <div class="loading" v-if="loading">
            <span class="dot">.</span>
            <span class="dot">.</span>
            <span class="dot">.</span>
          </div>
        </div>
      </div>
      
      <div class="input-container">
        <input 
          type="text" 
          v-model="inputValue" 
          placeholder="Ask me anything..."
          @keyup.enter="sendMessage"
        />
        <button class="send-btn" @click="sendMessage" :disabled="!inputValue || loading">
          <Send :size="18" />
        </button>
        <button class="clear-btn" @click="clearMessages" v-if="messages.length" title="Clear History">
          <Trash2 :size="16" />
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped lang="scss">
.ai-assistant {
  position: fixed;
  bottom: 40px;
  right: 40px;
  z-index: 9999;
}

.assistant-icon {
  width: 56px;
  height: 56px;
  border-radius: 50%;
  background-color: var(--color-primary);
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

.assistant-panel {
  width: 360px;
  height: 500px;
  background-color: #fff;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.1);
  display: flex;
  flex-direction: column;
  overflow: hidden;
  border: 1px solid var(--color-border);
}

.panel-header {
  height: 56px;
  background-color: var(--color-primary);
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 16px;
  
  h3 {
    margin: 0;
    font-size: 16px;
    font-weight: 600;
  }
}

.close-btn {
  color: #fff;
  opacity: 0.8;
  transition: opacity 0.3s;
  
  &:hover {
    opacity: 1;
  }
}

.chat-container {
  flex: 1;
  padding: 16px;
  overflow-y: auto;
  background-color: var(--color-bg);
}

.message-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.loading {
  display: flex;
  gap: 4px;
  justify-content: flex-start;
  padding: 8px 12px;
  color: var(--color-text-tertiary);
}

.dot {
  font-size: 20px;
  animation: dotFlashing 1.4s infinite both;
  line-height: 10px;
}

.dot:nth-child(2) {
  animation-delay: 0.2s;
}

.dot:nth-child(3) {
  animation-delay: 0.4s;
}

@keyframes dotFlashing {
  0% { opacity: 0.2; }
  50% { opacity: 1; }
  100% { opacity: 0.2; }
}

.input-container {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px 16px;
  border-top: 1px solid var(--color-border);
  background: #fff;
  
  input {
    flex: 1;
    height: 40px;
    padding: 0 12px;
    border: 1px solid var(--color-border);
    border-radius: 20px;
    font-size: 14px;
    outline: none;
    transition: border-color 0.3s;
    
    &:focus {
      border-color: var(--color-primary);
    }
  }
}

.send-btn {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background-color: var(--color-primary);
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background-color 0.3s;
  
  &:disabled {
    background-color: #C9D5FF;
    cursor: not-allowed;
  }
  
  &:not(:disabled):hover {
    background-color: #0F4CD3;
  }
}

.clear-btn {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--color-text-tertiary);
  transition: all 0.3s;
  
  &:hover {
    background-color: #F2F3F5;
    color: #F53F3F;
  }
}

@media (max-width: 768px) {
  .assistant-panel {
    width: calc(100% - 40px);
    height: 400px;
    position: fixed;
    bottom: 20px;
    right: 20px;
  }
  
  .ai-assistant {
    bottom: 20px;
    right: 20px;
  }
}
</style>
