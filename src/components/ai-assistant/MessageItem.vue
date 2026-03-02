<template>
  <div class="message-item" :class="{ 'assistant': isAssistant }">
    <div class="avatar">
      <svg v-if="isAssistant" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/>
        <circle cx="12" cy="7" r="4"/>
      </svg>
      <svg v-else xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/>
        <circle cx="12" cy="7" r="4"/>
      </svg>
    </div>
    <div class="message-content">
      <p>{{ message }}</p>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps({
  message: {
    type: String,
    required: true
  },
  isAssistant: {
    type: Boolean,
    default: false
  }
})
</script>

<style scoped lang="scss">
.message-item {
  display: flex;
  gap: 12px;
  &.assistant {
    flex-direction: flex-start;
  }
  &:not(.assistant) {
    flex-direction: flex-end;
    align-items: flex-end;
  }
}

.avatar {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  & svg {
    width: 18px;
    height: 18px;
  }
}

.assistant .avatar {
  background-color: #165DFF;
  color: #fff;
}

.message-content {
  max-width: 70%;
  padding: 8px 12px;
  border-radius: 8px;
  font-size: 14px;
  line-height: 1.5;
}

.assistant .message-content {
  background-color: #EBF3FF;
  color: #1D2129;
  border-top-left-radius: 0;
}

:not(.assistant) .message-content {
  background-color: #165DFF;
  color: #fff;
  border-top-right-radius: 0;
}
</style>