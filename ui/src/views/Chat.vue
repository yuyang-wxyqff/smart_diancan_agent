<template>
  <el-card shadow="hover">
    <template #header>
      <div class="card-header">
        <span>👨‍🍳 智能客服</span>
      </div>
    </template>

    <div class="chat-input-area">
      <el-input
        v-model="chatQuery"
        type="textarea"
        :rows="4"
        placeholder="请输入您的需求，例如：我想点一个不太辣的川菜"
        class="chat-input"
      />
      <el-button
        type="primary"
        @click="sendChatQuery"
        :loading="chatLoading"
        class="chat-button"
      >
        {{ chatLoading ? '思考中...' : '询问' }}
      </el-button>
    </div>

    <div v-if="chatLoading" class="chat-loading">
      <el-input
        value="AI助手正在思考中，请稍候..."
        type="textarea"
        :rows="3"
        readonly
        class="chat-output"
      />
    </div>

    <div v-else-if="chatResponse" class="chat-response">
      <div class="formatted-container">
        <div v-html="formattedResponse" class="formatted-content"></div>
      </div>
    </div>
  </el-card>
</template>

<script>
import { ref, computed } from 'vue'
import { chatAPI } from '@/api/index.js'
import { ElMessage } from 'element-plus'

export default {
  name: 'ChatPage',
  setup() {
    const chatQuery = ref('')
    const chatResponse = ref('')
    const chatLoading = ref(false)
    const highlightedItems = ref([])

    const formatMarkdown = (text) => {
      if (!text) return ''
      let html = text
        .replace(/^### (.+)$/gm, '<h3></h3>')
        .replace(/^## (.+)$/gm, '<h2></h2>')
        .replace(/^# (.+)$/gm, '<h1></h1>')
        .replace(/\*\*\*(.+?)\*\*\*/g, '<strong><em></em></strong>')
        .replace(/\*\*(.+?)\*\*/g, '<strong></strong>')
        .replace(/\*(.+?)\*/g, '<em></em>')
        .replace(/^- (.+)$/gm, '<li></li>')
        .replace(/(<li>.*<\/li>)/s, '<ul></ul>')
        .replace(/^(\d+)\. (.+)$/gm, '<li></li>')
      html = html.replace(/\n\n/g, '</p><p>')
      html = '<p>' + html + '</p>'
      return html
    }

    const formattedResponse = computed(() => {
      return formatMarkdown(chatResponse.value)
    })

    const highlightRecommendedItems = (responseText) => {
      if (!responseText) return
      const idRegex = /#(\d+)/g
      const highlighted = []
      let match
      while ((match = idRegex.exec(responseText)) !== null) {
        highlighted.push(match[1])
      }
      highlightedItems.value = highlighted
    }

    const sendChatQuery = async () => {
      if (!chatQuery.value.trim()) {
        ElMessage.warning('请输入您的需求')
        return
      }

      chatLoading.value = true
      chatResponse.value = ''
      try {
        const response = await chatAPI.sendMessage(chatQuery.value)
        chatResponse.value = response.response || response
        highlightRecommendedItems(response.response || response)
        ElMessage.success('获取推荐成功')
      } catch (error) {
        ElMessage.error(error.message || '请求失败')
      } finally {
        chatLoading.value = false
      }
    }

    return {
      chatQuery,
      chatResponse,
      chatLoading,
      highlightedItems,
      formattedResponse,
      sendChatQuery,
      highlightRecommendedItems
    }
  }
}
</script>

<style scoped>
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.chat-input-area {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.chat-input {
  flex: 1;
}

.chat-output {
  width: 100%;
}

.formatted-container {
  border: 1px solid #dcdfe6;
  border-radius: 4px;
  padding: 16px;
  background-color: #fff;
  height: 300px;
  overflow-y: auto;
  max-width: 100%;
  box-sizing: border-box;
}

.formatted-container::-webkit-scrollbar {
  width: 8px;
}

.formatted-container::-webkit-scrollbar-track {
  background: #f1f1f1;
  border-radius: 4px;
}

.formatted-container::-webkit-scrollbar-thumb {
  background: #c0c4cc;
  border-radius: 4px;
}

.formatted-container::-webkit-scrollbar-thumb:hover {
  background: #909399;
}

.formatted-content {
  width: 100%;
  line-height: 1.6;
  font-size: 15px;
  color: #333;
}

.formatted-content h1,
.formatted-content h2,
.formatted-content h3,
.formatted-content h4 {
  margin-top: 16px;
  margin-bottom: 12px;
  font-weight: 600;
  line-height: 1.25;
  color: #333;
}

.formatted-content h1 {
  font-size: 2em;
  border-bottom: 1px solid #eaecef;
  padding-bottom: 0.3em;
}

.formatted-content h2 {
  font-size: 1.5em;
  border-bottom: 1px solid #eaecef;
  padding-bottom: 0.3em;
}

.formatted-content h3 {
  font-size: 1.25em;
}

.formatted-content h4 {
  font-size: 1em;
}

.formatted-content strong {
  font-weight: 600;
  color: #000;
}

.formatted-content em {
  font-style: italic;
}

.formatted-content ul, .formatted-content ol {
  padding-left: 2em;
  margin: 8px 0;
}

.formatted-content li {
  margin: 4px 0;
}

.formatted-content p {
  margin: 8px 0;
}
</style>