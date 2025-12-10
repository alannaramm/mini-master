<template>
    <div class="game-box">
      <h2>Word Scramble 🔤</h2>
  
      <!-- MODE SELECT -->
      <div v-if="!started" class="mode-select">
        <p>Select difficulty:</p>
        <button @click="startGame('easy')">Easy 🌸</button>
        <button @click="startGame('hard')">Hard 🔥</button>
        <button class="exit" @click="$emit('exit')">Exit</button>
      </div>
  
      <!-- GAME -->
      <div v-else>
        <p>Difficulty: <strong>{{ mode }}</strong></p>
        <p>Score: <strong>{{ localScore }}</strong></p>
  
        <h1 class="scrambled">{{ scrambled }}</h1>
  
        <input
          v-model="guess"
          placeholder="Type your guess..."
          @keyup.enter="checkGuess"
        />
  
        <div class="buttons">
          <button @click="checkGuess">Submit</button>
          <button @click="giveHint">Hint</button>
          <button @click="newWord">Next Word</button>
          <button class="exit" @click="$emit('exit')">Exit</button>
        </div>
  
        <p class="hint" v-if="hint">Hint: {{ hint }}</p>
        <p class="message" :class="messageClass">{{ message }}</p>
      </div>
    </div>
  </template>
  
  <script setup>
  import { ref } from "vue"
  
  const emit = defineEmits(["exit", "update-score"])
  
  // WORD BANKS
  const easyWords = [
    "apple", "chair", "water", "light", "phone", "tiger", "music", "candy"
  ]
  
  const hardWords = [
    "helicopter", "pineapple", "notebook", "astronomy", "laboratory",
    "electricity", "generation", "technology"
  ]
  
  const mode = ref("")
  const original = ref("")
  const scrambled = ref("")
  const guess = ref("")
  const message = ref("")
  const messageClass = ref("")
  const started = ref(false)
  const hint = ref("")
  const localScore = ref(0)
  
  function shuffle(word) {
    return word.split("").sort(() => Math.random() - 0.5).join("")
  }
  
  function startGame(selectedMode) {
    mode.value = selectedMode
    started.value = true
    localScore.value = 0
    newWord()
  }
  
  function newWord() {
    let bank = mode.value === "easy" ? easyWords : hardWords
    original.value = bank[Math.floor(Math.random() * bank.length)]
    scrambled.value = shuffle(original.value)
    guess.value = ""
    message.value = ""
    messageClass.value = ""
    hint.value = ""
  }
  
  function checkGuess() {
    if (!guess.value.trim()) return
  
    if (guess.value.trim().toLowerCase() === original.value.toLowerCase()) {
      message.value = "Correct! 🎉"
      messageClass.value = "correct"
      localScore.value++
      emit("update-score", "win")
      setTimeout(() => newWord(), 1200)
    } else {
      message.value = "Wrong 😭 Try again!"
      messageClass.value = "wrong"
    }
  }
  
  function giveHint() {
    hint.value = original.value[0] + " _ _ _"
  }
  </script>
  
  <style scoped>
  .game-box {
    text-align: center;
    padding: 2rem;
    max-width: 400px;
    margin: auto;
  }
  
  .scrambled {
    font-size: 2.5rem;
    font-weight: bold;
    margin: 1rem 0;
    letter-spacing: 6px;
  }
  
  input {
    width: 80%;
    padding: 0.7rem;
    border-radius: 6px;
    border: 1px solid #aaa;
  }
  
  .mode-select button {
    margin: 0.5rem;
  }
  
  .buttons {
    margin-top: 1rem;
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 0.6rem;
  }
  
  button {
    padding: 0.6rem 1rem;
    border-radius: 6px;
    border: none;
    cursor: pointer;
  }
  
  .exit {
    background: #b14c4c;
    color: white;
  }
  
  .hint {
    margin-top: 0.7rem;
    font-style: italic;
  }
  
  .message {
    margin-top: 1rem;
    font-size: 1.3rem;
    font-weight: bold;
  }
  
  .correct {
    color: green;
  }
  
  .wrong {
    color: red;
  }
  </style>
  