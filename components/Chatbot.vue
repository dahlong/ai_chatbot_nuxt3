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
          <span v-if="message.role === 'assistant'" class="typing-indicator" v-show="message.typing">
            <span class="typing-dot"></span>
            <span class="typing-dot"></span>
            <span class="typing-dot"></span>
          </span>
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

const messages = ref([])
const userInput = ref('')
const isSending = ref(false)
const messagesContainer = ref(null)

// Configuration - replace with your actual values
const baseUrl = 'https://inner-medusa.genai.nchc.org.tw' // LiteLLM base URL
const apiKey = 'sk-99rss8ZqCoe9321wXcXceg' // Your API key

const scrollToBottom = () => {
  nextTick(() => {
    if (messagesContainer.value) {
      messagesContainer.value.scrollTop = messagesContainer.value.scrollHeight
    }
  })
}

const sendMessage = async () => {
  if (!userInput.value.trim() || isSending.value) return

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

  try {
    // Call LiteLLM API with streaming
    const response = await fetch(`${baseUrl}/v1/chat/completions`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${apiKey}`
      },
      body: JSON.stringify({
        model: 'iLinda-o1', // or your preferred model
        messages: messages.value.map(msg => ({
          role: msg.role,
          content: msg.content
        })),
        stream: true
      })
    })

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`)
    }

    // Process streaming response
    const reader = response.body.getReader()
    const decoder = new TextDecoder()
    let assistantMessageIndex = messages.value.length - 1
    let fullResponse = ''

    while (true) {
      const { done, value } = await reader.read()
      
      if (done) break
      
      const chunk = decoder.decode(value)
      const lines = chunk.split('\n')
      
      for (const line of lines) {
        if (line.startsWith('data: ')) {
          const data = line.slice(6)
          
          if (data === '[DONE]') {
            break
          }
          
          try {
            const parsed = JSON.parse(data)
            const delta = parsed.choices[0]?.delta?.content
            
            if (delta) {
              fullResponse += delta
              messages.value[assistantMessageIndex].content = fullResponse
              messages.value[assistantMessageIndex].typing = false
              scrollToBottom()
            }
          } catch (e) {
            console.error('Error parsing JSON:', e)
            // If parsing fails, append the raw data
            if (data.trim() !== '') {
              fullResponse += data
              messages.value[assistantMessageIndex].content = fullResponse
              messages.value[assistantMessageIndex].typing = false
              scrollToBottom()
            }
          }
        }
      }
    }
  } catch (error) {
    console.error('Error:', error)
    // Show user-friendly error message
    if (error.name === 'TypeError' && error.message.includes('Failed to fetch')) {
      messages.value[assistantMessageIndex].content = 'Sorry, I couldn\'t connect to the AI service. Please check your internet connection and try again.';
    } else {
      messages.value[assistantMessageIndex].content = 'Sorry, I encountered an error. Please try again.';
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
</style>
