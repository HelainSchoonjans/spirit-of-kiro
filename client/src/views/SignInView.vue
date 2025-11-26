<template>
  <div class="auth-screen">
    <!-- Animated emoji background -->
    <div class="emoji-container">
      <div v-for="emoji in emojis" :key="emoji.id" 
           :class="['emoji', emoji.class]"
           :style="emoji.style">
        {{ emoji.icon }}
      </div>
    </div>

    <div class="utility-buttons-top">
      <button class="source-button" @click="openSourceCode">Source</button>
      <button class="guide-button" @click="openGuide">Guide</button>
    </div>
    <div class="auth-wrapper">
      <router-link to="/" class="back-link">← Back to Home</router-link>
      <div class="auth-container">
        <h1>👻 Login to Workshop</h1>
        
        <form @submit.prevent="handleSubmit" class="auth-form">
          <div class="form-group">
            <label for="username">📧 Email Address</label>
            <input 
              type="text" 
              id="username" 
              v-model="username" 
              required
              autocomplete="username"
            />
          </div>
          
          <div class="form-group">
            <label for="password">🔐 Password</label>
            <input 
              type="password" 
              id="password" 
              v-model="password" 
              required
              autocomplete="current-password"
            />
          </div>

          <div v-if="error" class="error-message">
            {{ error }}
          </div>

          <button type="submit" class="submit-button">
            ✨ Enter Workshop ✨
          </button>

          <router-link to="/signup" class="toggle-button">
            Need an account? Sign Up 🎨
          </router-link>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onUnmounted, onMounted } from 'vue'
import { useGameStore } from '../stores/game'
import { useRouter } from 'vue-router'

const gameStore = useGameStore()
const router = useRouter()
const username = ref('')
const password = ref('')
const error = ref('')

// Emoji animations
const emojiIcons = ['👻', '🔨', '⚒️', '🔧', '🪛', '⚙️', '🎨', '✨', '💎', '🎲', '🧪', '⚗️', '🔮', '🪄', '🗡️', '🛡️', '🏺', '📦', '🎁', '💫', '⭐', '🌟']
const emojis = ref<Array<{id: number, icon: string, class: string, style: string}>>([])

const createEmoji = () => {
  const id = Date.now() + Math.random()
  const icon = emojiIcons[Math.floor(Math.random() * emojiIcons.length)]
  const left = Math.random() * 100
  const animationDuration = 3 + Math.random() * 4
  const size = 20 + Math.random() * 40
  const delay = Math.random() * 2
  
  const emoji = {
    id,
    icon,
    class: 'emoji-pop',
    style: `
      left: ${left}%;
      font-size: ${size}px;
      animation-duration: ${animationDuration}s;
      animation-delay: ${delay}s;
    `
  }
  
  emojis.value.push(emoji)
  
  // Remove emoji after animation
  setTimeout(() => {
    emojis.value = emojis.value.filter(e => e.id !== id)
  }, (animationDuration + delay) * 1000)
}

// Create emojis periodically
let emojiInterval: number | null = null

onMounted(() => {
  // Create initial batch
  for (let i = 0; i < 8; i++) {
    setTimeout(() => createEmoji(), i * 300)
  }
  
  // Continue creating emojis
  emojiInterval = window.setInterval(() => {
    createEmoji()
  }, 800)
  
  // Listen for connection status changes
  connectionListenerId = gameStore.addEventListener('reconnect-attempt', (data) => {
    error.value = `Connection lost. Reconnecting... (${data.attempt}/${data.maxAttempts})`;
  });
  
  reconnectFailedId = gameStore.addEventListener('reconnect-failed', () => {
    error.value = 'Failed to reconnect. Please try again later.';
  });
})

// Store listener IDs
let successListenerId: string | null = null;
let failureListenerId: string | null = null;

// Setup event listeners
const setupListeners = () => {
  // Remove any existing listeners first
  removeListeners();
  
  successListenerId = gameStore.addEventListener('signin_success', (data) => {
    if (data && data.userId) {
      gameStore.userId = data.userId
    }
    router.push('/play')
    removeListeners();
  })
  
  failureListenerId = gameStore.addEventListener('signin_failure', (data) => {
    error.value = data || 'Authentication failed'
    removeListeners();
  })
}

// Cleanup event listeners
const removeListeners = () => {
  if (successListenerId) {
    gameStore.removeEventListener('signin_success', successListenerId)
    successListenerId = null;
  }
  if (failureListenerId) {
    gameStore.removeEventListener('signin_failure', failureListenerId)
    failureListenerId = null;
  }
}

const openSourceCode = () => {
  window.open('https://github.com/kirodotdev/spirit-of-kiro/', '_blank')
}

const openGuide = () => {
  window.open('https://kiro.dev/docs/guides/learn-by-playing/', '_blank')
}

const handleSubmit = async () => {
  error.value = ''
  try {
    if (!gameStore.ws) {
      // Try to reconnect if WebSocket is not available
      gameStore.reconnect()
      throw new Error('No WebSocket connection available. Attempting to reconnect...')
    }

    // Setup listeners before sending message
    setupListeners();

    const message = {
      type: 'signin',
      body: {
        username: username.value,
        password: password.value
      }
    }

    // Send authentication message
    gameStore.ws.send(JSON.stringify(message))
  } catch (e: any) {
    error.value = e.message || 'An error occurred'
  }
}

// Setup connection status listeners
let connectionListenerId: string | null = null;
let reconnectFailedId: string | null = null;

