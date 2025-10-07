<template>
  <div class="chatbot-container">
    <div class="chat-header">
      <h2>AI Chat Assistant</h2>
    </div>
    
    <div class="chat-messages" ref="messagesContainer">
      <div 
        v-for="(message, index) in messages" 
        :key="index" 
        :class="['message', message.role]"
      >
        <div class="message-content">
        <span v-if="message.role === 'assistant' && message.typing" class="typing-indicator">
          <span class="typing-dot"></span>
          <span class="typing-dot"></span>
          <span class="typing-dot"></span>
        </span>
        <span v-if="message.role === 'assistant'" v-html="renderMarkdown(message.content)"></span>
        <span v-else>{{ message.content }}</span>
        </div>
      </div>
    </div>
    
    <div class="chat-input">
      <form @submit.prevent="sendMessage" class="input-form">
        <input
          v-model="userInput"
          type="text"
          placeholder="Type your message..."
          :disabled="isSending"
        />
        <button 
          type="submit" 
          :disabled="isSending || !userInput.trim()"
        >
          Send
        </button>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, nextTick } from 'vue'
import { marked } from 'marked'
marked.setOptions({ breaks: true })

const messages = ref([])
const userInput = ref('')
const isSending = ref(false)
const messagesContainer = ref(null)

// Configuration - replace with your actual values
const baseUrl = 'https://inner-medusa.genai.nchc.org.tw' // LiteLLM base URL
const apiKey = import.meta.env.VITE_API_KEY // Your API key from .env

const scrollToBottom = () => {
  nextTick(() => {
    if (messagesContainer.value) {
      messagesContainer.value.scrollTop = messagesContainer.value.scrollHeight
    }
  })
}

  // Simple markdown renderer for assistant messages
function renderMarkdown(text) {
  if (!text) return ''
  return marked.parse(text, { mangle: false, headerIds: false, headerPrefix: false })
}

const sendMessage = async () => {
  console.log('sendMessage invoked')
  if (!userInput.value.trim() || isSending.value) return
if (!navigator.onLine) {
  messages.value.push({
    role: 'assistant',
    content: 'No internet connection. Please check your network and try again.',
    typing: false
  });
  isSending.value = false;
  return;
}

  // Add user message
  const userMessage = {
    role: 'user',
    content: userInput.value
  }
  messages.value.push(userMessage)
  userInput.value = ''
  isSending.value = true
  scrollToBottom()

  // Add assistant placeholder
  const assistantMessage = {
    role: 'assistant',
    content: '',
    typing: true
  }
  messages.value.push(assistantMessage)
  scrollToBottom()

      const assistantMessageIndex = messages.value.length - 1
      try {
        console.log('Sending request to', `${baseUrl}/v1/chat/completions`);
        const response = await fetch(`${baseUrl}/v1/chat/completions`, {
          method: 'POST',
          mode: 'cors',
          headers: {
            'Content-Type': 'application/json',
            'Accept': 'application/json',
            'Authorization': `Bearer ${apiKey}`
          },
          body: JSON.stringify({
            model: 'iLinda-o1',
            messages: messages.value.map(msg => ({
              role: msg.role,
              content: msg.content
            })),
            stream: true
          })
        })
        console.log('Fetch completed, response status:', response.status, 'ok:', response.ok);

        if (!response.ok) {
          console.error('Fetch error, status:', response.status);
          throw new Error(`HTTP error! status: ${response.status}`)
        }

messages.value[assistantMessageIndex].content = ''
messages.value[assistantMessageIndex].typing = true
const decoder = new TextDecoder('utf-8')
const reader = response.body.getReader()
let done = false
while (!done) {
  const { value, done: doneReading } = await reader.read()
  done = doneReading
  if (value) {
    const chunk = decoder.decode(value, { stream: true })
    const lines = chunk.split('\n')
    for (const line of lines) {
      const trimmed = line.trim()
      if (trimmed.startsWith('data:')) {
        const dataStr = trimmed.replace(/^data:\s*/, '')
        if (dataStr === '[DONE]') {
          done = true
          break
        }
        try {
          const parsed = JSON.parse(dataStr)
          const delta = parsed.choices?.[0]?.delta?.content || parsed.choices?.[0]?.message?.content || ''
            if (delta) {
              messages.value[assistantMessageIndex].content += delta
              scrollToBottom()
            }
        } catch (e) {}
      }
    }
  }
}
        messages.value[assistantMessageIndex].content = renderMarkdown(messages.value[assistantMessageIndex].content)
        messages.value[assistantMessageIndex].typing = false
        scrollToBottom()
      } catch (error) {
        console.error('Error:', error)
        if (error.name === 'TypeError' && error.message.includes('Failed to fetch')) {
          messages.value[assistantMessageIndex].content = 'Sorry, I couldn\'t connect to the AI service. Please check your internet connection and try again.'
        } else {
          messages.value[assistantMessageIndex].content = 'Sorry, I encountered an error. Please try again.'
        }
        messages.value[assistantMessageIndex].typing = false
      } finally {
        isSending.value = false
        scrollToBottom()
      }
}

