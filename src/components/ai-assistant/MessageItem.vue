<script setup lang="ts">
import { Bot, User } from 'lucide-vue-next'

defineProps<{
  message: string
  isAssistant: boolean
}>()
</script>

<template>
  <div class="message-item" :class="{ 'assistant': isAssistant }">
    <div class="avatar">
      <Bot v-if="isAssistant" :size="18" />
      <User v-else :size="18" />
    </div>
    <div class="message-content">
      <p>{{ message }}</p>
    </div>
  </div>
</template>

<style scoped lang="scss">
.message-item {
  display: flex;
  gap: 12px;
  
  &.assistant {
    flex-direction: row;
  }
  
  &:not(.assistant) {
    flex-direction: row-reverse;
  }
}

.avatar {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.assistant .avatar {
  background-color: var(--color-primary);
  color: #fff;
}

.message-item:not(.assistant) .avatar {
  background-color: var(--color-secondary);
  color: #fff;
}

.message-content {
  max-width: 80%;
  padding: 8px 12px;
  border-radius: 8px;
  font-size: 14px;
  line-height: 1.5;
  word-break: break-word;
}

.assistant .message-content {
  background-color: #EBF3FF;
  color: var(--color-text-primary);
  border-top-left-radius: 0;
}

.message-item:not(.assistant) .message-content {
  background-color: var(--color-primary);
  color: #fff;
  border-top-right-radius: 0;
}
</style>
