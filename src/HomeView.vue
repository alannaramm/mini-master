<template>
  <div :class="['home', theme]">

    <!-- Full Pink Aesthetic Background -->
    <div :class="['full-bg', theme]">
      <!-- Floating Emojis for extra cute vibes (pink mode only, welcome page) -->
      <div
        v-if="theme === 'mode1' && !ready && !currentGame"
        class="sprite-container"
      >
        <div
          v-for="n in 150"
          :key="n"
          class="sprite"
          :style="{
            top: Math.random() * 100 + 'vh',
            left: Math.random() * 100 + 'vw',
            fontSize: (Math.random() * 0.7 + 0.5) + 'rem',
            animationDuration: (Math.random() * 4 + 2) + 's'
          }"
        >
          🎀✨❤️💖
        </div>
      </div>
    </div>

    <!-- Timer in top-right corner when game is active -->
    <div v-if="currentGame" class="game-timer">
      ⏱ {{ timer }}s
    </div>

    <!-- Title -->
    <h1 class="title" v-if="!currentGame">Mini Master</h1>

    <!-- Name Input -->
    <div v-if="!savedName && !currentGame" class="name-input">
      <label>Enter your name:</label>
      <input v-model="playerName" placeholder="Your name" />
      <button @click="saveName">Save</button>
      <p class="note">✨ Don't worry, we won't forget your name 💕</p>
    </div>

    <!-- Welcome Screen -->
    <div v-else-if="!ready && !currentGame">
      <p>Welcome, <strong>{{ savedName }}</strong>! Ready to start?</p>
      <button @click="startCountdown">Yes! 💖</button>
      <p class="note">💌 Take a deep breath, relax, and let’s have some fun!</p>
    </div>

    <!-- Countdown -->
    <div v-else-if="countdownActive" class="countdown">
      <span>{{ countdown }}</span>
    </div>

    <!-- Game Menu -->
    <div v-else-if="!currentGame" class="games">
      <p>Let’s play, {{ savedName }} 🎮</p>

      <!-- Scoreboard -->
      <div class="scoreboard">
        <p><strong>Scoreboard</strong></p>
        <p>Wins: {{ scoreboard.wins }} | Losses: {{ scoreboard.losses }} | Draws: {{ scoreboard.draws }}</p>
        <p class="note">💡 Every game is a new chance! Don’t stress 💕</p>
      </div>

      <!-- Game Buttons with glitter on click -->
      <button
        v-for="(game, key) in gameList"
        :key="key"
        :class="{ glitter: currentGame === key }"
        @click="play(key)"
      >
        {{ game.icon }} {{ game.label }}
      </button>
    </div>

    <!-- GAME CONTAINER -->
    <div v-if="currentGame" class="game-container">
      <component
        :is="activeGameComponent"
        :theme="theme"
        :scoreboard="scoreboard"
        @exit="exitGame"
        @update-score="updateScore"
      />
      <p class="note" v-if="currentGame">💖 Remember: Have fun, not stress 💕</p>
    </div>

    <!-- Theme Switch -->
    <div class="theme-switch" v-if="!currentGame">
      <label>Theme:</label>
      <select v-model="theme">
        <option value="mode1">Pinkish ✨</option>
        <option value="mode2">Dark/Gold ✨</option>
      </select>
      <p class="note">💖 Pick a vibe, make it yours!</p>
    </div>

  </div>
</template>

<script setup>
import { ref, computed, watch } from "vue"
import TicTacToe from "./tic-tac-toe.vue"
import Racing from "./racing.vue"
import Scrabble from "./scrabble.vue"
import QuickMath from "./quick-math.vue"
import ShootingGame from "./shooting-game.vue"

// ======================================================
// Player & UI State
// ======================================================
const playerName = ref("")
const savedName = ref("")
const ready = ref(false)
const countdownActive = ref(false)
const countdown = ref("")
const theme = ref("mode1")

// Game & Score
const currentGame = ref(null)
const scoreboard = ref({ wins: 0, losses: 0, draws: 0 })

const stored = localStorage.getItem("scoreboard")
if (stored) scoreboard.value = JSON.parse(stored)

watch(scoreboard, val => {
  localStorage.setItem("scoreboard", JSON.stringify(val))
}, { deep: true })

// ======================================================
// Game Timer (shown during each game)
// ======================================================
const timer = ref(0)
let timerInterval = null

watch(currentGame, (newGame) => {
  if (newGame) {
    timer.value = 0
    clearInterval(timerInterval)
    timerInterval = setInterval(() => {
      timer.value++
    }, 1000)
  } else {
    clearInterval(timerInterval)
  }
})

