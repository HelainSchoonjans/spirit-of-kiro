<template>
  <div class="home">
    <div class="stars"></div>
    <div class="stars2"></div>
    <div class="stars3"></div>
    
    <div class="hero">
      <div class="hero-content">
        <div class="hero-text">
          <div class="title-container">
            <h1 class="glitch" data-text="Spirit of Kiro">Spirit of Kiro</h1>
            <p class="subtitle">✨ An Infinite Crafting Workshop ✨</p>
          </div>
          
          <div class="features">
            <div class="feature">🎲 Infinite Items</div>
            <div class="feature">⚒️ Free-form Crafting</div>
            <div class="feature">💎 AI-Powered Magic</div>
          </div>
          
          <router-link to="/play" class="play-button">
            <span class="button-text">Enter the Workshop</span>
            <span class="button-glow"></span>
          </router-link>
          
          <p class="hint">Every item is unique. Every craft is possible.</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.home {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  background: radial-gradient(ellipse at bottom, #1b2735 0%, #090a0f 100%);
  color: white;
  text-align: center;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  overflow: hidden;
  position: relative;
}

/* Animated starfield background */
@keyframes animStar {
  from {
    transform: translateY(0px);
  }
  to {
    transform: translateY(-2000px);
  }
}

.stars, .stars2, .stars3 {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.stars {
  background: transparent url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" width="2" height="2"><circle cx="1" cy="1" r="1" fill="white"/></svg>') repeat;
  background-size: 200px 200px;
  animation: animStar 100s linear infinite;
  opacity: 0.3;
}

.stars2 {
  background: transparent url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" width="2" height="2"><circle cx="1" cy="1" r="1" fill="white"/></svg>') repeat;
  background-size: 300px 300px;
  animation: animStar 150s linear infinite;
  opacity: 0.2;
}

.stars3 {
  background: transparent url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" width="3" height="3"><circle cx="1.5" cy="1.5" r="1.5" fill="white"/></svg>') repeat;
  background-size: 400px 400px;
  animation: animStar 200s linear infinite;
  opacity: 0.15;
}

.hero {
  padding: 2rem;
  width: 100%;
  max-width: 900px;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  position: relative;
  z-index: 1;
}

.hero-content {
  display: flex;
  align-items: center;
  justify-content: center;
  animation: fadeInUp 1s ease-out;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.hero-text {
  text-align: center;
}

.title-container {
  margin-bottom: 3rem;
}

/* Glitch effect on title */
h1 {
  font-size: 5rem;
  font-weight: 800;
  margin-bottom: 1rem;
  color: white;
  text-shadow: 0 0 20px rgba(138, 43, 226, 0.5),
               0 0 40px rgba(138, 43, 226, 0.3);
  letter-spacing: 0.05em;
  position: relative;
  animation: glow 2s ease-in-out infinite alternate;
}

@keyframes glow {
  from {
    text-shadow: 0 0 20px rgba(138, 43, 226, 0.5),
                 0 0 40px rgba(138, 43, 226, 0.3);
  }
  to {
    text-shadow: 0 0 30px rgba(138, 43, 226, 0.8),
                 0 0 60px rgba(138, 43, 226, 0.5),
                 0 0 80px rgba(138, 43, 226, 0.3);
  }
}

.glitch:hover {
  animation: glitch 0.3s ease-in-out;
}

@keyframes glitch {
  0%, 100% {
    transform: translate(0);
  }
  20% {
    transform: translate(-2px, 2px);
  }
  40% {
    transform: translate(-2px, -2px);
  }
  60% {
    transform: translate(2px, 2px);
  }
  80% {
    transform: translate(2px, -2px);
  }
}

.subtitle {
  font-size: 1.5rem;
  color: #ffd700;
  font-weight: 300;
  letter-spacing: 0.1em;
  animation: float 3s ease-in-out infinite;
}

@keyframes float {
  0%, 100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-10px);
  }
}

.features {
  display: flex;
  gap: 2rem;
  justify-content: center;
  margin: 2rem 0 3rem;
  flex-wrap: wrap;
}

.feature {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  padding: 1rem 1.5rem;
  border-radius: 20px;
  border: 2px solid rgba(138, 43, 226, 0.3);
  font-size: 1.1rem;
  font-weight: 500;
  transition: all 0.3s ease;
  animation: fadeInUp 1s ease-out backwards;
}

.feature:nth-child(1) {
  animation-delay: 0.2s;
}

.feature:nth-child(2) {
  animation-delay: 0.4s;
}

.feature:nth-child(3) {
  animation-delay: 0.6s;
}

.feature:hover {
  transform: translateY(-5px) scale(1.05);
  border-color: rgba(138, 43, 226, 0.8);
  box-shadow: 0 10px 30px rgba(138, 43, 226, 0.4);
}

.play-button {
  display: inline-block;
  position: relative;
  padding: 1.5rem 4rem;
  font-size: 1.4rem;
  font-weight: 700;
  text-decoration: none;
  color: white;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 50px;
  transition: all 0.3s ease;
  overflow: hidden;
  box-shadow: 0 10px 40px rgba(102, 126, 234, 0.4);
  animation: fadeInUp 1s ease-out 0.8s backwards;
  letter-spacing: 0.05em;
}

.button-text {
  position: relative;
  z-index: 2;
}

.button-glow {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
  transition: left 0.5s;
}

.play-button:hover {
  transform: translateY(-3px) scale(1.05);
  box-shadow: 0 15px 50px rgba(102, 126, 234, 0.6);
}

.play-button:hover .button-glow {
  left: 100%;
}

.play-button:active {
  transform: translateY(-1px) scale(1.02);
}

.hint {
  margin-top: 2rem;
  font-size: 1rem;
  color: rgba(255, 255, 255, 0.6);
  font-style: italic;
  animation: fadeInUp 1s ease-out 1s backwards;
}

@media (max-width: 768px) {
  h1 {
    font-size: 3rem;
  }

  .subtitle {
    font-size: 1.2rem;
  }

  .features {
    flex-direction: column;
    gap: 1rem;
  }

  .feature {
    font-size: 1rem;
    padding: 0.8rem 1.2rem;
  }

  .play-button {
    padding: 1.2rem 3rem;
    font-size: 1.2rem;
  }

  .hint {
    font-size: 0.9rem;
  }
}
</style>