<template>
  <div class="game">
    <h1>Whack-a-Mole Game</h1>
    <hr>

    <!-- Score Display -->
    <h2>Score: {{ score }}</h2>
    <h2>Level: {{ currentLevel }}</h2>
    <h3>Time: {{ timeLeft  }}</h3>
    <div class="controls">
      <button @click="startGame">Start Game</button>

      <label>
        Difficulty:
        <select v-model="difficulty">
          <option value="easy">Easy</option>
          <option value="medium">Medium</option>
          <option value="hard">Hard</option>
        </select>
      </label>
    </div>

    <p v-if="gameMessage" class="message">{{ gameMessage }}</p>

    <!-- Game Board -->
    <div class="game-board">
      <div
        v-for="index in 9"
        :key="index"
        class="hole"
      >
        <img
          v-if="activeMole === index - 1"
          src="../assets/mole.jpg"
          alt="Mole"
          class="mole"
          @click="hitMole"
        />
      </div>
    </div>
  </div>
</template>
<script setup>
import { ref, onMounted, onUnmounted, computed } from "vue";

// ---------------- GAME VARIABLES ----------------
const activeMole = ref(null);
const score = ref(0);
const timeLeft = ref(30);
const difficulty = ref("easy");
const gameMessage = ref("");

let moleTimer = null;
let countdownTimer = null;

// Compute current level based on score
const currentLevel = computed(() => {
  if (score.value < 50) return 1;
  if (score.value < 100) return 2;
  if (score.value < 150) return 3;
  if (score.value < 200) return 4;
  return 5;
});

// Mole timing based on difficulty
function getMoleTiming() {
  const timings = {
    easy: { interval: 2500, visible: 1200 },
    medium: { interval: 1800, visible: 900 },
    hard: { interval: 1200, visible: 700 }
  };
  return timings[difficulty.value];
}

// ---------------- START GAME ----------------
function startGame() {
  score.value = 0;
  timeLeft.value = 30;
  gameMessage.value = "";

  clearInterval(moleTimer);
  clearInterval(countdownTimer);

  // Mole loop
  const timing = getMoleTiming();
  moleTimer = setInterval(() => {
    showMole();
  }, timing.interval);

  // Countdown loop
  countdownTimer = setInterval(() => {
    timeLeft.value--;

    if (timeLeft.value <= 0) {
      stopGame();
      gameMessage.value = `Game Over! Final Level: ${currentLevel.value}`;
    }
  }, 1000);
}

function showMole() {
  // pick random hole (0 - 8)
  const randomHole = Math.floor(Math.random() * 9);

  // show mole here 👇
  activeMole.value = randomHole;

  // Get timing from difficulty
  const timing = getMoleTiming();

  // Mole hides slowly
  setTimeout(() => {
    activeMole.value = null;
  }, timing.visible);
}

// ---------------- HIT MOLE ----------------
function hitMole() {
  score.value += 10;
  activeMole.value = null;
}

// ---------------- STOP GAME ----------------
function stopGame() {
  clearInterval(moleTimer);
  clearInterval(countdownTimer);
  activeMole.value = null;
}

// ---------------- LIFECYCLE ----------------
onMounted(() => {
  console.log("Game ready");
});

onUnmounted(() => {
  stopGame();
});
</script>
<style>
.game {
  text-align: center;
  font-family: Arial, sans-serif;
}

.controls {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 1rem;
  margin-bottom: 20px;
}

button {
  padding: 10px 20px;
  cursor: pointer;
  border-radius: 2em;
  border: 2px solid rgb(255, 255, 255);
  background: rgb(0, 0, 0);
}

select {
  padding: 8px;
  border-radius: 1em;
}

.message {
  color: green;
  font-size: 1.1rem;
  margin-bottom: 10px;
}

.game-board {
  width: 330px;
  margin: auto;
  display: grid;
  grid-template-columns: repeat(3, 100px);
  gap: 10px;
}

.hole {
  width: 100px;
  height: 100px;
  background: rgb(0, 110, 255);
  border-radius: 50%;
  position: relative;
  overflow: hidden;
}

.mole {
  width: 80px;
  position: absolute;
  top: 10px;
  left: 10px;
  cursor: pointer;
  border-radius: 2em;
  animation: moldPopUp 0.5s ease-out, moldPopDown 0.5s ease-in 0.7s forwards;
}

@keyframes moldPopUp {
  from {
    transform: translateY(80px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

@keyframes moldPopDown {
  from {
    transform: translateY(0);
    opacity: 1;
  }
  to {
    transform: translateY(80px);
    opacity: 0;
  }
}
</style>