<template>
  <div class="quiz-container gaming-quiz">
    <div v-if="currentScreen === 'start'" class="start-screen">
      <div class="theme-icons">
        <span class="theme-icon">🎮</span>
        <span class="theme-icon">👾</span>
        <span class="theme-icon">🕹️</span>
      </div>
      <h1 class="title">Quiz Jeux Vidéo</h1>
      <p class="subtitle">FIFA, GTA, Fortnite... Êtes-vous un vrai gamer?</p>
      <button @click="startQuiz" class="start-btn">Press Start</button>
    </div>

    <div v-else-if="currentScreen === 'quiz'" class="quiz-screen">
      <div class="quiz-header">
        <div class="progress-container">
          <div class="progress-bar">
            <div class="progress-fill" :style="{ width: `${((currentQuestionIndex + 1) / questions.length) * 100}%` }"></div>
          </div>
          <span class="progress-text">{{ currentQuestionIndex + 1 }}/{{ questions.length }}</span>
        </div>
        <div class="timer" :class="{ warning: timeLeft < 10 }">
          ⏱️ {{ timeLeft }}s
        </div>
      </div>

      <div class="question-card">
        <h2 class="question-text">{{ currentQuestion.question }}</h2>
        
        <div class="options-container">
          <button
            v-for="(option, index) in currentQuestion.options"
            :key="index"
            @click="selectAnswer(index)"
            :class="getOptionClass(index)"
            :disabled="showResult"
          >
            <span class="option-number">{{ String.fromCharCode(65 + index) }}</span>
            <span class="option-text">{{ option }}</span>
          </button>
        </div>

        <div v-if="showResult" class="feedback-section">
          <div class="feedback" :class="isCorrect ? 'correct' : 'incorrect'">
            <div class="feedback-icon">{{ isCorrect ? '✅' : '❌' }}</div>
            <div class="feedback-content">
              <h3>{{ isCorrect ? 'Bonne réponse!' : 'Mauvaise réponse' }}</h3>
              <p>{{ currentQuestion.explanation }}</p>
            </div>
          </div>
          <button @click="nextQuestion" class="next-btn">
            {{ currentQuestionIndex < questions.length - 1 ? 'Question suivante' : 'Voir les résultats' }}
          </button>
        </div>
      </div>
    </div>

    <div v-else-if="currentScreen === 'results'" class="results-screen">
      <div class="results-card">
        <h1>Résultats du Quiz Jeux Vidéo</h1>
        <div class="score-display">
          <span class="score">{{ score }}/{{ questions.length }}</span>
        </div>
        <p class="score-message">{{ getScoreMessage() }}</p>
        <button @click="restartQuiz" class="restart-btn">Rejouer</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onUnmounted } from 'vue'

const currentScreen = ref('start')
const currentQuestionIndex = ref(0)
const selectedAnswer = ref(null)
const showResult = ref(false)
const score = ref(0)
const timeLeft = ref(30)
const timer = ref(null)