// Cleanup listeners when component is unmounted
onUnmounted(() => {
  removeListeners();
  
  // Clean up emoji interval
  if (emojiInterval) {
    clearInterval(emojiInterval)
  }
  
  // Clean up connection status listeners
  if (connectionListenerId) {
    gameStore.removeEventListener('reconnect-attempt', connectionListenerId);
  }
  
  if (reconnectFailedId) {
    gameStore.removeEventListener('reconnect-failed', reconnectFailedId);
  }
})
</script>

<style scoped>
.auth-screen {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 25%, #f093fb 50%, #4facfe 75%, #00f2fe 100%);
  background-size: 400% 400%;
  animation: gradientShift 15s ease infinite;
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
  overflow: hidden;
}

@keyframes gradientShift {
  0% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 50%;
  }
  100% {
    background-position: 0% 50%;
  }
}

/* Emoji animations */
.emoji-container {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  overflow: hidden;
}

.emoji {
  position: absolute;
  bottom: -50px;
  animation: floatUp 5s ease-in forwards, fadeOut 5s ease-in forwards;
  user-select: none;
  filter: drop-shadow(0 0 10px rgba(255, 255, 255, 0.5));
}

@keyframes floatUp {
  0% {
    bottom: -50px;
    transform: translateX(0) rotate(0deg);
  }
  50% {
    transform: translateX(20px) rotate(180deg);
  }
  100% {
    bottom: 110vh;
    transform: translateX(-20px) rotate(360deg);
  }
}

@keyframes fadeOut {
  0%, 20% {
    opacity: 0;
  }
  30%, 70% {
    opacity: 1;
  }
  100% {
    opacity: 0;
  }
}

.auth-wrapper {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 400px;
  z-index: 1;
  animation: slideIn 0.5s ease-out;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.back-link {
  color: #fff;
  text-decoration: none;
  font-size: 1rem;
  font-weight: 600;
  transition: all 0.3s;
  margin-bottom: 1rem;
  align-self: flex-start;
  background: rgba(255, 255, 255, 0.2);
  padding: 0.5rem 1rem;
  border-radius: 20px;
  backdrop-filter: blur(10px);
}

.back-link:hover {
  background: rgba(255, 255, 255, 0.3);
  transform: translateX(-5px);
}

.auth-container {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(20px);
  padding: 2.5rem;
  border-radius: 20px;
  width: 100%;
  max-width: 400px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3),
              0 0 0 1px rgba(255, 255, 255, 0.5);
  border: 2px solid rgba(255, 255, 255, 0.3);
}

h1 {
  color: #667eea;
  text-align: center;
  margin-bottom: 2rem;
  font-size: 2rem;
  font-weight: 800;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
}

.auth-form {
  display: flex;
  flex-direction: column;
  gap: 1.2rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

label {
  color: #333;
  font-size: 1rem;
  font-weight: 600;
}

input {
  padding: 1rem;
  border-radius: 12px;
  border: 2px solid #e0e0e0;
  background: #fff;
  color: #333;
  font-size: 1rem;
  transition: all 0.3s;
}

input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
  transform: translateY(-2px);
}

.submit-button {
  padding: 1rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 12px;
  font-size: 1.1rem;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.3s;
  margin-top: 0.5rem;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}

.submit-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.6);
}

.submit-button:active {
  transform: translateY(0);
}

.toggle-button {
  background: none;
  border: none;
  color: #667eea;
  cursor: pointer;
  padding: 0.8rem;
  font-size: 1rem;
  font-weight: 600;
  text-decoration: none;
  text-align: center;
  transition: all 0.3s;
  border-radius: 8px;
}

.toggle-button:hover {
  background: rgba(102, 126, 234, 0.1);
  transform: scale(1.02);
}

.error-message {
  color: #ff4444;
  background: rgba(255, 68, 68, 0.1);
  padding: 0.8rem;
  border-radius: 8px;
  text-align: center;
  font-size: 0.9rem;
  font-weight: 600;
  border: 1px solid rgba(255, 68, 68, 0.3);
}

.utility-buttons-top {
  position: absolute;
  top: 20px;
  right: 20px;
  display: flex;
  gap: 10px;
  z-index: 1001;
}

.source-button {
  padding: 10px 20px;
  background: rgba(33, 150, 243, 0.9);
  backdrop-filter: blur(10px);
  color: white;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-radius: 12px;
  cursor: pointer;
  font-size: 0.95rem;
  font-weight: 600;
  transition: all 0.3s;
  box-shadow: 0 4px 15px rgba(33, 150, 243, 0.3);
}

.source-button:hover {
  background: rgba(25, 118, 210, 0.95);
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(33, 150, 243, 0.5);
}

.guide-button {
  padding: 10px 20px;
  background: rgba(255, 152, 0, 0.9);
  backdrop-filter: blur(10px);
  color: white;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-radius: 12px;
  cursor: pointer;
  font-size: 0.95rem;
  font-weight: 600;
  transition: all 0.3s;
  box-shadow: 0 4px 15px rgba(255, 152, 0, 0.3);
}

.guide-button:hover {
  background: rgba(245, 124, 0, 0.95);
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(255, 152, 0, 0.5);
}

@media (max-width: 768px) {
  .auth-wrapper {
    width: 90%;
    max-width: 400px;
  }
  
  .auth-container {
    padding: 2rem;
  }
  
  h1 {
    font-size: 1.6rem;
  }
  
  .utility-buttons-top {
    top: 10px;
    right: 10px;
    gap: 5px;
  }
  
  .source-button,
  .guide-button {
    padding: 8px 12px;
    font-size: 0.85rem;
  }
}
</style> 