// ======================================================
// Games
// ======================================================
const gameList = {
  "tic-tac-toe": { label: "Tic Tac Toe", icon: "🎮", component: TicTacToe },
  "racing":     { label: "Racing Game", icon: "🏎️", component: Racing },
  "scrabble":   { label: "Word Scramble", icon: "🔤", component: Scrabble },
  "quick-math": { label: "Quick Math", icon: "🧠", component: QuickMath },
  "shooting":   { label: "Shooter Game", icon: "🔫", component: ShootingGame }
}

const activeGameComponent = computed(() => currentGame.value ? gameList[currentGame.value].component : null)

// ======================================================
// Functions
// ======================================================
function saveName() {
  if (playerName.value.trim()) savedName.value = playerName.value.trim()
}

function startCountdown() {
  countdownActive.value = true
  const steps = ["3", "2", "1", "Go! ✨"]
  let idx = 0

  const interval = setInterval(() => {
    countdown.value = steps[idx]
    idx++
    if (idx === steps.length) {
      clearInterval(interval)
      countdownActive.value = false
      ready.value = true
    }
  }, 1000)
}

function play(game) {
  currentGame.value = game
}

function exitGame() {
  currentGame.value = null
}

function updateScore(result) {
  if (result === "win") scoreboard.value.wins++
  if (result === "loss") scoreboard.value.losses++
  if (result === "draw") scoreboard.value.draws++
}
</script>

<style scoped>
/* Full background for both modes */
.full-bg.mode1 {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, #ffc0cb, #ffb6c1, #ffe4e1);
  z-index: -2;
}

.full-bg.mode2 {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, #734128, #c7a07a, #30221f);
  z-index: -2;
}

/* Glitter effect for buttons when clicked */
button.glitter {
  box-shadow: 0 0 10px 3px #fff2ff, 0 0 15px 5px #ffb6c1, 0 0 20px 10px #ffe4e1;
  animation: sparkle 1.5s ease infinite;
}

@keyframes sparkle {
  0%, 100% { box-shadow: 0 0 10px 3px #fff2ff, 0 0 15px 5px #ffb6c1, 0 0 20px 10px #ffe4e1; }
  50% { box-shadow: 0 0 20px 5px #fff2ff, 0 0 25px 8px #ffb6c1, 0 0 30px 15px #ffe4e1; }
}

/* Game Timer */
.game-timer {
  position: fixed;
  top: 1rem;
  right: 1rem;
  font-size: 1.2rem;
  background: rgba(255, 182, 193, 0.5);
  padding: 0.4rem 0.8rem;
  border-radius: 10px;
  font-weight: bold;
  color: #613f75;
  backdrop-filter: blur(4px);
  z-index: 10;
}

/* Title & Inputs */
.home {
  width: 100vw;
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 2rem;
  text-align: center;
  font-family: "Comic Sans MS", cursive, sans-serif;
  position: relative;
  transition: 0.5s ease;
}

.title {
  font-size: 3rem;
  font-weight: bold;
  color: #613f75;
  text-shadow: 2px 2px 8px #fff;
}

input {
  padding: 0.5rem;
  border-radius: 10px;
  border: 1px solid #ccc;
  outline: none;
}

button {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  transition: 0.3s ease;
  background-color: #ef798a;
  color: #fff;
  font-weight: bold;
}

button:hover {
  transform: scale(1.05);
  background-color: #f7a9a8;
}

.name-input .note, .scoreboard .note, .theme-switch .note, .game-container .note {
  font-size: 0.9rem;
  color: #613f75;
  margin-top: 0.3rem;
  opacity: 0.85;
  font-style: italic;
}

/* Countdown */
.countdown {
  font-size: 4rem;
  font-weight: bold;
  animation: pop 0.8s ease;
}

@keyframes pop {
  0% { transform: scale(0); opacity: 0; }
  50% { transform: scale(1.5); opacity: 1; }
  100% { transform: scale(1); opacity: 1; }
}

/* Floating emojis */
.sprite-container {
  position: fixed;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: -1;
}

.sprite {
  position: absolute;
  animation: floatRotate linear infinite;
}

@keyframes floatRotate {
  0% { transform: translate(0,0) rotate(0deg); }
  50% { transform: translate(10px,-10px) rotate(180deg); }
  100% { transform: translate(0,0) rotate(360deg); }
}

/* Scoreboard & Game Container */
.scoreboard {
  margin-bottom: 1rem;
  font-size: 1.1rem;
}

.game-container {
  width: 100%;
  height: 100%;
}

/* Theme Switch */
.theme-switch {
  margin-top: 1rem;
}
</style>
