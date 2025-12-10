<template>
    <div class="shooting-game" :class="theme">
      <!-- Score + Exit -->
      <div class="top">
        <p class="score">Score: {{ score }}</p>
        <button class="exit" @click="$emit('exit')">Exit</button>
      </div>
  
      <!-- Game Area -->
      <div class="game-area" ref="gameArea">
        <!-- Falling stars background -->
        <div v-for="star in stars" :key="star.id" class="star" :style="{ top: star.y + 'px', left: star.x + 'px', opacity: star.opacity }">✨</div>
  
        <!-- Targets -->
        <div
          v-for="t in targets"
          :key="t.id"
          class="target"
          :class="{ bonus: t.bonus }"
          :style="{ top: t.y + 'px', left: t.x + 'px', fontSize: t.size + 'px' }"
          @click="hitTarget(t.id)"
        >
          🎯
        </div>
  
        <!-- Crosshair -->
        <div class="crosshair" :style="{ top: mouseY + 'px', left: mouseX + 'px' }">+</div>
      </div>
  
      <!-- Game Over -->
      <div v-if="gameOver" class="overlay">
        <h2>Game Over!</h2>
        <p>Your Score: {{ score }}</p>
        <button @click="restart">Play Again</button>
      </div>
    </div>
  </template>
  
  <script setup>
  import { ref, onMounted, onUnmounted } from "vue";
  
  const props = defineProps({ theme: String });
  
  const score = ref(0);
  const targets = ref([]);
  const stars = ref([]);
  const mouseX = ref(0);
  const mouseY = ref(0);
  const gameOver = ref(false);
  const gameArea = ref(null);
  
  let spawnInterval = null;
  let moveInterval = null;
  
  // ========== SPAWN TARGET ==========
  function spawnTarget() {
    const area = gameArea.value;
    if (!area) return;
  
    const id = Date.now() + Math.random();
    const x = Math.random() * (area.clientWidth - 40);
    const y = area.clientHeight + 40; // spawn off-screen bottom
    const size = Math.random() * 15 + 25; // 25px to 40px
    const bonus = Math.random() < 0.15; // 15% chance to be bonus
    const speed = Math.random() * 0.5 + 0.5; // slower targets
  
    targets.value.push({ id, x, y, speed, size, bonus });
  }
  
  // ========== MOVE TARGETS ==========
  function moveTargets() {
    targets.value.forEach(t => {
      t.y -= t.speed * 3; // slower than original
  
      if (t.y < -50) endGame();
    });
  
    targets.value = targets.value.filter(t => t.y > -60);
  
    // Move stars
    stars.value.forEach(s => {
      s.y += s.speed;
      if (s.y > gameArea.value.clientHeight) s.y = -20;
    });
  }
  
  // ========== HIT TARGET ==========
  function hitTarget(id) {
    const t = targets.value.find(t => t.id === id);
    score.value += t.bonus ? 5 : 1; // bonus target = +5 points
    targets.value = targets.value.filter(t => t.id !== id);
  }
  
  // ========== END GAME ==========
  function endGame() {
    gameOver.value = true;
    clearInterval(spawnInterval);
    clearInterval(moveInterval);
    targets.value = [];
  }
  
  // ========== RESET ==========
  function restart() {
    score.value = 0;
    gameOver.value = false;
    startGame();
  }
  
  // ========== SPAWN STARS ==========
  function spawnStars() {
    const area = gameArea.value;
    stars.value = Array.from({ length: 30 }).map(() => ({
      id: Math.random(),
      x: Math.random() * area.clientWidth,
      y: Math.random() * area.clientHeight,
      speed: Math.random() * 0.3 + 0.1,
      opacity: Math.random() * 0.5 + 0.5
    }));
  }
  
  // ========== START GAME ==========
  function startGame() {
    spawnTarget();
    spawnStars();
    spawnInterval = setInterval(spawnTarget, 900);
    moveInterval = setInterval(moveTargets, 25);
  }
  
  onMounted(() => {
    startGame();
  
    window.addEventListener("mousemove", e => {
      const rect = gameArea.value.getBoundingClientRect();
      mouseX.value = e.clientX - rect.left - 10;
      mouseY.value = e.clientY - rect.top - 10;
    });
  });
  
  onUnmounted(() => {
    clearInterval(spawnInterval);
    clearInterval(moveInterval);
  });
  </script>
  
  <style scoped>
  .shooting-game {
    width: 100%;
    height: 100%;
    position: relative;
    overflow: hidden;
    background: radial-gradient(circle at top, #001, #004);
  }
  
  /* Score + Exit */
  .top {
    position: absolute;
    width: 100%;
    display: flex;
    justify-content: space-between;
    padding: 1rem;
    font-size: 1.2rem;
    z-index: 10;
  }
  
  .exit {
    padding: 6px 12px;
    border: none;
    border-radius: 6px;
    cursor: pointer;
  }
  
  .game-area {
    width: 100%;
    height: 100%;
    position: relative;
    cursor: none;
  }
  
  /* Stars */
  .star {
    position: absolute;
    font-size: 1rem;
    pointer-events: none;
    color: #fff;
  }
  
  /* Targets */
  .target {
    position: absolute;
    cursor: pointer;
    transition: transform 0.1s;
  }
  
  .target:active {
    transform: scale(0.8);
  }
  
  .target.bonus {
    color: gold;
    text-shadow: 0 0 6px yellow;
  }
  
  /* Crosshair */
  .crosshair {
    position: absolute;
    font-size: 2rem;
    pointer-events: none;
    color: white;
    text-shadow: 0 0 4px black;
  }
  
  /* Overlay (Game Over) */
  .overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0,0,0,0.45);
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    gap: 1rem;
    font-size: 1.8rem;
    color: white;
  }
  </style>
  