const questions = [
  {
    question: "Quel est le personnage principal de la série GTA V?",
    options: ["Michael", "Trevor", "Franklin", "Les trois"],
    correctAnswer: 3,
    explanation: "GTA V propose trois protagonistes jouables : Michael, Trevor et Franklin."
  },
  {
    question: "Dans Fortnite, quelle est la danse la plus iconique?",
    options: ["Floss", "Orange Justice", "Take the L", "Toutes ces réponses"],
    correctAnswer: 3,
    explanation: "Toutes ces danses sont devenues iconiques dans Fortnite."
  },
  {
    question: "Quelle équipe a remporté la première Coupe du Monde de Fortnite?",
    options: ["NRG", "FaZe Clan", "Sentinels", "Team Liquid"],
    correctAnswer: 2,
    explanation: "Kyle 'Bugha' Giersdorf a remporté le premier championnat mondial."
  },
  {
    question: "Quel est le sport le plus joué dans la série FIFA?",
    options: ["Football", "Basketball", "Rugby", "Tennis"],
    correctAnswer: 0,
    explanation: "FIFA est la série de jeux vidéo de football la plus populaire."
  },
  {
    question: "Quel est le vrai nom de Solid Snake dans Metal Gear Solid?",
    options: ["David", "John", "Jack", "Solid"],
    correctAnswer: 0,
    explanation: "Solid Snake s'appelle en réalité David."
  },
  {
    question: "Dans Minecraft, quel matériau est le plus résistant?",
    options: ["Pierre", "Fer", "Diamant", "Netherite"],
    correctAnswer: 3,
    explanation: "La Netherite est le matériau le plus résistant ajouté en 2020."
  },
  {
    question: "Quel est le jeu le plus vendu de tous les temps?",
    options: ["Tetris", "Minecraft", "GTA V", "Wii Sports"],
    correctAnswer: 1,
    explanation: "Minecraft dépasse les 200 millions de copies vendues."
  },
  {
    question: "Dans Call of Duty, quelle arme est iconique?",
    options: ["AK-47", "M4A1", "Intervention", "Toutes ces réponses"],
    correctAnswer: 3,
    explanation: "Toutes ces armes sont devenues iconiques dans la série Call of Duty."
  },
  {
    question: "Quel personnage n'est PAS dans Super Smash Bros Ultimate?",
    options: ["Mario", "Sonic", "Crash Bandicoot", "Pikachu"],
    correctAnswer: 2,
    explanation: "Crash Bandicoot n'est pas présent dans le roster de Smash Bros."
  },
  {
    question: "Quelle entreprise a créé la PlayStation?",
    options: ["Nintendo", "Sega", "Sony", "Microsoft"],
    correctAnswer: 2,
    explanation: "Sony a lancé la première PlayStation en 1994."
  }
]

const currentQuestion = computed(() => questions[currentQuestionIndex.value])
const isCorrect = computed(() => selectedAnswer.value === currentQuestion.value.correctAnswer)

const startQuiz = () => {
  currentScreen.value = 'quiz'
  startTimer()
}

const startTimer = () => {
  timeLeft.value = 30
  if (timer.value) clearInterval(timer.value)
  timer.value = setInterval(() => {
    timeLeft.value--
    if (timeLeft.value <= 0) handleTimeUp()
  }, 1000)
}

const selectAnswer = (index) => {
  if (showResult.value) return
  selectedAnswer.value = index
  showResult.value = true
  clearInterval(timer.value)
  
  if (index === currentQuestion.value.correctAnswer) {
    score.value++
  }
}

const nextQuestion = () => {
  if (currentQuestionIndex.value < questions.length - 1) {
    currentQuestionIndex.value++
    selectedAnswer.value = null
    showResult.value = false
    startTimer()
  } else {
    currentScreen.value = 'results'
  }
}

const restartQuiz = () => {
  currentScreen.value = 'start'
  currentQuestionIndex.value = 0
  selectedAnswer.value = null
  showResult.value = false
  score.value = 0
}

const getOptionClass = (index) => {
  const baseClass = 'option-btn'
  if (!showResult.value) {
    return selectedAnswer.value === index ? `${baseClass} selected` : baseClass
  }
  if (index === currentQuestion.value.correctAnswer) return `${baseClass} correct`
  if (index === selectedAnswer.value) return `${baseClass} incorrect`
  return baseClass
}

const getScoreMessage = () => {
  const percentage = (score.value / questions.length) * 100
  if (percentage >= 90) return "🎮 Gamer professionnel ! Vous maîtrisez l'univers du jeu vidéo !"
  if (percentage >= 70) return "👾 Excellent niveau ! Votre culture gaming est solide."
  if (percentage >= 50) return "👍 Bonnes connaissances gaming."
  return "💪 Continuez à jouer !"
}

const handleTimeUp = () => {
  clearInterval(timer.value)
  if (!showResult.value) {
    showResult.value = true
  }
}

onUnmounted(() => {
  if (timer.value) clearInterval(timer.value)
})
</script>

<style scoped>
.quiz-container {
  min-height: 100vh;
  padding: 20px;
  font-family: 'Arial', sans-serif;
}

