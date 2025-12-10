<template>
  <div :class="['tic-tac-toe', theme]">

    <h2>Tic Tac Toe</h2>

    <!-- Difficulty Selector -->
    <div class="difficulty">
      <label>Difficulty:</label>
      <select v-model="difficulty">
        <option value="easy">Easy</option>
        <option value="medium">Medium</option>
        <option value="hard">Hard</option>
      </select>
      <p class="note">Choose a difficulty level. Hard mode will challenge your strategy skills! 🧠</p>
    </div>

    <!-- Move counter -->
    <p>Moves taken: {{ moves }}</p>

    <!-- Game Board -->
    <div class="board">
      <div
        v-for="(cell, index) in board"
        :key="index"
        class="cell"
        :class="{ winner: winnerCells.includes(index) }"
        @click="playerMove(index)"
      >
        {{ cell }}
      </div>
    </div>

    <!-- Buttons -->
    <div class="buttons">
      <button @click="resetGame">Replay</button>
      <button @click="$emit('exit')">Exit</button>
    </div>

    <p class="note" v-if="winner && winner !== 'draw'">
      {{ winner === player ? "Congrats! You won 🎉" : "Computer took this round! Keep trying 💪" }}
    </p>
    <p class="note" v-else-if="winner === 'draw'">
      It's a draw! Try again to beat the computer 😄
    </p>

  </div>
</template>

<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
  scoreboard: Object,
  theme: String
})

const emit = defineEmits(['update-score', 'exit'])

const board = ref(Array(9).fill(''))
const moves = ref(0)
const winner = ref(null)
const winnerCells = ref([])
const difficulty = ref('easy')

const player = 'X'
const computer = 'O'

// Watch winner to update scoreboard
watch(winner, (val) => {
  if (!val) return
  if (val === player) emit('update-score', 'win')
  else if (val === computer) emit('update-score', 'loss')
  else if (val === 'draw') emit('update-score', 'draw')
})

function playerMove(index) {
  if (board.value[index] || winner.value) return
  board.value[index] = player
  moves.value++
  if (checkWin(player)) return
  setTimeout(computerMove, 300)
}

function computerMove() {
  const emptyIndices = board.value.map((c, i) => c === '' ? i : null).filter(i => i !== null)
  if (emptyIndices.length === 0) return

  let moveIndex

  if (difficulty.value === 'easy') {
    moveIndex = emptyIndices[Math.floor(Math.random() * emptyIndices.length)]
  } else if (difficulty.value === 'medium') {
    moveIndex = findWinningMove(computer) ?? findWinningMove(player) ?? emptyIndices[Math.floor(Math.random() * emptyIndices.length)]
  } else {
    moveIndex = minimaxMove()
  }

  board.value[moveIndex] = computer
  moves.value++
  checkWin(computer)
}

function checkWin(currentPlayer) {
  const combos = [
    [0,1,2],[3,4,5],[6,7,8],
    [0,3,6],[1,4,7],[2,5,8],
    [0,4,8],[2,4,6]
  ]
  for (const combo of combos) {
    if (combo.every(i => board.value[i] === currentPlayer)) {
      winner.value = currentPlayer
      winnerCells.value = combo
      return true
    }
  }
  if (!board.value.includes('')) {
    winner.value = 'draw'
    winnerCells.value = []
    return true
  }
  return false
}

// Reset game
function resetGame() {
  board.value = Array(9).fill('')
  winner.value = null
  winnerCells.value = []
  moves.value = 0
}

// Medium AI helper → find winning/blocking move
function findWinningMove(p) {
  const combos = [
    [0,1,2],[3,4,5],[6,7,8],
    [0,3,6],[1,4,7],[2,5,8],
    [0,4,8],[2,4,6]
  ]
  for (const combo of combos) {
    const values = combo.map(i => board.value[i])
    if (values.filter(v => v === p).length === 2 && values.includes('')) {
      return combo[values.indexOf('')]
    }
  }
  return null
}

// Hard AI → Minimax
function minimaxMove() {
  function minimax(bd, isMaximizing) {
    const result = evaluateBoard(bd)
    if (result !== null) return result

    if (isMaximizing) {
      let bestScore = -Infinity
      bd.forEach((c,i) => {
        if (c === '') {
          bd[i] = computer
          const score = minimax(bd, false)
          bd[i] = ''
          if (score > bestScore) bestScore = score
        }
      })
      return bestScore
    } else {
      let bestScore = Infinity
      bd.forEach((c,i) => {
        if (c === '') {
          bd[i] = player
          const score = minimax(bd, true)
          bd[i] = ''
          if (score < bestScore) bestScore = score
        }
      })
      return bestScore
    }
  }

  function evaluateBoard(bd) {
    const combos = [
      [0,1,2],[3,4,5],[6,7,8],
      [0,3,6],[1,4,7],[2,5,8],
      [0,4,8],[2,4,6]
    ]
    for (const combo of combos) {
      if (combo.every(i => bd[i] === computer)) return 10
      if (combo.every(i => bd[i] === player)) return -10
    }
    if (!bd.includes('')) return 0
    return null
  }

  let bestScore = -Infinity
  let move = -1
  board.value.forEach((c,i) => {
    if (c === '') {
      board.value[i] = computer
      const score = minimax(board.value.slice(), false)
      board.value[i] = ''
      if (score > bestScore) { bestScore = score; move = i }
    }
  })
  return move
}
</script>

<style scoped>
.tic-tac-toe {
  width: 100vw;
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 1rem;
  font-family: Arial, sans-serif;
  text-align: center;
  transition: background-color 0.5s, color 0.5s;
}

.tic-tac-toe h2 {
  font-size: 2.5rem;
}

.board {
  display: grid;
  grid-template-columns: repeat(3, 100px);
  grid-template-rows: repeat(3, 100px);
  gap: 5px;
}

.cell {
  width: 100px;
  height: 100px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 2rem;
  border: 2px solid #333;
  cursor: pointer;
  transition: background-color 0.3s, box-shadow 0.3s;
}

.cell.winner {
  box-shadow: 0 0 15px gold, 0 0 30px pink;
  animation: sparkle 1s infinite alternate;
}

@keyframes sparkle {
  0% { box-shadow: 0 0 15px gold, 0 0 30px pink; }
  100% { box-shadow: 0 0 25px gold, 0 0 50px pink; }
}

.cell:hover {
  background-color: #f0f0f0;
}

.buttons {
  display: flex;
  gap: 1rem;
}

button {
  padding: 0.5rem 1rem;
  border-radius: 6px;
  cursor: pointer;
}

.difficulty {
  margin-bottom: 1rem;
}

.note {
  font-size: 0.9rem;
  color: #613f75;
  opacity: 0.85;
  margin-top: 0.3rem;
}

.mode1 {
  background-color: #efc3d1;
  color: #613f75;
}

.mode1 .cell:hover {
  background-color: #f7a9a8;
}

.mode1 button {
  background-color: #ef798a;
  color: #f7a9a8;
}

.mode2 {
  background-color: #c7a07a;
  color: #734128;
}

.mode2 .cell:hover {
  background-color: #d4b38a;
}

.mode2 button {
  background-color: #c7a07a;
  color: white;
}
</style>
