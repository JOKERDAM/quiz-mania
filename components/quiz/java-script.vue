<template>
  <div class="quiz-container javascript-quiz">
    <div v-if="currentScreen === 'start'" class="start-screen">
      <div class="theme-icons">
        <span class="theme-icon">💻</span>
        <span class="theme-icon">⚡</span>
        <span class="theme-icon">🔧</span>
      </div>
      <h1 class="title">Quiz JavaScript</h1>
      <p class="subtitle">Maîtrisez-vous vraiment le langage du web?</p>
      <button @click="startQuiz" class="start-btn">console.log('Start')</button>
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
        <h1>Résultats du Quiz JavaScript</h1>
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
    question: "Quelle méthode transforme un objet en chaîne JSON?",
    options: ["JSON.parse()", "JSON.stringify()", "JSON.encode()", "JSON.toString()"],
    correctAnswer: 1,
    explanation: "JSON.stringify() convertit un objet JavaScript en chaîne JSON."
  },
  {
    question: "Qu'est-ce qu'une closure en JavaScript?",
    options: [
      "Une fonction qui se termine",
      "Une fonction qui a accès à son scope parent",
      "Un bug JavaScript",
      "Une méthode de fermeture de fenêtre"
    ],
    correctAnswer: 1,
    explanation: "Une closure est une fonction qui garde accès à son scope lexical."
  },
  {
    question: "Que renvoie typeof null en JavaScript?",
    options: ["null", "undefined", "object", "string"],
    correctAnswer: 2,
    explanation: "C'est un bug historique de JavaScript - typeof null retourne 'object'."
  },
  {
    question: "Quelle est la différence entre == et === ?",
    options: [
      "Aucune différence",
      "== compare les valeurs, === compare valeurs et types",
      "=== est plus rapide",
      "== est une nouvelle syntaxe"
    ],
    correctAnswer: 1,
    explanation: "=== est une comparaison stricte (valeur et type)."
  },
  {
    question: "Que fait la méthode Array.map()?",
    options: [
      "Filtre le tableau",
      "Crée un nouveau tableau transformé",
      "Trie le tableau",
      "Réduit le tableau"
    ],
    correctAnswer: 1,
    explanation: "map() crée un nouveau tableau avec les résultats de l'appel d'une fonction."
  },
  {
    question: "Qu'est-ce qu'une Promise en JavaScript?",
    options: [
      "Une fonction asynchrone",
      "Un objet représentant une opération future",
      "Une condition",
      "Une variable globale"
    ],
    correctAnswer: 1,
    explanation: "Une Promise représente une valeur qui peut être disponible maintenant, plus tard ou jamais."
  },
  {
    question: "Que signifie ES6 dans JavaScript?",
    options: [
      "Extra Script 6",
      "ECMAScript 2015",
      "Extended Syntax 6",
      "Efficient Script 6"
    ],
    correctAnswer: 1,
    explanation: "ES6 signifie ECMAScript 2015, une mise à jour majeure du langage."
  },
  {
    question: "Quelle syntaxe permet de déstructurer un objet?",
    options: ["const {x} = obj", "const x = obj*", "const x = obj{}", "const [x] = obj"],
    correctAnswer: 0,
    explanation: "La déstructuration permet d'extraire des propriétés d'objets."
  },
  {
    question: "Que fait l'opérateur spread (...) ?",
    options: [
      "Copie les propriétés d'un objet",
      "Étend un tableau ou objet",
      "Crée une fonction",
      "Détruit une variable"
    ],
    correctAnswer: 1,
    explanation: "L'opérateur spread permet d'étendre un itérable là où des arguments sont attendus."
  },
  {
    question: "Quelle méthode permet de gérer les erreurs asynchrones?",
    options: ["try/catch", "Promise.catch()", "Les deux", "Aucune"],
    correctAnswer: 2,
    explanation: "On peut utiliser try/catch avec async/await ou .catch() avec les Promises."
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
  if (percentage >= 90) return "💻 Expert JavaScript ! Vous maîtrisez le langage !"
  if (percentage >= 70) return "⚡ Très bon niveau ! Votre code est solide."
  if (percentage >= 50) return "👍 Bonnes connaissances de base."
  return "💪 Continuez à pratiquer !"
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

.javascript-quiz {
  background: linear-gradient(135deg, #F7DF1E, #000000);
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
  color: #F7DF1E;
  margin-bottom: 10px;
  font-weight: 900;
}

.subtitle {
  font-size: 1.2rem;
  color: #666;
  margin-bottom: 30px;
}

.start-btn {
  background: #F7DF1E;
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
  background: #F7DF1E;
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
  color: #F7DF1E;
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
  border-color: #F7DF1E;
  transform: translateY(-2px);
}

.option-btn.selected {
  border-color: #F7DF1E;
  background: #fffef2;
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
  background: #F7DF1E;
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
  background: #F7DF1E;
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
  color: #F7DF1E;
  margin-bottom: 20px;
}

.score-display {
  margin-bottom: 20px;
}

.score {
  font-size: 3rem;
  font-weight: bold;
  color: #F7DF1E;
}

.score-message {
  font-size: 1.1rem;
  color: #666;
  margin-bottom: 30px;
}

.restart-btn {
  background: #F7DF1E;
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