.gaming-quiz {
  background: linear-gradient(135deg, #00FF87, #60EFFF);
}

.start-screen {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 20px;
  padding: 40px 20px;
  text-align: center;
  margin: 20px auto;
  max-width: 500px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
}

.theme-icons {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-bottom: 30px;
}

.theme-icon {
  font-size: 3rem;
  animation: bounce 2s infinite;
}

.theme-icon:nth-child(2) { animation-delay: 0.2s; }
.theme-icon:nth-child(3) { animation-delay: 0.4s; }

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.title {
  font-size: 2.5rem;
  color: #00FF87;
  margin-bottom: 10px;
  font-weight: 900;
}

.subtitle {
  font-size: 1.2rem;
  color: #666;
  margin-bottom: 30px;
}

.start-btn {
  background: #00FF87;
  color: black;
  border: none;
  padding: 15px 30px;
  border-radius: 25px;
  font-size: 1.1rem;
  font-weight: bold;
  cursor: pointer;
  transition: transform 0.3s;
}

.start-btn:hover {
  transform: scale(1.05);
}

.quiz-screen {
  max-width: 600px;
  margin: 0 auto;
}

.quiz-header {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 15px;
  padding: 15px;
  margin-bottom: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.progress-container {
  display: flex;
  align-items: center;
  gap: 10px;
}

.progress-bar {
  width: 150px;
  height: 8px;
  background: #e9ecef;
  border-radius: 4px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: #00FF87;
  transition: width 0.3s;
}

.progress-text {
  font-size: 0.9rem;
  color: #666;
}

.timer {
  background: #f8f9fa;
  padding: 5px 15px;
  border-radius: 20px;
  font-weight: bold;
  color: #00FF87;
}

.timer.warning {
  color: #dc3545;
  animation: pulse 1s infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}

.question-card {
  background: white;
  border-radius: 20px;
  padding: 30px;
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
}

.question-text {
  font-size: 1.3rem;
  color: #2c3e50;
  margin-bottom: 25px;
  line-height: 1.4;
}

.options-container {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 25px;
}

.option-btn {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 15px 20px;
  border: 2px solid #e9ecef;
  border-radius: 12px;
  background: white;
  cursor: pointer;
  transition: all 0.3s;
  text-align: left;
}

.option-btn:hover:not(:disabled) {
  border-color: #00FF87;
  transform: translateY(-2px);
}

.option-btn.selected {
  border-color: #00FF87;
  background: #f2fff9;
}

.option-btn.correct {
  border-color: #28a745;
  background: #d4edda;
}

.option-btn.incorrect {
  border-color: #dc3545;
  background: #f8d7da;
}

.option-number {
  width: 30px;
  height: 30px;
  background: #00FF87;
  color: black;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
}

.option-text {
  flex: 1;
}

.feedback-section {
  border-top: 1px solid #e9ecef;
  padding-top: 20px;
}

.feedback {
  display: flex;
  align-items: flex-start;
  gap: 15px;
  padding: 20px;
  border-radius: 12px;
  margin-bottom: 20px;
}

.feedback.correct {
  background: #d4edda;
  border-left: 4px solid #28a745;
}

.feedback.incorrect {
  background: #f8d7da;
  border-left: 4px solid #dc3545;
}

.feedback-icon {
  font-size: 1.5rem;
}

.feedback-content h3 {
  margin: 0 0 5px 0;
  color: #2c3e50;
}

.feedback-content p {
  margin: 0;
  color: #666;
}

.next-btn {
  background: #00FF87;
  color: black;
  border: none;
  padding: 12px 25px;
  border-radius: 25px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  width: 100%;
}

.results-screen {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 80vh;
}

.results-card {
  background: white;
  border-radius: 20px;
  padding: 40px;
  text-align: center;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  max-width: 400px;
}

.results-card h1 {
  color: #00FF87;
  margin-bottom: 20px;
}

.score-display {
  margin-bottom: 20px;
}

.score {
  font-size: 3rem;
  font-weight: bold;
  color: #00FF87;
}

.score-message {
  font-size: 1.1rem;
  color: #666;
  margin-bottom: 30px;
}

.restart-btn {
  background: #00FF87;
  color: black;
  border: none;
  padding: 12px 30px;
  border-radius: 25px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
}

@media (max-width: 768px) {
  .quiz-container {
    padding: 10px;
  }
  
  .start-screen {
    padding: 30px 15px;
    margin: 10px;
  }
  
  .title {
    font-size: 2rem;
  }
  
  .theme-icon {
    font-size: 2.5rem;
  }
  
  .quiz-header {
    flex-direction: column;
    gap: 10px;
  }
}
</style>