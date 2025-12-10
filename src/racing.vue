<template>
    <div class="racing-wrapper" :class="theme">
      <canvas ref="canvas" width="400" height="600"></canvas>
  
      <div class="ui">
        <p>Score: {{ score }}</p>
        <p>Level: {{ level }}</p>
        <p v-if="powerShield">🛡 Shield Active</p>
        <button @click="exitGame">Exit</button>
      </div>
    </div>
  </template>
  
  <script setup>
  import { ref, onMounted, onBeforeUnmount } from "vue"
  
  const props = defineProps({
    theme: String,
    scoreboard: Object
  })
  
  const emit = defineEmits(["exit", "update-score"])
  
  const canvas = ref(null)
  let ctx = null
  
  // =============================
  //  GAME STATE
  // =============================
  let player = { x: 180, y: 520, w: 40, h: 60, speed: 6, emoji: "🚗" }
  let obstacles = []
  let powerups = []
  let keys = {}
  let gameOver = false
  let frame = 0
  
  // Reactive refs for UI
  const score = ref(0)
  const level = ref(1)
  const powerShield = ref(false)
  let slowMotion = false
  let slowMotionTimer = 0
  
  // Listen to keyboard input for left/right movement
  window.addEventListener("keydown", e => keys[e.key] = true)
  window.addEventListener("keyup", e => keys[e.key] = false)
  
  // =============================
  //  SPAWN OBSTACLES (other cars)
  // =============================
  function spawnObstacle() {
    // Obstacles are random car emojis
    const carEmojis = ["🚕", "🚙", "🚓", "🚗"]
    obstacles.push({
      x: Math.random() * 330 + 20,
      y: -60,
      w: 40,
      h: 60,
      speed: 3 + level.value,
      emoji: carEmojis[Math.floor(Math.random() * carEmojis.length)]
    })
  }
  
  // =============================
  //  SPAWN POWERUPS
  // =============================
  function spawnPowerup() {
    const types = ["shield", "bonus", "slow"]
    const emojis = { shield: "🛡", bonus: "💰", slow: "🐢" }
    const type = types[Math.floor(Math.random() * types.length)]
  
    powerups.push({
      type,
      x: Math.random() * 330 + 20,
      y: -40,
      w: 40,
      h: 40,
      speed: 2,
      emoji: emojis[type]
    })
  }
  
  // =============================
  //  MAIN GAME LOOP
  // =============================
  function update() {
    if (gameOver) return
  
    frame++
    score.value = Math.floor(frame / 5)
  
    // Level up every 300 points
    if (score.value % 300 === 0 && score.value !== 0) {
      level.value++
    }
  
    // Handle slow-motion effect
    if (slowMotion) {
      slowMotionTimer--
      if (slowMotionTimer <= 0) slowMotion = false
    }
  
    // Spawn obstacles faster at higher levels
    const obstacleRate = Math.max(40 - level.value * 2, 10)
    if (frame % obstacleRate === 0) spawnObstacle()
  
    // Random powerups
    if (frame % 400 === 0) spawnPowerup()
  
    // Move player left/right
    if (keys["ArrowLeft"] && player.x > 0) player.x -= player.speed
    if (keys["ArrowRight"] && player.x < 360) player.x += player.speed
  
    // Move obstacles down the road
    obstacles.forEach(o => {
      o.y += slowMotion ? o.speed * 0.5 : o.speed
    })
  
    // Move powerups down
    powerups.forEach(p => p.y += 3)
  
    // Remove off-screen items
    obstacles = obstacles.filter(o => o.y < 650)
    powerups = powerups.filter(p => p.y < 650)
  
    // Check collisions
    checkObstacleCollision()
    checkPowerupCollision()
  
    draw()
    requestAnimationFrame(update)
  }
  
  // =============================
  //  COLLISIONS
  // =============================
  function rectsOverlap(a, b) {
    return (
      a.x < b.x + b.w &&
      a.x + a.w > b.x &&
      a.y < b.y + b.h &&
      a.y + a.h > b.y
    )
  }
  
  function checkObstacleCollision() {
    obstacles.forEach(o => {
      if (rectsOverlap(player, o)) {
        if (powerShield.value) {
          // Shield absorbs crash
          powerShield.value = false
          o.y = 700
        } else {
          endGame()
        }
      }
    })
  }
  
  function checkPowerupCollision() {
    powerups.forEach((p, i) => {
      if (rectsOverlap(player, p)) {
        if (p.type === "shield") powerShield.value = true
        if (p.type === "bonus") score.value += 50
        if (p.type === "slow") {
          slowMotion = true
          slowMotionTimer = 300
        }
        powerups.splice(i, 1)
      }
    })
  }
  
  // =============================
  //  DRAW EVERYTHING
  // =============================
  function draw() {
    ctx.clearRect(0, 0, 400, 600)
  
    // Road background
    ctx.fillStyle = "#555"
    ctx.fillRect(0, 0, 400, 600)
  
    // Lane lines
    ctx.fillStyle = "white"
    for (let y = (frame * 5) % 40; y < 600; y += 40) {
      ctx.fillRect(195, y, 10, 20)
      ctx.fillRect(295, y, 10, 20)
    }
  
    // Trees on sides
    ctx.fillStyle = "green"
    for (let y = 0; y < 600; y += 80) {
      ctx.fillRect(10, (y + frame * 2) % 600, 20, 40)
      ctx.fillRect(370, (y + frame * 2) % 600, 20, 40)
    }
  
    // Draw player as emoji
    ctx.font = "50px Arial"
    ctx.fillText(player.emoji, player.x, player.y)
  
    // Draw obstacles as emojis
    obstacles.forEach(o => {
      ctx.fillText(o.emoji, o.x, o.y)
    })
  
    // Draw powerups as emojis
    powerups.forEach(p => {
      ctx.fillText(p.emoji, p.x, p.y)
    })
  }
  
  // =============================
  //  GAME OVER
  // =============================
  function endGame() {
    gameOver = true
    ctx.fillStyle = "white"
    ctx.font = "32px Arial"
    ctx.fillText("Crash!", 150, 300)
    emit("update-score", score.value >= 600 ? "win" : "loss")
    setTimeout(() => emit("exit"), 1500)
  }
  
  // Exit button
  function exitGame() {
    gameOver = true
    emit("exit")
  }
  
  onMounted(() => {
    ctx = canvas.value.getContext("2d")
    update()
  })
  
  onBeforeUnmount(() => {
    keys = {}
  })
  </script>
  
  <style scoped>
  .racing-wrapper {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
  }
  
  canvas {
    border: 4px solid #fff;
    background: #333;
  }
  
  .ui {
    margin-top: 1rem;
    display: flex;
    gap: 1rem;
    align-items: center;
  }
  
  button {
    padding: 0.5rem 1rem;
    border-radius: 6px;
    border: none;
    cursor: pointer;
  }
  
  .mode1 button {
    background: #ef798a;
    color: white;
  }
  
  .mode2 button {
    background: #734128;
    color: white;
  }
  </style>
  