onMounted(() => {
  // Add initial bot message
  messages.value.push({
    role: 'assistant',
    content: 'Hello! How can I help you today?',
    typing: false
  })
  // Add a test markdown message to verify rendering
  // messages.value.push({
  //   role: 'assistant',
  //   content: '# Test Header\n**Bold Text**\n*Italic Text*\n`inline code`\n> Blockquote\n- List item 1\n- List item 2',
  //   typing: false
  // })
  scrollToBottom()
})
</script>

<style scoped>
.chatbot-container {
  display: flex;
  flex-direction: column;
  height: 100vh;
  max-width: 800px;
  margin: 0 auto;
  border: 1px solid #ddd;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.chat-header {
  background-color: #4a6fa5;
  color: white;
  padding: 1rem;
  text-align: center;
}

.chat-messages {
  flex: 1;
  overflow-y: auto;
  padding: 1rem;
  background-color: #f5f5f5;
}

.message {
  margin-bottom: 1rem;
  display: flex;
  flex-direction: column;
}

.message.user {
  align-items: flex-end;
}

.message-content {
  max-width: 80%;
  padding: 0.75rem 1rem;
  border-radius: 18px;
  position: relative;
  word-wrap: break-word;
}

.message.user .message-content {
  background-color: #4a6fa5;
  color: white;
  border-bottom-right-radius: 4px;
}

.message.assistant .message-content {
  background-color: #e5e5e5;
  color: #333;
  border-bottom-left-radius: 4px;
}

.typing-indicator {
  display: flex;
  align-items: center;
}

.typing-dot {
  width: 8px;
  height: 8px;
  background-color: #999;
  border-radius: 50%;
  margin: 0 3px;
  animation: typing 1.4s infinite ease-in-out;
}

.typing-dot:nth-child(1) { animation-delay: 0s; }
.typing-dot:nth-child(2) { animation-delay: 0.2s; }
.typing-dot:nth-child(3) { animation-delay: 0.4s; }

@keyframes typing {
  0%, 60%, 100% { transform: translateY(0); }
  30% { transform: translateY(-5px); }
}

.chat-input {
  padding: 1rem;
  background-color: white;
  border-top: 1px solid #ddd;
}

.input-form {
  display: flex;
  gap: 0.5rem;
}

.input-form input {
  flex: 1;
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 24px;
  outline: none;
}

.input-form input:focus {
  border-color: #4a6fa5;
}

.input-form button {
  padding: 0.75rem 1.5rem;
  background-color: #4a6fa5;
  color: white;
  border: none;
  border-radius: 24px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.input-form button:hover:not(:disabled) {
  background-color: #3a5a80;
}

.input-form button:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}

@media (max-width: 768px) {
  .chatbot-container {
    height: 90vh;
    margin: 0.5rem;
  }
  
  .message-content {
    max-width: 90%;
  }
}
/* Markdown styling */
.chatbot-container table {
  width: 100%;
  border-collapse: collapse;
  margin: 1em 0;
}
.chatbot-container th,
.chatbot-container td {
  border: 1px solid #ddd;
  padding: 0.5em;
}
.chatbot-container th {
  background-color: #f0f0f0;
}
.chatbot-container blockquote {
  border-left: 4px solid #ccc;
  padding-left: 1em;
  color: #555;
  margin: 1em 0;
}
.chatbot-container pre {
  background-color: #f6f8fa;
  padding: 0.5em;
  overflow-x: auto;
  border-radius: 4px;
}
.chatbot-container code {
  background-color: #eee;
  padding: 0.2em 0.4em;
  border-radius: 3px;
}

/* Additional markdown element styling */
.chatbot-container h1,
.chatbot-container h2,
.chatbot-container h3,
.chatbot-container h4,
.chatbot-container h5,
.chatbot-container h6 {
  margin: 0.5em 0;
  font-weight: bold;
}
.chatbot-container ul,
.chatbot-container ol {
  margin-left: 1.5em;
}
.chatbot-container li {
  margin: 0.2em 0;
}
</style>
