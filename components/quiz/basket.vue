<template>
  <div class="quiz-container basketball-quiz">
    <div v-if="currentScreen === 'start'" class="start-screen">
      <div class="theme-icons">
        <span class="theme-icon">🏀</span>
        <span class="theme-icon">⛹️</span>
        <span class="theme-icon">🏆</span>
      </div>
      <h1 class="title">Quiz Basket</h1>
      <p class="subtitle">Testez vos connaissances sur la NBA et le basket-ball !</p>
      <button @click="startQuiz" class="start-btn">Dribbler vers le quiz</button>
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
        <h1>Résultats du Quiz Basket</h1>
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
    question: "Quel joueur détient le record de points dans un match NBA?",
    options: ["Michael Jordan", "Kobe Bryant", "Wilt Chamberlain", "LeBron James"],
    correctAnswer: 2,
    explanation: "Wilt Chamberlain a marqué 100 points en 1962 contre les Knicks."
  },
  {
    question: "Combien de fois Michael Jordan a-t-il été champion NBA?",
    options: ["4 fois", "6 fois", "8 fois", "10 fois"],
    correctAnswer: 1,
    explanation: "6 titres avec les Bulls de Chicago (1991-1993, 1996-1998)."
  },
  {
    question: "Quelle équipe a remporté le premier match NBA de l'histoire?",
    options: ["Celtics de Boston", "Knicks de New York", "Lakers de Minneapolis", "Warriors de Philadelphie"],
    correctAnswer: 1,
    explanation: "Les Knicks ont battu les Huskies de Toronto 68-66 le 1er novembre 1946."
  },
  {
    question: "Quel est le plus grand nombre de triple-doubles en carrière?",
    options: ["Magic Johnson", "Russell Westbrook", "Oscar Robertson", "LeBron James"],
    correctAnswer: 1,
    explanation: "Russell Westbrook détient le record avec plus de 190 triple-doubles."
  },
  {
    question: "Quelle est la hauteur réglementaire d'un panier de basket?",
    options: ["2,75 m", "3,05 m", "3,50 m", "2,95 m"],
    correctAnswer: 1,
    explanation: "La hauteur officielle est de 3,05 mètres (10 pieds)."
  },
  {
    question: "Quel français a été drafté en première position en NBA?",
    options: ["Tony Parker", "Boris Diaw", "Victor Wembanyama", "Aucun français"],
    correctAnswer: 2,
    explanation: "Victor Wembanyama a été drafté n°1 par les Spurs de San Antonio en 2023."
  },
  {
    question: "Combien de temps dure un quart-temps en NBA?",
    options: ["10 minutes", "12 minutes", "15 minutes", "20 minutes"],
    correctAnswer: 1,
    explanation: "Chaque quart-temps dure 12 minutes en NBA."
  },
  {
    question: "Quel joueur est surnommé 'The Greek Freak'?",
    options: ["Giannis Antetokounmpo", "Luka Dončić", "Nikola Jokić", "Stephen Curry"],
    correctAnswer: 0,
    explanation: "Giannis Antetokounmpo, joueur des Bucks de Milwaukee."
  },
  {
    question: "Quelle équipe détient le record du plus grand nombre de titres NBA?",
    options: ["Lakers de Los Angeles", "Celtics de Boston", "Bulls de Chicago", "Warriors de Golden State"],
    correctAnswer: 1,
    explanation: "Les Celtics de Boston avec 17 titres."
  },
  {
    question: "Qu'est-ce qu'un 'alley-oop' en basket?",
    options: ["Un type de faute", "Une passe suivie d'un dunk", "Un tir à 3 points", "Une technique de dribble"],
    correctAnswer: 1,
    explanation: "Passe aérienne suivie d'une réception et dunke en un seul mouvement."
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
  if (percentage >= 90) return "🏀 MVP absolu ! Vous maîtrisez le basket !"
  if (percentage >= 70) return "⭐ Très impressionnant ! Votre game est solide."
  if (percentage >= 50) return "👍 Bonnes connaissances de base."
  return "💪 Continuez à vous entraîner !"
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

.basketball-quiz {
  background: linear-gradient(135deg, #FF6B35, #F7931E);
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
  color: #FF6B35;
  margin-bottom: 10px;
  font-weight: 900;
}

.subtitle {
  font-size: 1.2rem;
  color: #666;
  margin-bottom: 30px;
}

.start-btn {
  background: #FF6B35;
  color: white;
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
  background: #FF6B35;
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
  color: #FF6B35;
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
  border-color: #FF6B35;
  transform: translateY(-2px);
}

.option-btn.selected {
  border-color: #FF6B35;
  background: #fff5f2;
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
  background: #FF6B35;
  color: white;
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
  background: #FF6B35;
  color: white;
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
  color: #FF6B35;
  margin-bottom: 20px;
}

.score-display {
  margin-bottom: 20px;
}

.score {
  font-size: 3rem;
  font-weight: bold;
  color: #FF6B35;
}

.score-message {
  font-size: 1.1rem;
  color: #666;
  margin-bottom: 30px;
}

.restart-btn {
  background: #FF6B35;
  color: white;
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