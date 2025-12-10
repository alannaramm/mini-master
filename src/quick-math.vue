<template>
    <div class="quiz-overlay">
      <div class="quiz-card animate-popup">
        <h2 class="title">🧮 Quick Math</h2>
  
        <!-- Difficulty selector -->
        <div class="difficulty-select">
          <button
            v-for="mode in ['Easy','Hard']"
            :key="mode"
            :class="['difficulty-btn', { active: difficulty === mode }]"
            @click="setDifficulty(mode)"
          >
            {{ mode }}
          </button>
        </div>
  
        <!-- Countdown timer -->
        <p class="timer">Time left: {{ timer }}s</p>
  
        <!-- The question -->
        <p class="question">{{ questionText }}</p>
  
        <!-- Answer input -->
        <input
          v-model="answer"
          type="number"
          placeholder="Type answer..."
          @keyup.enter="checkAnswer"
          class="answer-input"
        />
  
        <!-- Submit and Exit buttons -->
        <button class="main-btn" @click="checkAnswer">Submit</button>
        <button class="exit-btn" @click="$emit('exit')">Exit</button>
  
        <!-- Feedback message -->
        <p :class="['result', resultColor]">{{ result }}</p>
  
        <!-- Fun floating numbers in background -->
        <div v-for="n in floatingNumbers" :key="n.id" class="floating-number" :style="{ left: n.x + 'px', top: n.y + 'px', fontSize: n.size + 'px', opacity: n.opacity }">
          {{ n.value }}
        </div>
      </div>
    </div>
  </template>
  
  <script setup>
  import { ref, onMounted, onUnmounted } from "vue";
  
  defineProps(["theme"]);
  const emit = defineEmits(["exit"]);
  
  const difficulty = ref("Easy");
  const questionText = ref("");
  const answer = ref("");
  const result = ref("");
  const resultColor = ref("");
  
  let correctAnswer = 0;
  let timer = ref(15); // 15 seconds per question
  let countdownInterval = null;
  let streak = 0; // combo streak
  const floatingNumbers = ref([]); // animated numbers background
  
  // ========== SWITCH DIFFICULTY ==========
  function setDifficulty(mode) {
    difficulty.value = mode;
    streak = 0; // reset streak
    newQuestion();
  }
  
  // ========== GENERATE NEW QUESTION ==========
  function newQuestion() {
    let a, b;
    // Easy = small numbers
    if (difficulty.value === "Easy") {
      a = Math.floor(Math.random() * 10) + 1;
      b = Math.floor(Math.random() * 10) + 1;
      correctAnswer = a + b;
      questionText.value = `${a} + ${b}`;
    } else {
      // Hard = bigger numbers + random operator
      a = Math.floor(Math.random() * 50) + 10;
      b = Math.floor(Math.random() * 50) + 10;
      const op = ["+", "-", "*"][Math.floor(Math.random() * 3)];
      if (op === "+") correctAnswer = a + b;
      if (op === "-") correctAnswer = a - b;
      if (op === "*") correctAnswer = a * b;
      questionText.value = `${a} ${op} ${b}`;
    }
  
    answer.value = "";
    result.value = "";
    resultColor.value = "";
    timer.value = 15;
  
    startCountdown();
  }
  
  // ========== CHECK ANSWER ==========
  function checkAnswer() {
    if (Number(answer.value) === correctAnswer) {
      streak++;
      result.value = `Correct! Streak: ${streak}`;
      resultColor.value = "correct";
      spawnFloatingNumbers(1 + streak); // spawn fun numbers
      setTimeout(newQuestion, 700);
    } else {
      streak = 0;
      result.value = "Try again!";
      resultColor.value = "wrong";
    }
  }
  
  // ========== TIMER ==========
  function startCountdown() {
    clearInterval(countdownInterval);
    countdownInterval = setInterval(() => {
      timer.value--;
      if (timer.value <= 0) {
        clearInterval(countdownInterval);
        result.value = "Time's up!";
        resultColor.value = "wrong";
        streak = 0;
        setTimeout(newQuestion, 700);
      }
    }, 1000);
  }
  
  // ========== FLOATING NUMBERS EFFECT ==========
  function spawnFloatingNumbers(count = 1) {
    const areaWidth = 300; // approximate card width
    for (let i = 0; i < count; i++) {
      floatingNumbers.value.push({
        id: Date.now() + Math.random(),
        x: Math.random() * areaWidth,
        y: 100,
        value: Math.floor(Math.random() * 10),
        size: Math.random() * 14 + 10,
        opacity: Math.random() * 0.8 + 0.3
      });
    }
  
    // Animate numbers moving up
    const interval = setInterval(() => {
      floatingNumbers.value.forEach(n => n.y -= 1);
      floatingNumbers.value = floatingNumbers.value.filter(n => n.y > -20);
      if (floatingNumbers.value.length === 0) clearInterval(interval);
    }, 30);
  }
  
  newQuestion();
  
  onUnmounted(() => {
    clearInterval(countdownInterval);
  });
  </script>
  
  <style scoped>
  .quiz-overlay {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.35);
    backdrop-filter: blur(4px);
    display: flex;
    justify-content: center;
    align-items: center;
  }
  
  .quiz-card {
    background: white;
    width: 85%;
    max-width: 360px;
    padding: 1.5rem;
    border-radius: 22px;
    text-align: center;
    box-shadow: 0 10px 30px rgba(0,0,0,0.15);
    position: relative;
    overflow: hidden;
  }
  
  .title {
    font-size: 1.8rem;
    font-weight: bold;
    margin-bottom: 1rem;
  }
  
  .difficulty-select {
    display: flex;
    justify-content: center;
    gap: 0.5rem;
    margin-bottom: 0.5rem;
  }
  
  .difficulty-btn {
    padding: 0.35rem 0.9rem;
    border-radius: 12px;
    border: none;
    background: #e3e3e3;
    cursor: pointer;
    transition: 0.2s;
  }
  
  .difficulty-btn.active {
    background: #6a5acd;
    color: white;
  }
  
  .timer {
    font-size: 1.2rem;
    margin-bottom: 0.8rem;
    font-weight: bold;
  }
  
  .question {
    font-size: 1.6rem;
    font-weight: bold;
    margin: 0.8rem 0;
  }
  
  .answer-input {
    width: 100%;
    padding: 0.7rem;
    border-radius: 12px;
    border: 1px solid #bbb;
    text-align: center;
    margin-bottom: 1rem;
    font-size: 1.1rem;
  }
  
  .main-btn {
    width: 100%;
    background: #6a5acd;
    color: white;
    padding: 0.7rem;
    border-radius: 14px;
    margin-bottom: 0.5rem;
    cursor: pointer;
  }
  
  .exit-btn {
    width: 100%;
    background: #ddd;
    padding: 0.6rem;
    border-radius: 14px;
    cursor: pointer;
  }
  
  .correct {
    color: #27ae60;
  }
  .wrong {
    color: #e74c3c;
  }
  
  @keyframes pop {
    0% { transform: scale(0.8); opacity: 0; }
    100% { transform: scale(1); opacity: 1; }
  }
  .animate-popup {
    animation: pop 0.25s ease-out;
  }
  
  /* Floating numbers effect */
  .floating-number {
    position: absolute;
    pointer-events: none;
    color: #ff9800;
    font-weight: bold;
    user-select: none;
  }
  </style>
  